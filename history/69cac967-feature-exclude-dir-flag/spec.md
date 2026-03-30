# Feature Specification: --exclude-dir Flag & Config Exclusions

**Feature Branch**: `69cac967-feature-exclude-dir-flag`
**Created**: 2026-03-30
**Status**: Draft
**Input**: User wants `--exclude-dir` CLI flag (repeatable) and config-based directory exclusions for sentrux scanning.

## User Scenarios & Testing

### User Story 1 - CLI Directory Exclusion (Priority: P1)

A developer runs `sentrux check .` or `sentrux gate .` on a project that contains directories they want excluded from analysis (e.g., generated code, vendored dependencies not in the hardcoded list, test fixtures). They pass `--exclude-dir <name>` one or more times to exclude those directories.

**Why this priority**: This is the core ask — immediate, per-invocation control without modifying any config files.

**Independent Test**: Run `sentrux check --exclude-dir generated --exclude-dir fixtures .` and verify those directories are absent from scan results.

**Acceptance Scenarios**:

1. **Given** a project with a `generated/` directory containing Rust files, **When** the user runs `sentrux check --exclude-dir generated .`, **Then** no files from `generated/` appear in the scan results or metrics.
2. **Given** the user passes `--exclude-dir` twice with different directory names, **When** the scan runs, **Then** both directories are excluded.
3. **Given** the user passes `--exclude-dir` with a directory name that doesn't exist in the project, **When** the scan runs, **Then** the scan completes normally (silently ignored).
4. **Given** a nested directory `src/vendor/lib/`, **When** the user passes `--exclude-dir vendor`, **Then** all files under any `vendor/` path component are excluded (matches component at any depth).
5. **Given** the user passes `--exclude-dir ""` (empty string), **When** the scan runs, **Then** the empty string is silently ignored (no crash, no effect).

---

### User Story 2 - Config-Based Directory Exclusion (Priority: P2)

A developer wants to permanently exclude certain directories for their project without passing CLI flags every time. They add exclusions to `.sentrux/rules.toml` under a `[scan]` section.

**Why this priority**: Config-based exclusions eliminate repetitive flag passing and become the project's shared convention (committed to git).

**Independent Test**: Add `[scan]` section with `exclude_dirs` to `.sentrux/rules.toml`, run `sentrux check .` without any flags, verify exclusions apply.

**Acceptance Scenarios**:

1. **Given** `.sentrux/rules.toml` contains `[scan]\nexclude_dirs = ["generated", "fixtures"]`, **When** the user runs `sentrux check .`, **Then** those directories are excluded from scan results.
2. **Given** config excludes `["generated"]` and CLI passes `--exclude-dir fixtures`, **When** the scan runs, **Then** both `generated/` and `fixtures/` are excluded (union of both sources).
3. **Given** a project with no `[scan]` section in rules.toml, **When** the scan runs, **Then** behavior is unchanged from today (backward compatible).
4. **Given** a project with no `.sentrux/rules.toml` at all, **When** CLI `--exclude-dir` flags are passed, **Then** the CLI flags still work (config is optional).
5. **Given** a malformed `[scan]` section (e.g., `exclude_dirs = 42`), **When** the user runs `sentrux check .`, **Then** the command prints a warning about the invalid config and proceeds without config-based exclusions (does not crash).

---

### User Story 3 - Gate Command Exclusion (Priority: P2)

A developer runs `sentrux gate --save .` and later `sentrux gate .` with the same exclusions, ensuring the baseline and comparison use the same directory scope.

**Why this priority**: Gate is the CI-facing command; consistent exclusions between save and compare are essential for reliable regression detection.

**Independent Test**: Run `sentrux gate --save --exclude-dir generated .`, then `sentrux gate --exclude-dir generated .` and verify no degradation is falsely reported.

**Acceptance Scenarios**:

1. **Given** a project with `generated/` directory, **When** the user runs `sentrux gate --save --exclude-dir generated .`, **Then** the baseline reflects metrics without `generated/`.
2. **Given** the baseline was saved with `--exclude-dir generated`, **When** the user runs `sentrux gate --exclude-dir generated .`, **Then** comparison is apples-to-apples.
3. **Given** the `gate` command is run and a `.sentrux/rules.toml` exists with `[scan]` exclusions, **When** the gate command scans, **Then** config-based exclusions apply (gate must load the `[scan]` section from rules.toml).

---

### User Story 4 - GUI Scan Exclusion (Priority: P3)

A developer opens the sentrux GUI via `sentrux scan --exclude-dir vendor .` and the visualization excludes the specified directories.

**Why this priority**: GUI is the least likely path to need CLI flags (interactive users can collapse/ignore dirs visually), but consistency across all commands matters.

**Independent Test**: Run `sentrux scan --exclude-dir vendor .` and verify the treemap does not contain `vendor/` files.

**Acceptance Scenarios**:

1. **Given** a project with `vendor/` directory, **When** the user runs `sentrux scan --exclude-dir vendor .`, **Then** the treemap visualization excludes `vendor/` entirely.

---

### User Story 5 - MCP Handler Exclusion (Priority: P3)

An AI agent calls the sentrux MCP `scan` tool with an `exclude_dirs` parameter, and the scan results exclude those directories.

**Why this priority**: MCP is a programmatic interface; AI agents need the same filtering capability as CLI users.

**Independent Test**: Call the MCP `scan` tool with `exclude_dirs: ["generated"]` and verify those directories are absent from results.

**Acceptance Scenarios**:

1. **Given** an MCP `scan` call with `exclude_dirs: ["generated"]`, **When** the scan runs, **Then** results exclude `generated/` files.

---

### Edge Cases

- `--exclude-dir` matches a name already in `GLOBAL_IGNORED_DIRS` → no effect, silently redundant.
- Trailing slashes (`--exclude-dir vendor/`) → strip trailing slashes during CLI arg normalization (before merging into the set).
- Path-like input (`--exclude-dir src/vendor`) → extract the last path component (`vendor`), normalize during CLI arg parsing. Log a debug warning that path separators were stripped.
- Duplicate values (`--exclude-dir vendor --exclude-dir vendor`) → deduplicated by HashSet, no effect.
- Rescan path: incremental rescan (`rescan_changed`) must also respect exclusions since it uses the same `ScanLimits`.

## Requirements

### Functional Requirements

- **FR-001**: `sentrux check` MUST accept `--exclude-dir <DIR>` flag, repeatable, to exclude directories by component name.
- **FR-002**: `sentrux gate` MUST accept `--exclude-dir <DIR>` flag with the same semantics. Gate MUST load the `[scan]` section from `.sentrux/rules.toml` to apply config-based exclusions.
- **FR-003**: `sentrux scan` MUST accept `--exclude-dir <DIR>` flag with the same semantics.
- **FR-004**: `.sentrux/rules.toml` MUST support a `[scan]` section with `exclude_dirs = [...]` array.
- **FR-005**: CLI `--exclude-dir` and config `exclude_dirs` MUST be merged (union) — both sources contribute exclusions.
- **FR-006**: Excluded directories MUST be filtered from all three scan paths: git-based collection (`collect_paths_git`), filesystem walk (`collect_paths_walk`), and incremental rescan (`rescan_changed`).
- **FR-007**: Exclusion MUST match on path component name (not full path prefix), consistent with existing `should_ignore_dir()` behavior.
- **FR-008**: The feature MUST be backward compatible — no `[scan]` section or `--exclude-dir` flags means existing behavior unchanged.
- **FR-009**: MCP `scan` tool MUST accept an `exclude_dirs` parameter with the same semantics.
- **FR-010**: CLI `--exclude-dir` values MUST be normalized: strip trailing slashes and extract last path component if separators are present.

### Key Entities

- **ScanLimits**: Existing struct that flows through the scan pipeline. Extended with `exclude_dirs: HashSet<String>`.
- **ScanConfig**: New config section in `RulesConfig` representing scan-time settings (initially just `exclude_dirs`).

## Success Criteria

### Measurable Outcomes

- **SC-001**: Running `sentrux check --exclude-dir <dir> .` produces scan results with zero files from the excluded directory.
- **SC-002**: Adding `[scan]\nexclude_dirs = ["x"]` to rules.toml excludes `x/` without any CLI flags.
- **SC-003**: All existing tests continue to pass (no regressions).
- **SC-004**: Running `sentrux gate --save --exclude-dir x .` followed by `sentrux gate --exclude-dir x .` with no code changes reports zero degradation.

## Testing Requirements

### Test Strategy

- Integration tests that create temp directories with known structure, scan with exclusions, and verify file counts.
- Unit tests for config parsing (deserialize `[scan]` section, including malformed input).
- Existing scanner tests continue to pass with `exclude_dirs` defaulting to empty.

### FR to Test Mapping

| FR | Test Type | Description |
|----|-----------|-------------|
| FR-001 | Integration | `check --exclude-dir` excludes files from scan results |
| FR-002 | Integration | `gate --exclude-dir` + config exclusions apply correctly |
| FR-003 | Integration | `scan --exclude-dir` excludes files from GUI scan |
| FR-004 | Unit | Deserialize rules.toml with `[scan]` section; verify default when absent |
| FR-005 | Integration | Merge CLI + config excludes, verify union behavior |
| FR-006 | Integration | Test all three scan paths (git, walk, rescan) with exclusions |
| FR-007 | Integration | Test nested dir matching (`src/vendor/lib.rs` excluded by `vendor`) |
| FR-008 | Integration | Scan without excludes produces same results as today |
| FR-010 | Unit | Normalize `vendor/` → `vendor`, `src/vendor` → `vendor` |

### Edge Case Coverage

- Trailing slashes in dir names → strip and match
- Path-like input (`src/vendor`) → extract last component
- Empty exclude list → no filtering change
- Empty string exclude → silently ignored
- Nonexistent directory name → silently ignored
- Malformed `[scan]` config → warning, proceed without config excludes
