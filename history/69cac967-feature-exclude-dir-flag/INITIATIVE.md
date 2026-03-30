# Initiative: exclude-dir-flag

**Type**: feature
**Status**: complete
**Created**: 2026-03-30
**ID**: 69cac967-feature-exclude-dir-flag

## Steps

| Step | Status | Updated |
|------|--------|--------|
| spec | complete | 2026-03-30 |
| plan | complete | 2026-03-30 |
| tasks | complete | 2026-03-30 |
| implement | complete | 2026-03-30 |

## Description

Add `--exclude-dir` CLI flag (repeatable) and `[scan].exclude_dirs` config to sentrux, allowing users to exclude directories from scanning across all entry points (check, gate, scan, MCP).

## Completion

**Completed**: 2026-03-30
**Duration**: Same day

### Outcomes
- Feature: `--exclude-dir` CLI flag on check, gate, scan commands — Complete
- Feature: `[scan]` config section in `.sentrux/rules.toml` — Complete
- Feature: CLI + config exclusion merge (union) — Complete
- Feature: Scanner filtering across git, walk, and rescan paths — Complete
- Feature: MCP `scan` tool `exclude_dirs` parameter — Complete
- Feature: GUI scan path threading — Complete

### Files Changed (11)
- `sentrux-core/src/analysis/scanner/common.rs` — ScanLimits + should_exclude_user_dir
- `sentrux-core/src/analysis/scanner/mod.rs` — Scanner filtering + integration tests
- `sentrux-core/src/analysis/scanner/rescan.rs` — Rescan filtering
- `sentrux-core/src/metrics/rules/mod.rs` — ScanConfig + load_from_str
- `sentrux-core/src/metrics/rules/tests.rs` — Config parsing tests
- `sentrux-core/src/app/scanning.rs` — GUI scan exclude_dirs wiring
- `sentrux-core/src/app/scanning_tests.rs` — ScanLimits::default()
- `sentrux-core/src/app/state.rs` — AppState.exclude_dirs field
- `sentrux-core/src/app/update_loop.rs` — SentruxApp::new accepts exclude_dirs
- `sentrux-core/src/app/mcp_server/handlers.rs` — MCP scan tool exclude_dirs
- `sentrux-core/src/app/mcp_server/mod.rs` — McpState.exclude_dirs
- `sentrux-core/src/metrics/arch/tests2.rs` — ScanLimits construction fix
- `sentrux-bin/src/main_impl.rs` — CLI flags + helpers + tests

### Tests
- 322 tests pass (6 new), 0 failures
- Zero clippy warnings from new code
