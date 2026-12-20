# maraca_planner

Formally verified whole-program x86-64 Linux ELF binary for the maraca zero-Bazel build system and zero-trust package manager: machine-verified subcommand routing, build step planning, topological DAG waves, policy audit verdicts, and contract-weakening classification. Built on 18/18 `full_spec` `maraca_core` functions. Zero axioms, zero proof holes.

| | |
|---|---|
| Verification | **100% `full_spec`** — planner-local parsers proved against `specs/Lib.antt`; build/policy logic delegated to `maraca_core` (all `full_spec`) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add maraca_planner
```

```toml
[dependencies]
maraca_planner = "0.3.0"
```

## Proven API (`specs/Lib.antt` + `maraca_core`)

Planner-local parsing is machine-checked in `specs/Lib.antt`; all higher-level build/policy/dependency logic is delegated to `maraca_core` whose 18 public functions are all `full_spec`.

| Function | Proven property |
|---|---|
| `parse_bool_flag(b) -> Option<bool>` | equals `parse_bool_flag_spec`: `b"1"\|b"true" -> Some(true)`, `b"0"\|b"false" -> Some(false)` |
| `parse_usize_bounded(b, max_val) -> Option<usize>` | equals `parse_usize_bounded_spec`: decimal string bounded by `max_val` (max 10 digits) |
| `parse_trust_level(b) -> Option<TrustLevel>` | equals `parse_trust_level_code_spec`: maps `"untrusted"\|"sandboxed"\|"trusted"` etc. to enum |
| `parse_edge_pair(b, limit) -> Option<(usize, usize)>` | equals `parse_edge_pair_spec`: `"a:b"` edge pair bounded by `limit` |
| `subcommand_label(cmd) -> &'static [u8]` | equals `subcommand_label_by_code`: exact static ASCII label per subcommand |
| `build_step_label(step) -> &'static [u8]` | equals `build_step_label_by_code`: exact static ASCII label per build step |
| *maraca_core (18 fns)* | `parse_subcommand`, `plan_crate_steps`, `topo_order_dag`, `assign_parallel_waves`, `evaluate_lock_entry`, `lock_drift_blocks_build`, `needs_cache_purge`, `is_monotone_step_plan`, `is_safe_rel_path`, `is_valid_pkg_name`, `is_valid_sha256_hex`, `is_vacuous_ensures_bytes`, `classify_contract_change`, `evaluate_dep_trust`, `subcommand_enforces_policy`, `subcommand_needs_toolchain` — all `full_spec` in `maraca_core` |

## Usage

```rust
use maraca_planner::{parse_bool_flag, parse_usize_bounded, parse_trust_level, subcommand_label};
use maraca_core::Subcommand;

// Machine-checked boolean parsing
assert_eq!(parse_bool_flag(b"true"), Some(true));
assert_eq!(parse_bool_flag(b"false"), Some(false));
assert_eq!(parse_bool_flag(b"maybe"), None);

// Bounded numeric parsing
assert_eq!(parse_usize_bounded(b"42", 1000), Some(42));
assert_eq!(parse_usize_bounded(b"1001", 1000), None);

// Trust level parsing
assert_eq!(parse_trust_level(b"trusted").is_some(), true);
assert_eq!(parse_trust_level(b"unknown").is_some(), false);

// Exact subcommand labels
assert!(!subcommand_label(Subcommand::Build).is_empty());
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```