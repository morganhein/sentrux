# Technical Spec: --exclude-dir Flag & Config Exclusions

## Architecture Overview

```
CLI flags (--exclude-dir)  ──┐
                              ├──→  HashSet<String>  ──→  ScanLimits.exclude_dirs
Config ([scan] section)   ──┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    ▼                    ▼                    ▼
            collect_paths_git    collect_paths_walk    rescan_changed
            (should_exclude_     (should_exclude_      (should_exclude_
             user_dir)            user_dir)             user_dir)
```

## Data Flow

1. **CLI parsing** (`main_impl.rs`): Clap collects `Vec<String>` from `--exclude-dir` flags
2. **Normalization** (`main_impl.rs`): Strip trailing `/`, extract last path component
3. **Config merge** (`main_impl.rs`): Union CLI excludes with `rules.toml` `[scan].exclude_dirs`
4. **ScanLimits construction** (`main_impl.rs`): Populate `exclude_dirs: HashSet<String>`
5. **Scanner filtering** (`scanner/mod.rs`): Each path-collection function checks `limits.exclude_dirs` alongside `ALL_IGNORED_DIRS`

## API Changes

### ScanLimits (common.rs)

```rust
// BEFORE
#[derive(Debug, Clone, Copy)]
pub struct ScanLimits {
    pub max_file_size_kb: u64,
    pub max_parse_size_kb: usize,
    pub max_call_targets: usize,
}

// AFTER
#[derive(Debug, Clone)]
pub struct ScanLimits {
    pub max_file_size_kb: u64,
    pub max_parse_size_kb: usize,
    pub max_call_targets: usize,
    pub exclude_dirs: std::collections::HashSet<String>,
}

impl Default for ScanLimits {
    fn default() -> Self {
        Self {
            max_file_size_kb: 2048,
            max_parse_size_kb: 512,
            max_call_targets: 5,
            exclude_dirs: std::collections::HashSet::new(),
        }
    }
}
```

### New filtering helper (common.rs)

```rust
pub(crate) fn should_exclude_user_dir(name: &str, user_excludes: &std::collections::HashSet<String>) -> bool {
    should_ignore_dir(name) || user_excludes.contains(name)
}
```

### RulesConfig extension (rules/mod.rs)

```rust
#[derive(Debug, Clone, Deserialize, Default)]
pub struct ScanConfig {
    #[serde(default)]
    pub exclude_dirs: Vec<String>,
}

// In RulesConfig:
#[serde(default)]
pub scan: ScanConfig,
```

### CLI subcommand extension (main_impl.rs)

```rust
// Added to Check, Gate, Scan subcommands:
#[arg(long = "exclude-dir", value_name = "DIR")]
exclude_dirs: Vec<String>,
```

### rules.toml format

```toml
# Existing sections unchanged
[constraints]
max_cycles = 0

# New optional section
[scan]
exclude_dirs = ["generated", "fixtures", "testdata"]
```

## Backward Compatibility

- `ScanLimits` without explicit `exclude_dirs` → use `..ScanLimits::default()` or `exclude_dirs: HashSet::new()`
- Missing `[scan]` section in rules.toml → defaults to empty `ScanConfig` via `#[serde(default)]`
- No `--exclude-dir` flags → empty `Vec`, empty `HashSet`, no filtering change
- `Copy` removal: verified zero usage of copy semantics across the codebase

## Traceability Matrix

| FR | Implementation |
|----|---------------|
| FR-001 | Clap `--exclude-dir` on `Check` subcommand |
| FR-002 | Clap `--exclude-dir` on `Gate` + gate loads `RulesConfig` for `[scan]` |
| FR-003 | Clap `--exclude-dir` on `Scan` subcommand |
| FR-004 | `ScanConfig` struct + `RulesConfig.scan` field |
| FR-005 | `build_exclude_set()` merges CLI + config |
| FR-006 | `should_exclude_user_dir()` called in git, walk, rescan paths |
| FR-007 | Component matching via path component iteration (existing pattern) |
| FR-008 | `#[serde(default)]` + empty `HashSet::new()` default |
| FR-009 | MCP handler accepts `exclude_dirs` param |
| FR-010 | `normalize_exclude_dir()` strips slashes, extracts last component |
