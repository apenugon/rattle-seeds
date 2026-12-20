# maraca_core

Formally verified core of the **maraca** zero-Bazel build system and zero-trust package manager: subcommand routing, deterministic build DAG & stale-cache purge planner, topological workspace waves, zero-trust `[policy]` evaluator, and contract-weakening diff. Zero dependencies, zero `unsafe`, zero axioms, zero proof holes.

| | |
|---|---|
| Version | `0.2.0` |
| Verification | **18/18 `full_spec`** — every public function carries a complete value-level mathematical spec in `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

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
| `parse_subcommand(cmd) -> Option<Subcommand>` | exact routing across all 27 subcommands incl. `shake → Verify` alias |
| `subcommand_needs_toolchain(cmd) -> bool` | exhaustive per-variant `elim`: true exactly for `Build/Test/Run/Verify/Install/Bench/Fmt` |
| `subcommand_enforces_policy(cmd) -> bool` | exhaustive per-variant `elim`: true exactly for the 9 policy-gated commands |
| `is_valid_pkg_name(name) -> bool` | exact `is_valid_pkg_name_spec`: 1..=128 `[A-Za-z_][A-Za-z0-9_]*`, no traversal/metacharacters |
| `is_safe_rel_path(path) -> bool` | exact spec: no leading `/`, no `..` segments, no NUL/backslash escapes |
| `step_rank(step) -> u8` | exhaustive per-variant `elim`: exact monotone stage ranks 0..=9 |
| `needs_cache_purge(source, compiler) -> bool` | exact `must_purge_cache = source ∨ compiler` |
| `canonical_std_count() -> usize` | proved constant `7` (canonical stdlib crate count) |
| `plan_crate_steps(is_bin, proved, tests, stale, recheck)` | step-for-step exact equality for **all 32 flag combinations** |
| `is_monotone_step_plan(steps) -> bool` | exact biconditional strict monotonicity via `is_monotone_by step_rank` |
| `topo_order_dag(n, deps, dependents) -> Option<Vec<usize>>` | equals `kahn_topo_spec`: deterministic smallest-index Kahn topological sort; `None` on cycle/OOB |
| `assign_parallel_waves(n, deps, dependents) -> Option<Vec<usize>>` | equals `assign_waves_spec`: Bellman-Ford parallel wave assignment |
| `evaluate_dep_trust(level, ...) -> bool` | exact biconditional across all 6 trust tiers (`Strict` … `Permissive`) |
| `classify_contract_change(...) -> ContractVerdict` | exact `Weakened` iff any of removed-ensures / added-requires / lost-total / gained-unconfined / trust-risk |
| `is_vacuous_ensures_bytes(clause) -> bool` | exact `is_vacuous_spec` for `""`, `"true"`, `"True"`, `"()"` |
| `is_valid_sha256_hex(hex) -> bool` | exact 64-char hex validation |
| `evaluate_lock_entry(...) -> LockVerdict` | exact priority classification across all 6 drift variants + `ProofRegression` |
| `lock_drift_blocks_build(frozen, locked, drift, missing) -> bool` | exact `--locked`/`--frozen` halt gate `(frozen ∨ locked) ∧ (drift ∨ missing)` |

## Usage

In-crate `#[test]` vectors:

```rust
use maraca_core::*;

assert_eq!(parse_subcommand(b"shake"), Some(Subcommand::Verify));
assert_eq!(parse_subcommand(b"bogus"), None);
assert!(subcommand_enforces_policy(Subcommand::Add));

// Exact 32-combination build plan
let steps = plan_crate_steps(true, true, true, true, true);
assert_eq!(steps.len(), 10);
assert!(is_monotone_step_plan(&steps));

// Deterministic topological order & parallel waves
let deps = [0, 0, 1, 2]; let dependents = [1, 2, 3, 3];
assert_eq!(topo_order_dag(4, &deps, &dependents).unwrap()[0], 0);
assert_eq!(assign_parallel_waves(4, &deps, &dependents).unwrap(),
             vec![0, 1, 1, 2]);

// Zero-trust policy gate
assert!(!evaluate_dep_trust(TrustLevel::FullSpec, true, 0, 0, 0, 0, 0, 0, 1, 37, 37, 37, 0));

// Lockfile drift verdicts
assert_eq!(evaluate_lock_entry(false, true, true, true, true, 0, 0), LockVerdict::VersionDrift);
assert!(lock_drift_blocks_build(true, false, true, false));
```

## Verify

```sh
maraca audit                    # 18/18 full_spec, PASSED ✓
```