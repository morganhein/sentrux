---
status: complete
updated: 2026-03-30
---

# Research: --exclude-dir Flag & Config-Based Directory Exclusions

## Executive Summary

Sentrux currently filters directories via a hardcoded `GLOBAL_IGNORED_DIRS` list merged with per-language `ignored_dirs` from plugin.toml files. There is no user-facing mechanism to exclude additional directories — neither via CLI flag nor via `.sentrux/rules.toml` config. Adding both gives users project-specific control without modifying sentrux source or plugins.

## Findings

### Codebase Context

**CLI layer** (`sentrux-bin/src/main_impl.rs`):
- Uses Clap derive macros. Subcommands: `check`, `gate`, `scan`, `mcp`, `plugin`, `analytics`, `pro`, `login`.
- `check` and `gate` both call `analysis::scanner::scan_directory()` with identical signatures.
- `scan_directory` signature: `(root_path, on_progress, on_tree_ready, limits, cancel)` — no exclude parameter today.

**Scanner layer** (`sentrux-core/src/analysis/scanner/`):
- Two-phase: collect paths → parallel scan+parse.
- Path collection has two strategies:
  1. **Primary**: `collect_paths_git()` — runs `git ls-files -z`, filters each path component against `should_ignore_dir()`.
  2. **Fallback**: `collect_paths_walk()` — uses `ignore` crate's `WalkBuilder`, checks `should_ignore_dir()` both in `filter_entry` and `process_walk_entry`.
- `should_ignore_dir(name)` checks membership in `ALL_IGNORED_DIRS` (a `LazyLock<HashSet<String>>`).
- `ALL_IGNORED_DIRS` is initialized once from `GLOBAL_IGNORED_DIRS` + `lang_registry::all_ignored_dirs()`.

**Config layer** (`sentrux-core/src/metrics/rules/mod.rs`):
- `RulesConfig` struct deserializes `.sentrux/rules.toml` via serde.
- Fields: `constraints`, `language`, `layers`, `boundaries`.
- Loaded via `RulesConfig::try_load(root)` in the `check` command.
- The `gate` command does NOT currently load rules.toml — it only uses baseline.json.

**Key constraint**: `ALL_IGNORED_DIRS` is a `LazyLock` static, meaning it's immutable after first access. User-specified excludes cannot be injected into this static. They need a separate filtering path.

### Domain Knowledge

- `ripgrep` uses `--glob '!pattern'` for exclusions, applied per-invocation.
- `fd` uses `--exclude <pattern>` (repeatable).
- `tree-sitter-cli` uses `.tree-sitter/config.json` with `parser-directories` exclude.
- Common Rust pattern: accept `&[String]` or `&HashSet<String>` as parameter, merge with static defaults at call site.

## Decision Points

- [x] **D1**: Where do user excludes get checked? → Same filtering points as `should_ignore_dir()`, but passed as a parameter to `collect_paths*` functions rather than injected into the static.
- [x] **D2**: Should excludes be full paths or just directory names? → Directory names (path components), consistent with existing `should_ignore_dir()` behavior. This matches how `GLOBAL_IGNORED_DIRS` works.
- [x] **D3**: Where in rules.toml? → New top-level `[scan]` section with `exclude_dirs` array, keeping it separate from architectural constraints.
- [x] **D4**: Precedence? → CLI `--exclude-dir` flags merge with config `exclude_dirs` (union). No override/subtract semantics needed.

## Recommendations

1. **Add `exclude_dirs: &HashSet<String>` parameter to `scan_directory()` and propagate to `collect_paths*` functions.** This avoids mutating the global static and keeps the API explicit.
2. **Add `--exclude-dir` repeatable flag to `check`, `gate`, and `scan` subcommands.** These are the three commands that trigger a scan.
3. **Add `[scan]` section to `RulesConfig` with `exclude_dirs` field.** Load it in both `check` and `gate` commands, merge with CLI flags.
4. **MCP handlers should also accept exclude_dirs** as a tool parameter for parity.
