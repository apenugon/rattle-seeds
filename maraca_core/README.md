# maraca_core

**100% mathematically spec-verified**, `#![total]`, zero-unsafe core of the **maraca** zero-Bazel build system and zero-trust package manager (`18/18 full_spec ★`, `0 axioms`, `0 proof holes`, `0 unsafe`, `100.0%` AnTT proof-level mutants killed).

## Verification Certificate

- **Version:** `0.2.0` (zero dependencies)
- **Spec compliance:** `18/18 full_spec ★` — every single public function carries a complete value-level mathematical specification in `specs/Lib.antt` (zero bounds-only contracts, zero vacuous clauses)
- **Proof-level mutation testing:** `100.0%` mutants killed via `maraca shake --mutate`
- **Trusted computing base:** `0 axioms`, `0 proof holes`, `0 unproved modules`, `0 unsafe`, `0 extern`

## What Is Mathematically Proved

1. **All 27 CLI Subcommands (`parse_subcommand`, `subcommand_needs_toolchain`, `subcommand_enforces_policy`)** — Exact routing across all 27 `maraca` subcommands (the `Subcommand` enum; `help` is not routed and `shake` is an alias for `verify`/`Verify`; also covers `lock`, `doctor`, `mcp`, `plan`, `audit`, `diff`) plus exact toolchain and policy-gate classification.
2. **Package Name, Path & Digest Safety (`is_valid_pkg_name`, `is_safe_rel_path`, `is_valid_sha256_hex`)** — Exact byte-level validators ruling out empty names, shell metacharacters, NUL bytes, backslashes, leading `/`, `..` traversal segments, and non-64-hex SHA-256 digests.
3. **Zero-Bazel Build Planner (`step_rank`, `needs_cache_purge`, `canonical_std_count`, `plan_crate_steps`, `is_monotone_step_plan`)** — Exact step-for-step pipeline emission for all 32 build flag combinations, stale-cache purge soundness (`source_changed || compiler_changed → PurgeStaleCache`), canonical 7-crate stdlib ordering, and exact polymorphic strict monotonicity (`is_monotone_by`).
4. **Topological Workspace DAG & Swarm Waves (`topo_order_dag`, `assign_parallel_waves`)** — Exact functional equivalence to deterministic smallest-index Kahn's topological sort (`kahn_topo_spec`) and Bellman-Ford parallel swarm wave assignment (`assign_waves_spec`) with cycle & out-of-bounds edge rejection.
5. **Zero-Trust `[policy]` Evaluator & Proof-Checked SemVer (`evaluate_dep_trust`, `classify_contract_change`, `is_vacuous_ensures_bytes`)** — Exact biconditional soundness across all 6 trust tiers (`Strict`, `FullSpec`, `FullFunctional`, `UsedFunctional`, `Proved`, `Permissive`), vacuous-clause detection, and contract-weakening classification.
6. **Proof-Pinned `maraca.lock` Verification (`evaluate_lock_entry`, `lock_drift_blocks_build`)** — Exact 6-variant drift & proof-regression priority (`VersionDrift`, `SourceDrift`, `ChecksumDrift`, `CompilerDrift`, `ProofRegression`, `Match`) and `--locked`/`--frozen` enforcement gate.

## Usage

Current version `0.2.0`. Exact `maraca.toml` dependency snippet (`[dependencies]` is empty — zero deps):

```toml
[dependencies]
maraca_core = "0.2.0"
```

`maraca_planner` depends on this crate with an exact pin (`maraca_core = "0.2.0"`).
