# Technical Requirements Research: --exclude-dir

## Implementation Hints from User

- `--exclude-dir` flag, callable multiple times
- Config file should also be a source of exclusions
- Branch off current `fix/ignore-tracked-dependency-dirs` branch

## Key Design Decision: Embed in ScanLimits

Add `exclude_dirs: HashSet<String>` to the existing `ScanLimits` struct rather than adding a new parameter to `scan_directory()`. This:
- Avoids changing the `scan_directory` signature (7+ call sites)
- Naturally propagates through `walk_and_scan_files`, `collect_paths*`, and `rescan_changed`
- Requires removing `Copy` derive from `ScanLimits` (it's always passed as `&ScanLimits`, so no breakage)
- Defaults to empty `HashSet` via `Default` — backward compatible

## Codebase Integration Points

### Files to Modify

1. **`sentrux-core/src/analysis/scanner/common.rs`** — ScanLimits + filtering
   - Add `pub exclude_dirs: std::collections::HashSet<String>` to `ScanLimits`
   - Remove `Copy` from derives (keep `Debug, Clone`)
   - Add `pub(crate) fn should_exclude_dir(name: &str, exclude_dirs: &HashSet<String>) -> bool` — checks both `ALL_IGNORED_DIRS` and user excludes
   - Or: modify `should_ignore_dir` to accept optional user excludes

2. **`sentrux-core/src/analysis/scanner/mod.rs`** — all three filtering sites
   - `collect_paths_git()` (line ~138): add `limits.exclude_dirs` check alongside `should_ignore_dir`
   - `collect_paths_walk()` (line ~190 `filter_entry` + line ~208 dir check): add `exclude_dirs` check
   - `process_walk_entry()` (line ~65): add `exclude_dirs` check alongside `should_ignore_dir`
   - `collect_paths()`: pass `limits` or `&limits.exclude_dirs` through
   - `walk_and_scan_files()` (line ~286): already receives no limits for path collection — needs `limits` threaded to `collect_paths`

   **Call chain**: `scan_directory` → `walk_and_scan_files` → `collect_paths` → `collect_paths_git` / `collect_paths_walk`

   Currently `walk_and_scan_files` takes `max_file_size` and `max_parse_size_kb` as separate params. Refactor to accept `&ScanLimits` directly.

3. **`sentrux-core/src/analysis/scanner/rescan.rs`** — incremental rescan filtering
   - `rescan_changed()` already receives `&ScanLimits`
   - Line ~138: `should_ignore_dir` check — add `limits.exclude_dirs` check here too
   - `expand_directory_events()` if it walks dirs: check for excludes

4. **`sentrux-core/src/metrics/rules/mod.rs`** — config parsing
   - Add `ScanConfig` struct:
     ```rust
     #[derive(Debug, Clone, Deserialize, Default)]
     pub struct ScanConfig {
         #[serde(default)]
         pub exclude_dirs: Vec<String>,
     }
     ```
   - Add `#[serde(default)] pub scan: ScanConfig` to `RulesConfig`
   - Add helper `RulesConfig::exclude_dirs_set() -> HashSet<String>`

5. **`sentrux-bin/src/main_impl.rs`** — CLI args + wiring
   - Add to `Check`, `Gate`, `Scan` subcommands:
     ```rust
     #[arg(long = "exclude-dir", value_name = "DIR")]
     exclude_dirs: Vec<String>,
     ```
   - In `run_check()`: load config excludes from `RulesConfig`, merge with CLI, build `ScanLimits` with populated `exclude_dirs`
   - In `run_gate()`: load `[scan]` section from rules.toml (gate currently doesn't load config), merge with CLI
   - In GUI launch path: thread `exclude_dirs` through
   - Add normalization helper: strip trailing `/`, extract last path component if separators present
   - Update `cli_scan_limits()` to accept `exclude_dirs` parameter

6. **`sentrux-core/src/app/mcp_server/handlers.rs`** — MCP parity
   - Accept `exclude_dirs` in the scan tool parameters
   - Build `ScanLimits` with the provided excludes
   - The `do_scan()` helper wraps `scan_directory` — pass through there

7. **`sentrux-core/src/app/scan_threads.rs`** — GUI scan path
   - Receives scan commands via channel; `ScanLimits` is already threaded here
   - Ensure `exclude_dirs` is populated from CLI args when launching the GUI

8. **`sentrux-core/src/app/channels.rs`** — GUI scan command enum
   - If `ScanCommand::FullScan` carries `ScanLimits`, the `exclude_dirs` field propagates automatically
   - If not, add the field to the enum variant

9. **`sentrux-core/src/app/watcher.rs`** — file change event filtering (optional, P3)
   - `should_skip_path_hardcoded()` (line ~42) uses `should_ignore_dir` to skip events
   - For V1: not required — watcher may trigger rescans for excluded dirs, but `rescan_changed` will filter them out
   - For V2: thread `exclude_dirs` to the watcher for efficiency

### Test files that reference ScanLimits (must compile with new field)

- `sentrux-core/src/metrics/arch/tests2.rs` (line ~288)
- `sentrux-core/src/app/scanning_tests.rs`
- Any test constructing `ScanLimits` directly needs `exclude_dirs: HashSet::new()`
- Using `..Default::default()` syntax avoids this if `ScanLimits` implements `Default`

**Recommendation**: Implement `Default` for `ScanLimits` with sensible defaults (current hardcoded values from `Settings::default()` + empty `exclude_dirs`).

### Existing Patterns to Follow

- Clap derive: `#[arg(long = "exclude-dir", value_name = "DIR")]` with `Vec<String>`
- Serde defaults: `#[serde(default)]` on optional config sections
- HashSet for O(1) lookups during path filtering (matches `ALL_IGNORED_DIRS` pattern)
- `ScanLimits` is always passed by reference (`&ScanLimits`)
