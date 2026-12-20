# maraca_planner

**100% mathematically spec-verified** whole-program x86-64 Linux ELF planner binary for [`maraca`](https://github.com/apenugon/maraca), built directly on [`maraca_core`](https://maraca.dev/#/seeds/maraca_core).

## Verification Guarantee

- **Version:** `0.3.0` — depends on `maraca_core = "0.2.0"` (`18/18 full_spec ★`) with `[policy] level = "full_spec"`.
- **Spec compliance:** **`6/6 full_spec ★ — Fully Spec-Verified`** (`maraca_planner` 6/6 + `maraca_core` 18/18 = **24/24 `full_spec ★`** across the entire zero-Bazel build-system & policy engine, `100%` AnTT proof-level mutation kill rate, `0 axioms`, `0 proof holes`, `0 unproved modules`).
- **Verified Together (2):** `maraca audit --level full_spec` passes end-to-end across `maraca_planner` and `maraca_core`.
- Compiled and machine-checked by Rattle 0.1.0 + AnTT against Linux 6.18 syscall semantics (`0 axioms`, `0 proof holes`, `0 unproved modules`).
- Performs only read-only `argv` inspection and buffered `stdout` writes — zero child processes, zero filesystem writes, zero network calls.

## Install

```bash
maraca install maraca_planner
```

## Usage

```bash
maraca_planner route shake
maraca_planner plan-steps 1 1 1 1 0
maraca_planner dag-waves 4 0:1 0:2 1:3 2:3
maraca_planner audit-dep full_spec 1 0 0 0 0 0 0 0 14 14 14 0
maraca_planner diff-verdict 0 0 0 0 0
```
