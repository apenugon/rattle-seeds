# maraca_planner

Whole-program formally verified x86-64 Linux ELF planner binary for [`maraca`](https://github.com/apenugon/maraca), built directly on [`maraca_core`](https://maraca.dev/#/seeds/maraca_core).

## Verification Guarantee

- **Version:** `0.2.0` — depends on `maraca_core = "0.2.0"` (exact pin).
- **Spec compliance:** `0/7 full_spec` — Partial (Bounds & Shape Contracts); every public decision function is `#[total]` with machine-checked AnTT contracts, but contracts are bounds/shape-level rather than full value-level specs (`0 axioms`, `0 proof holes`, `0 unproved modules`).
- Compiled and machine-checked by Rattle 0.1.0 + AnTT against Linux 6.18 syscall semantics (`0 axioms`, `0 proof holes`, `0 unproved modules`).
- Every pure decision function is `#[total]` with machine-checked AnTT contracts.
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
maraca_planner audit-dep used_functional 1 0 0 0 0 0 0 0 37 13 0
maraca_planner diff-verdict 0 0 0 0 0
```
