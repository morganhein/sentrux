# Implementation Plan: --exclude-dir Flag & Config Exclusions

**Status**: Draft
**Created**: 2026-03-30
**Spec**: [spec.md](spec.md)
**Research**: [research.md](research.md) | [technical-requirements-research.md](technical-requirements-research.md)

## Implementation Order

Steps are ordered by dependency chain. Each step produces a compilable, testable state.

### Step 1: Extend ScanLimits with exclude_dirs (Foundation)

**Files**: `sentrux-core/src/analysis/scanner/common.rs`
**FRs**: FR-007, FR-008 (foundation for all others)
**Depends on**: nothing

Changes:
1. Add `pub exclude_dirs: std::collections::HashSet<String>` to `ScanLimits`
2. Remove `Copy` from derives (keep `Debug, Clone`)
3. Implement `Default` for `ScanLimits` using current hardcoded values from `Settings::default()` (max_file_size_kb: 2048, max_parse_size_kb: 512, max_call_targets: 5, exclude_dirs: empty HashSet)
4. Add helper function:
   ```rust
   pub(crate) fn should_exclude_user_dir(name: &str, user_excludes: &HashSet<String>) -> bool {
       should_ignore_dir(name) || user_excludes.contains(name)
   }
   ```

**Fix all existing ScanLimits constructions** — add `exclude_dirs: HashSet::new()` or use `..ScanLimits::default()` to every construction site:
- `sentrux-core/src/app/scanning.rs` (lines 545, 591)
- `sentrux-core/src/app/mcp_server/handlers.rs` (line 29)
- `sentrux-core/src/metrics/arch/tests2.rs` (line 285)
- `sentrux-core/src/app/scanning_tests.rs` (13+ sites)
- `sentrux-bin/src/main_impl.rs` (`cli_scan_limits()`)

**Verify**: `cargo check` passes — no functional change yet.

---

### Step 2: Wire exclude_dirs into scanner filtering (Core Logic)

**Files**: `sentrux-core/src/analysis/scanner/mod.rs`
**FRs**: FR-006, FR-007
**Depends on**: Step 1

Changes:
1. Refactor `walk_and_scan_files` to accept `&ScanLimits` instead of individual `max_file_size: u64, max_parse_size_kb: usize` params. This naturally carries `exclude_dirs` through.

2. Thread `exclude_dirs` to `collect_paths`:
   - Change `collect_paths(root, file_size_limit)` → `collect_paths(root, file_size_limit, &HashSet<String>)`
   - Or pass the full limits ref

3. In `collect_paths_git()` (~line 138): replace `should_ignore_dir(n)` with `should_exclude_user_dir(n, &exclude_dirs)`

4. In `collect_paths_walk()`:
   - `filter_entry` (~line 190): add `exclude_dirs` check
   - Dir check in walker body (~line 208): add `exclude_dirs` check

5. In `process_walk_entry()` (~line 65): replace `should_ignore_dir(name)` check with `should_exclude_user_dir(name, &exclude_dirs)`

   **Note**: `process_walk_entry` currently takes `(entry, file_size_limit, count, tx)`. It needs access to `exclude_dirs`. Options:
   - Pass `exclude_dirs` as additional param
   - Move the path-component check into the caller's closure where `exclude_dirs` is in scope
   - The simplest: keep `should_ignore_dir` in `process_walk_entry` for the hardcoded list, and add the user-exclude check in the caller's closure alongside the existing dir skip check

**Verify**: `cargo test` passes — excludes propagate but no CLI/config wiring yet.

---

### Step 3: Wire exclude_dirs into rescan filtering

**Files**: `sentrux-core/src/analysis/scanner/rescan.rs`
**FRs**: FR-006
**Depends on**: Step 1

Changes:
1. In `expand_directory_events()`: if it walks subdirectories, check `should_exclude_user_dir` with `limits.exclude_dirs`
2. At ~line 138 where `should_ignore_dir` is called in the dir filtering: replace with `should_exclude_user_dir(name, &limits.exclude_dirs)`

**Verify**: `cargo check` passes — rescan path uses the same exclude logic.

---

### Step 4: Add ScanConfig to rules.toml parsing

**Files**: `sentrux-core/src/metrics/rules/mod.rs`
**FRs**: FR-004
**Depends on**: nothing (can parallel with Steps 2-3)

Changes:
1. Add `ScanConfig` struct:
   ```rust
   #[derive(Debug, Clone, Deserialize, Default)]
   pub struct ScanConfig {
       #[serde(default)]
       pub exclude_dirs: Vec<String>,
   }
   ```
2. Add to `RulesConfig`:
   ```rust
   #[serde(default)]
   pub scan: ScanConfig,
   ```
3. Add helper:
   ```rust
   impl RulesConfig {
       pub fn exclude_dirs_set(&self) -> HashSet<String> {
           self.scan.exclude_dirs.iter().cloned().collect()
       }
   }
   ```
4. Add unit tests:
   - Deserialize rules.toml with `[scan]` section → `exclude_dirs` populated
   - Missing `[scan]` section → defaults to empty `ScanConfig`
   - Malformed `[scan]` section (e.g., `exclude_dirs = 42`) → handled by existing `try_load()` error path (prints warning, returns `None`). For `check` command this is a hard error (check requires valid rules.toml). For `gate`/`scan` commands, config is optional, so they proceed with CLI-only excludes. No special recovery logic needed beyond what `try_load()` already provides.

**Verify**: `cargo test` — config parsing works.

---

### Step 5: Add --exclude-dir CLI flags + wiring

**Files**: `sentrux-bin/src/main_impl.rs`
**FRs**: FR-001, FR-002, FR-003, FR-005, FR-010
**Depends on**: Steps 1-4

Changes:
1. Add to `Check` subcommand:
   ```rust
   #[arg(long = "exclude-dir", value_name = "DIR")]
   exclude_dirs: Vec<String>,
   ```
2. Add same to `Gate` and `Scan` subcommands.

3. Add normalization helper (module-level):
   ```rust
   fn normalize_exclude_dir(raw: &str) -> Option<String> {
       let trimmed = raw.trim_end_matches('/');
       if trimmed.is_empty() { return None; }
       // Extract last path component if separators present
       let name = trimmed.rsplit('/').next().unwrap_or(trimmed);
       let name = name.rsplit('\\').next().unwrap_or(name);
       if name.is_empty() { None } else { Some(name.to_string()) }
   }
   ```

4. Add merge helper:
   ```rust
   fn build_exclude_set(cli_excludes: &[String], config: Option<&RulesConfig>) -> HashSet<String> {
       let mut set = HashSet::new();
       for raw in cli_excludes {
           if let Some(name) = normalize_exclude_dir(raw) {
               set.insert(name);
           }
       }
       if let Some(config) = config {
           set.extend(config.exclude_dirs_set());
       }
       set
   }
   ```

5. Update `run_check()`:
   - Already loads `RulesConfig` via `try_load()`
   - Build exclude set from CLI flags + config
   - Pass to `cli_scan_limits()` (or construct `ScanLimits` with `exclude_dirs`)

6. Update `run_gate()`:
   - **New**: load `RulesConfig::try_load(root)` for the `[scan]` section (gate doesn't need constraints/layers/boundaries, but loading the full config is harmless and simpler)
   - Build exclude set from CLI flags + config
   - Pass to scan

7. Update `cli_scan_limits()` to accept `exclude_dirs: HashSet<String>` parameter.

8. Update GUI scan launch path to thread `exclude_dirs` from CLI to `ScanCommand::FullScan`.

**Verify**: `cargo build` — CLI compiles. Manual test: `sentrux check --exclude-dir test .`

---

### Step 6: MCP handler parity

**Files**: `sentrux-core/src/app/mcp_server/handlers.rs`
**FRs**: FR-009
**Depends on**: Step 1

Changes:
1. Add `exclude_dirs` parameter to MCP scan tool definition
2. Parse from tool call arguments
3. Build `HashSet` from the provided list
4. Pass to `ScanLimits` when constructing for `scan_directory`

**Verify**: MCP scan tool accepts and respects `exclude_dirs`.

---

### Step 7: Integration tests

**Files**: New test file or extend existing scanner tests
**FRs**: All
**Depends on**: Steps 1-5

Changes:
1. Test: scan with `exclude_dirs` containing a known dir → verify zero files from that dir in results
2. Test: scan without `exclude_dirs` → verify files from that dir ARE present (backward compat)
3. Test: config `[scan]` section parsing with various shapes (missing, empty, populated, malformed)
4. Test: normalize_exclude_dir edge cases

**Verify**: `cargo test` — all new tests pass, all existing tests pass.

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Removing `Copy` from `ScanLimits` breaks something | Very Low | Low | All usage verified as by-ref; `Clone` preserved |
| Gate loading rules.toml causes unexpected behavior | Low | Medium | Gate only reads `[scan]` section; constraints/layers/boundaries are not evaluated |
| `process_walk_entry` closure captures exclude_dirs | Low | Low | Use `Arc<HashSet>` if needed for `Send + Sync` in parallel walker |
| Performance regression from HashSet lookup | Negligible | None | HashSet::contains is O(1); exclude lists are tiny |

## Dependencies

```
Step 1 (ScanLimits) ─┬─→ Step 2 (scanner filtering)
                     ├─→ Step 3 (rescan filtering)
                     ├─→ Step 5 (CLI wiring) ──→ Step 7 (tests)
                     └─→ Step 6 (MCP)
Step 4 (config) ─────────→ Step 5 (CLI wiring)
```

Steps 2, 3, 4, and 6 can be done in parallel after Step 1.
