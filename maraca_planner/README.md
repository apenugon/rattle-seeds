# maraca_planner

Whole-program verified x86-64 Linux planner binary for `maraca`: verified CLI parsing, subcommand/step labels, and JSON-emitting dispatch for build plans, DAG waves, policy audit verdicts, and lockfile drift gates.

| | |
|---|---|
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**; dep `maraca_core v0.2.0` audited `full_functional`, 18/18 pub fns proved) |
| Verification | **100% `full_spec` (6/6)** planner-local public functions, powered by `maraca_core` 18/18 |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Proof-level mutation kill rate | **100%** (4/4 mutants killed, `maraca audit --mutate`) |
| Tests | **2/2 passing** (`maraca verify`, dispatch route/step + DAG/audit JSON paths) |
| Runtime | binary crate (`src/main.rt`), zero `unsafe`, planner-local functions `#[total]` |

## Install

```sh
maraca add maraca_planner
```

```toml
[dependencies]
maraca_planner = "0.3.0"
maraca_core = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_bool_flag(b) -> Option<bool>` | exactly accepts `1` / `true` / `0` / `false`, nothing else |
| `parse_usize_bounded(b, max) -> Option<usize>` | decimal-only, `≤ 18` digits; `Some v ⇒ v ≤ max` (overflow-free) |
| `parse_trust_level(b) -> Option<TrustLevel>` | exact mapping for all six policy trust tiers (`_` and `-` spellings) |
| `parse_edge_pair(b, limit) -> Option<(usize, usize)>` | exact bounded `u:v` DAG edge parser |
| `subcommand_label(cmd) -> &'static [u8]` | exact label for all 27 `Subcommand` variants |
| `build_step_label(step) -> &'static [u8]` | exact label for all 10 `BuildStep` variants |

Dispatch (`dispatch_command`, `main`) emits deterministic JSON for `route`, `validate-pkg`, `validate-path`, `validate-sha256`, `plan-steps`, `cache-purge`, `dag-waves`, `audit-dep`, `diff-verdict`, `vacuous`, `lock-entry`, `lock-gate`, and `--version`; the two in-crate tests pin the exact byte output.

## Usage

```rust
use maraca_planner::{parse_bool_flag, parse_edge_pair, parse_trust_level, parse_usize_bounded, TrustLevel};

assert_eq!(parse_bool_flag(b"true"), Some(true));
assert_eq!(parse_usize_bounded(b"4096", 1_000_000), Some(4096));
assert_eq!(parse_trust_level(b"full_spec"), Some(TrustLevel::FullSpec));
assert_eq!(parse_edge_pair(b"0:3", 4096), Some((0, 3)));
```

```sh
maraca_planner route shake        # {"ok":true,"subcommand":"verify","needs_toolchain":true,"enforces_policy":true}
```

## Verify

```sh
maraca audit --mutate   # 4/4 mutants killed (100%), 6/6 full_spec, PASSED ✓
maraca verify           # 2/2 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).