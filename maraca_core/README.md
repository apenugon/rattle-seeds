# maraca_core

Formally verified, `#![total]`, 100% functionally proved core of the **maraca** zero-Bazel build system and zero-trust package manager (`0 axioms`, `0 holes`, `0 unsafe`, `0 extern`).

## What Is Formally Proved

Every single `pub fn` carries machine-checked AnTT `requires`/`ensures` contracts verified against `specs/Lib.antt`:

1. **All 25 CLI Subcommands (`parse_subcommand`, `subcommand_needs_toolchain`, `subcommand_enforces_policy`)** — Exact routing & policy-gate classification across every `maraca` subcommand (`new`, `init`, `add`, `remove`, `install`, `bench`, `build`, `test`, `run`, `verify`/`shake`, `audit`, `diff`, `update`, `plan`, `fmt`, `doc`, `search`, `info`, `inspect`, `publish`, `yank`, `toolchain`, `login`, `whoami`, `mcp`).
2. **Package Name & Path Safety (`is_valid_pkg_name`, `is_safe_rel_path`)** — Rules out empty names, shell metacharacters, NUL bytes, backslashes, leading `/`, and `..` traversal segments.
3. **Zero-Bazel Build Planner (`step_rank`, `needs_cache_purge`, `canonical_std_count`, `plan_crate_steps`, `is_monotone_step_plan`)** — Proves stale-cache invalidation (`source_changed || compiler_changed → PurgeStaleCache`), canonical 7-crate stdlib ordering, and strictly monotone compilation/verification pipeline ordering (`PurgeStaleCache < Interface < Contracts < Bodies < Theorem < Object < Link < Verdict < Test < CoreRecheck`).
4. **Topological Workspace DAG & Swarm Waves (`topo_order_dag`, `assign_parallel_waves`)** — Deterministic Kahn's topological sort and parallel execution wave assignment with cycle rejection and exact output-length guarantees.
5. **Zero-Trust `[policy]` Evaluator & Proof-Checked SemVer (`evaluate_dep_trust`, `classify_contract_change`, `is_vacuous_ensures_bytes`)** — Exact formal soundness of `Strict`, `FullFunctional`, `UsedFunctional`, `Proved`, and `Permissive` trust tiers plus contract-weakening detection.
