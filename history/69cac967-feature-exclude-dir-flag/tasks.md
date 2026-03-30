# Tasks: --exclude-dir Flag & Config Exclusions

**Complexity**: Medium (10 files, ~150-200 LOC)
**Total tasks**: 14
**Parallel opportunities**: T002-T005 after T001; T008 parallel with T006-T007

## Critical Path

```
T001 → T002 ──→ T006 → T009 → T010 → T011
     → T003 ─┘
     → T004 → T007 → T009
     → T005
     → T008
```

## Tasks

### Phase 1: Foundation

- [ ] T001 [FR-007,FR-008] **Extend ScanLimits with exclude_dirs** — `sentrux-core/src/analysis/scanner/common.rs`
  - Add `pub exclude_dirs: std::collections::HashSet<String>` field
  - Remove `Copy` from derives (keep `Debug, Clone`)
  - Implement `Default` for `ScanLimits` (max_file_size_kb: 2048, max_parse_size_kb: 512, max_call_targets: 5, exclude_dirs: empty)
  - Add `pub(crate) fn should_exclude_user_dir(name: &str, user_excludes: &HashSet<String>) -> bool` that checks both `should_ignore_dir(name)` and `user_excludes.contains(name)`
  - **Acceptance**: `cargo check` passes

### Phase 2: Fix compilation (parallel after T001)

- [ ] T002 [P] [FR-008] **Fix ScanLimits constructions in scanning.rs** — `sentrux-core/src/app/scanning.rs`
  - Add `exclude_dirs: HashSet::new()` to `ScanLimits` constructions at lines ~545 and ~591
  - **Acceptance**: File compiles

- [ ] T003 [P] [FR-008] **Fix ScanLimits constructions in test files** — `sentrux-core/src/metrics/arch/tests2.rs`, `sentrux-core/src/app/scanning_tests.rs`
  - Add `exclude_dirs: HashSet::new()` to all `ScanLimits` constructions (13+ sites in scanning_tests.rs, 1 in tests2.rs)
  - Prefer `..ScanLimits::default()` where it simplifies
  - **Acceptance**: `cargo test` compiles

- [ ] T004 [P] [FR-004] **Add ScanConfig to RulesConfig** — `sentrux-core/src/metrics/rules/mod.rs`
  - Add `ScanConfig` struct with `#[derive(Debug, Clone, Deserialize, Default)]` and `exclude_dirs: Vec<String>` field (`#[serde(default)]`)
  - Add `#[serde(default)] pub scan: ScanConfig` to `RulesConfig`
  - Add `pub fn exclude_dirs_set(&self) -> HashSet<String>` helper on `RulesConfig`
  - **Acceptance**: Existing rules tests pass; new `[scan]` section parses correctly

- [ ] T005 [P] [FR-009] **Fix ScanLimits construction in MCP handler** — `sentrux-core/src/app/mcp_server/handlers.rs`
  - Add `exclude_dirs: HashSet::new()` to `ScanLimits` construction in `do_scan()` (~line 29)
  - **Acceptance**: File compiles

### Phase 3: Core scanner wiring

- [ ] T006 [FR-006,FR-007] **Wire exclude_dirs into full-scan path** — `sentrux-core/src/analysis/scanner/mod.rs`
  - Refactor `walk_and_scan_files` to accept `&ScanLimits` instead of individual `max_file_size: u64, max_parse_size_kb: usize`
  - Update `scan_directory` to pass `limits` to `walk_and_scan_files`
  - Thread `&limits.exclude_dirs` to `collect_paths()`, then to `collect_paths_git()` and `collect_paths_walk()`
  - In `collect_paths_git()` (~line 138): replace `should_ignore_dir(n)` with `should_exclude_user_dir(n, &exclude_dirs)`
  - In `collect_paths_walk()` filter_entry (~line 190) and walker body dir check (~line 208): add `exclude_dirs` check
  - In `process_walk_entry()` path-component check (~line 65): replace `should_ignore_dir(name)` with `should_exclude_user_dir(name, &exclude_dirs)`. Note: `process_walk_entry` needs access to `exclude_dirs` — either pass as param or move the check into the caller's closure.
  - **Acceptance**: `cargo test` passes; scan with non-empty `exclude_dirs` in `ScanLimits` filters directories

- [ ] T007 [FR-006] **Wire exclude_dirs into rescan path** — `sentrux-core/src/analysis/scanner/rescan.rs`
  - At ~line 138 where `should_ignore_dir` is called: replace with `should_exclude_user_dir(name, &limits.exclude_dirs)`
  - Check `expand_directory_events()` for any dir filtering that needs the same treatment
  - **Acceptance**: `cargo check` passes; rescan respects exclude_dirs

### Phase 4: CLI + config wiring

- [ ] T008 [P] [FR-004] **Add unit tests for ScanConfig parsing** — `sentrux-core/src/metrics/rules/mod.rs` (or tests.rs)
  - Test: rules.toml with `[scan]\nexclude_dirs = ["generated"]` → parsed correctly
  - Test: rules.toml without `[scan]` section → `ScanConfig::default()` (empty)
  - Test: `exclude_dirs_set()` returns correct `HashSet`
  - **Acceptance**: `cargo test` passes

- [ ] T009 [FR-001,FR-002,FR-003,FR-005,FR-010] **Add --exclude-dir CLI flags and wiring** — `sentrux-bin/src/main_impl.rs`
  - Add `#[arg(long = "exclude-dir", value_name = "DIR")] exclude_dirs: Vec<String>` to `Check`, `Gate`, `Scan` subcommands
  - Add `normalize_exclude_dir(raw: &str) -> Option<String>` — strip trailing `/`, extract last path component
  - Add `build_exclude_set(cli: &[String], config: Option<&RulesConfig>) -> HashSet<String>` — merge CLI + config, normalize each entry
  - Update `run_check()`: build exclude set from CLI flags + loaded `RulesConfig`, pass to `ScanLimits`
  - Update `run_gate()`: load `RulesConfig::try_load(root)` for `[scan]` section, build exclude set, pass to `ScanLimits`
  - Update `cli_scan_limits()` to accept `exclude_dirs: HashSet<String>` parameter
  - Update GUI launch path: thread `exclude_dirs` from `Scan` subcommand to `ScanLimits`
  - **Acceptance**: `cargo build` succeeds; `sentrux check --exclude-dir test .` runs and excludes `test/`

- [ ] T010 [FR-010] **Add unit tests for normalize_exclude_dir** — `sentrux-bin/src/main_impl.rs` (or separate test module)
  - Test: `"vendor"` → `Some("vendor")`
  - Test: `"vendor/"` → `Some("vendor")`
  - Test: `"src/vendor"` → `Some("vendor")`
  - Test: `"src/vendor/"` → `Some("vendor")`
  - Test: `""` → `None`
  - Test: `"/"` → `None`
  - **Acceptance**: `cargo test` passes

### Phase 5: MCP parity

- [ ] T011 [FR-009] **Add exclude_dirs to MCP scan tool** — `sentrux-core/src/app/mcp_server/handlers.rs`
  - Accept `exclude_dirs` parameter in scan tool definition (JSON array of strings)
  - Parse from tool call arguments, default to empty
  - Build `HashSet` and pass to `ScanLimits` in `do_scan()`
  - Update `do_scan()` signature to accept exclude_dirs
  - **Acceptance**: MCP scan tool with `exclude_dirs` filters directories

### Phase 6: Integration tests

- [ ] T012 [FR-006,FR-007] **Integration test: scanner exclude_dirs filtering** — new test in `sentrux-core/src/analysis/scanner/` or existing test file
  - Create temp dir with known structure (e.g., `src/main.rs`, `generated/out.rs`, `vendor/lib.rs`)
  - Scan with `exclude_dirs: {"generated"}` → verify `generated/out.rs` absent from snapshot
  - Scan with empty exclude_dirs → verify `generated/out.rs` present (backward compat)
  - Scan with `exclude_dirs: {"vendor"}` + nested path `src/vendor/dep.rs` → verify excluded
  - **Acceptance**: `cargo test` passes

- [ ] T013 [FR-005] **Integration test: CLI + config merge** — test in `sentrux-bin/` or `sentrux-core/`
  - Verify `build_exclude_set` merges CLI `["a"]` + config `["b"]` → `{"a", "b"}`
  - Verify deduplication: CLI `["a"]` + config `["a"]` → `{"a"}`
  - **Acceptance**: `cargo test` passes

### Phase 7: Branch creation

- [ ] T014 **Create feature branch and verify full test suite** — git operations
  - Create branch off `fix/ignore-tracked-dependency-dirs`
  - Run full `cargo test`
  - Run `cargo clippy`
  - **Acceptance**: All tests pass, no clippy warnings from new code

## Traceability

| FR | Tasks |
|----|-------|
| FR-001 | T009 |
| FR-002 | T009 |
| FR-003 | T009 |
| FR-004 | T004, T008 |
| FR-005 | T009, T013 |
| FR-006 | T006, T007, T012 |
| FR-007 | T001, T006, T012 |
| FR-008 | T001, T002, T003, T005 |
| FR-009 | T005, T011 |
| FR-010 | T009, T010 |

## Execution Order

**Sequential critical path**: T001 → T006 → T009 → T012

**Parallel opportunities**:
- After T001: T002, T003, T004, T005 can all run in parallel
- T008 can parallel with T006, T007
- T010 can parallel with T012, T013
- T014 should be first (branch creation) but can also be last (final verification)
