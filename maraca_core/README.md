# maraca_core

Verified core of the maraca zero-Bazel build system and zero-trust package manager: CLI routing, package/path validation, deterministic build plans, Kahn DAG ordering, parallel wave assignment, policy checks, and lockfile drift gates.

| | |
|---|---|
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **18/18 `full_spec`** — every public function proved against `specs/Lib.antt` |
| Axioms / holes | **0 / 0** |
| Runtime | zero dependencies, zero `unsafe`, every function `#[total]` |

## Install

```sh
maraca add maraca_core
```

```toml
[dependencies]
maraca_core = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_subcommand(cmd)` | exact routing for all 27 subcommands plus `shake -> Verify` |
| `subcommand_needs_toolchain(cmd)` | exact per-variant toolchain requirement |
| `subcommand_enforces_policy(cmd)` | exact per-variant policy gate |
| `is_valid_pkg_name(name)` | exact 1..=128 byte `[A-Za-z_][A-Za-z0-9_]*` spec |
| `is_safe_rel_path(path)` | exact relative path guard: no leading `/`, NUL, backslash, or `..` |
| `step_rank(step)` | exact monotone rank for every `BuildStep` |
| `needs_cache_purge(source, compiler)` | exact `source_changed || compiler_changed` |
| `canonical_std_count()` | exact constant `7` |
| `plan_crate_steps(...)` | exact step sequence for all 32 flag combinations |
| `is_monotone_step_plan(steps)` | exact rank monotonicity check |
| `topo_order_dag(n, deps, dependents)` | exact smallest-index Kahn topological order |
| `assign_parallel_waves(n, deps, dependents)` | exact Bellman-Ford wave assignment |
| `evaluate_dep_trust(...)` | exact six-tier zero-trust policy decision |
| `classify_contract_change(...)` | exact contract-weakening verdict |
| `is_vacuous_ensures_bytes(clause)` | exact vacuous-contract detector |
| `is_valid_sha256_hex(hex)` | exact 64-character hex digest validator |
| `evaluate_lock_entry(...)` | exact lockfile drift verdict |
| `lock_drift_blocks_build(...)` | exact `--locked` / `--frozen` halt gate |

## Usage

```rust
use maraca_core::{parse_subcommand, is_safe_rel_path, subcommand_enforces_policy, Subcommand};

assert_eq!(parse_subcommand(b"shake"), Some(Subcommand::Verify));
assert!(subcommand_enforces_policy(Subcommand::Add));
assert!(is_safe_rel_path(b"src/lib.rt"));
assert!(!is_safe_rel_path(b"../src/lib.rt"));
```

## Verify

```sh
maraca audit
```