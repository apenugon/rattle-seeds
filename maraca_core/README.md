# maraca_core

**100% mathematically spec-verified** core of the `maraca` zero-Bazel build system and zero-trust package manager: subcommand routing, deterministic build-DAG & stale-cache purge planner, topological workspace waves, zero-trust `[policy]` evaluator, and contract-weakening diff.

| | |
|---|---|
| Verification | **100% `full_spec` (18/18)** — every public function proved against `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Proof-level mutation kill rate | **100%** (24/24 mutants killed, `maraca audit --mutate`) |
| Tests | **6/6 passing** (`maraca verify`) |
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
| `parse_subcommand(cmd)` | exact routing for all 27 subcommands plus `shake → Verify` |
| `subcommand_needs_toolchain` / `subcommand_enforces_policy` | exact per-variant toolchain / policy gates |
| `is_valid_pkg_name(name)` | exact 1..=128 byte `[A-Za-z_][A-Za-z0-9_]*` spec |
| `is_safe_rel_path(path)` | exact relative-path guard: no leading `/`, NUL, backslash, or `..` |
| `step_rank(step)` | exact monotone rank for every `BuildStep` |
| `needs_cache_purge(source, compiler)` | exact `source_changed ‖ compiler_changed` |
| `canonical_std_count()` | exact constant `7` |
| `plan_crate_steps(...)` | exact step sequence for all flag combinations |
| `is_monotone_step_plan(steps)` | exact rank-monotonicity check |
| `topo_order_dag(n, deps, dependents)` | exact smallest-index Kahn topological order (`≤ 4096` crates) |
| `assign_parallel_waves(n, deps, dependents)` | exact wave assignment for parallel build swarms |
| `evaluate_dep_trust(...)` | exact six-tier zero-trust policy decision (`Strict` … `Permissive`) |
| `classify_contract_change(...)` | exact contract-weakening verdict |
| `is_vacuous_ensures_bytes(clause)` | exact vacuous-contract detector |
| `is_valid_sha256_hex(hex)` | exact 64-character hex digest validator |
| `evaluate_lock_entry(...)` | exact lockfile drift verdict (`Match` / `VersionDrift` / `SourceDrift` / `ChecksumDrift` / `CompilerDrift` / `ProofRegression`) |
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
maraca audit --mutate   # 24/24 mutants killed (100%), 18/18 full_spec, PASSED ✓
maraca verify           # 6/6 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).