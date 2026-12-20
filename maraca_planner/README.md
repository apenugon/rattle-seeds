# maraca_planner

Whole-program x86-64 Linux planner binary for maraca: verified CLI parsing, subcommand/step labels, JSON-emitting dispatch for build plans, DAG waves, policy audit verdicts, and lockfile drift gates.

| | |
|---|---|
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **6/6 `full_spec`** planner-local functions; built on `maraca_core` audited **18/18 `full_spec`** |
| Axioms / holes | **0 / 0** |
| Runtime | binary crate, zero `unsafe`, planner-local functions `#[total]` |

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
| `parse_bool_flag(b) -> Option<bool>` | exactly accepts `1`, `true`, `0`, and `false` |
| `parse_usize_bounded(b, max) -> Option<usize>` | decimal-only, bounded parser; `Some v => v <= max` |
| `parse_trust_level(b) -> Option<TrustLevel>` | exact mapping for all six policy trust tiers |
| `parse_edge_pair(b, limit) -> Option<(usize, usize)>` | exact bounded `u:v` DAG edge parser |
| `subcommand_label(cmd) -> &[u8]` | exact label for all 27 `Subcommand` variants |
| `build_step_label(step) -> &[u8]` | exact label for all 10 `BuildStep` variants |

Dispatch itself (`dispatch_command`, `main`) is internal; the two in-crate `#[test]`s cover route/step emission and the DAG + audit JSON paths.

## Usage

```rust
use maraca_planner::{parse_bool_flag, parse_edge_pair, parse_trust_level, parse_usize_bounded, TrustLevel};

assert_eq!(parse_bool_flag(b"true"), Some(true));
assert_eq!(parse_usize_bounded(b"4096", 1_000_000), Some(4096));
assert_eq!(parse_trust_level(b"full_spec"), Some(TrustLevel::FullSpec));
assert_eq!(parse_edge_pair(b"0:3", 4096), Some((0, 3)));
```

## Verify

```sh
maraca audit                    # 6/6 full_spec local, maraca_core dep 18/18, PASSED ✓
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
