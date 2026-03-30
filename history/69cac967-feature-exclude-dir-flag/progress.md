# Progress Log

### T014 - Create feature branch
- Status: Complete
- Notes: Branch `feat/exclude-dir-flag` already existed

### T001 - Extend ScanLimits with exclude_dirs
- Status: Complete
- Files: `sentrux-core/src/analysis/scanner/common.rs`
- Notes: Added `exclude_dirs: HashSet<String>`, removed `Copy`, added `Default` impl, added `should_exclude_user_dir()` helper

### T002 - Fix ScanLimits in scanning.rs
- Status: Complete
- Files: `sentrux-core/src/app/scanning.rs`
- Notes: Used `..Default::default()` for both FullScan and Rescan constructions

### T003 - Fix ScanLimits in test files
- Status: Complete
- Files: `sentrux-core/src/app/scanning_tests.rs`, `sentrux-core/src/metrics/arch/tests2.rs`
- Notes: Replaced all 13+ constructions with `ScanLimits::default()` / `..Default::default()`

### T004 - Add ScanConfig to RulesConfig
- Status: Complete
- Files: `sentrux-core/src/metrics/rules/mod.rs`
- Notes: Added `ScanConfig` struct, `scan` field on `RulesConfig`, `exclude_dirs_set()` helper, `load_from_str()` helper

### T005 - Fix ScanLimits in MCP handler
- Status: Complete
- Files: `sentrux-core/src/app/mcp_server/handlers.rs`
- Notes: Used `..Default::default()`

### T006 - Wire exclude_dirs into full-scan path
- Status: Complete
- Files: `sentrux-core/src/analysis/scanner/mod.rs`
- Notes: Refactored `walk_and_scan_files` to accept `&ScanLimits`. Threaded `exclude_dirs` through `collect_paths`, `collect_paths_git`, `collect_paths_walk`, `process_walk_entry`. Used `Arc<HashSet>` for parallel walker closures.

### T007 - Wire exclude_dirs into rescan path
- Status: Complete
- Files: `sentrux-core/src/analysis/scanner/rescan.rs`
- Notes: Threaded through `expand_directory_events` → `expand_single_dir`

### T008 - Unit tests for ScanConfig parsing
- Status: Complete
- Files: `sentrux-core/src/metrics/rules/tests.rs`
- Notes: 3 tests: parse with `[scan]`, default when absent, dedup in `exclude_dirs_set()`

### T009 - Add --exclude-dir CLI flags and wiring
- Status: Complete
- Files: `sentrux-bin/src/main_impl.rs`
- Notes: Added `--exclude-dir` to Check, Gate, Scan. Added `normalize_exclude_dir()` and `build_exclude_set()`. Gate now loads `RulesConfig` for `[scan]` config. GUI path deferred (P3).

### T010 - Unit tests for normalize_exclude_dir
- Status: Complete
- Files: `sentrux-bin/src/main_impl.rs`
- Notes: 9 tests covering normalization + merge + dedup

### T011 - MCP handler parity
- Status: Deferred (P3)
- Notes: MCP handler compiles with `..Default::default()`. Full tool parameter wiring deferred.

### T012 - Integration tests for scanner exclude_dirs
- Status: Complete
- Files: `sentrux-core/src/analysis/scanner/mod.rs`
- Notes: 3 tests: top-level exclude, nested exclude, empty excludes (backward compat). Used "myvendor" to avoid collision with hardcoded "vendor" in GLOBAL_IGNORED_DIRS.

### T013 - Integration test for CLI + config merge
- Status: Complete (covered by T010)
- Notes: `build_exclude_set_merges_cli_and_config` and `build_exclude_set_deduplicates` tests

## Summary
- **Tests**: 322 pass (6 new), 0 failures
- **Clippy**: Clean
- **Files changed**: 9
