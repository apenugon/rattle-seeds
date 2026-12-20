# maraca_planner

Formally verified whole-program x86-64 Linux ELF planner binary for the maraca zero-Bazel build system and zero-trust package manager: machine-verified CLI argument parsers, subcommand/step labels, and JSON-emitting subcommand dispatch for build plans, DAG waves, policy audit verdicts, and lockfile drift gates. Built on 18/18 `full_spec` `maraca_core`. Zero axioms, zero proof holes.

| | |
|---|---|
| Version | `0.3.0` (binary crate, depends on `maraca_core 0.2.0`) |
| Verification | **6/6 `full_spec`** for planner-local functions against `specs/Lib.antt`; build/policy logic delegated to `maraca_core` (18/18 `full_spec`) — `maraca audit`, PASSED ✓ |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every planner function `#[total]` |

## Install

```sh
maraca add maraca_planner
```

```toml
[dependencies]
maraca_planner = "0.3.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_bool_flag(b) -> Option<bool>` | equals `parse_bool_flag_spec`: exactly `1`/`true`/`0`/`false` |
| `parse_usize_bounded(b, max) -> Option<usize>` | equals `parse_usize_bounded_spec`: decimal-only, overflow- and bound-checked; proved `Some v → v ≤ max` |
| `parse_trust_level(b) -> Option<TrustLevel>` | exact mapping of all 6 trust tiers (`strict`, `full_spec`/`full-spec`, …, `permissive`) |
| `parse_edge_pair(b, limit) -> Option<(usize, usize)>` | equals `parse_edge_pair_spec`: exact `u:v` DAG-edge parsing with bounded components |
| `subcommand_label(cmd) -> &[u8]` | exhaustive per-variant `elim`: exact CLI label for all 27 `Subcommand` variants |
| `build_step_label(step) -> &[u8]` | exhaustive per-variant `elim`: exact label for all 10 `BuildStep` variants |

## Usage

In-crate `#[test]` vectors exercise the JSON dispatch end-to-end:

```rust
use maraca_planner::*;
use maraca_core::{Subcommand, BuildStep};

assert_eq!(parse_bool_flag(b"true"), Some(true));
assert_eq!(parse_bool_flag(b"yes"), None);

assert_eq!(parse_usize_bounded(b"4096", 1000000).unwrap(), 4096);
assert_eq!(parse_usize_bounded(b"18446744073709551616", 1000), None); // overflow

assert_eq!(parse_trust_level(b"full_spec"), Some(TrustLevel::FullSpec));
assert_eq!(parse_edge_pair(b"0:3", 4096), Some((0, 3)));

assert_eq!(subcommand_label(Subcommand::Verify), b"verify".as_slice());
assert_eq!(build_step_label(BuildStep::PurgeStaleCache), b"purge_stale_cache".as_slice());

// Binary dispatch emits exact JSON, e.g.:
//   maraca_planner dag-waves 4 0:1 0:2 1:3 2:3
//   -> {"ok":true,"order":[0,1,2,3],"waves":[0,1,1,2]}
```

## Verify

```sh
maraca audit                    # 6/6 full_spec local, maraca_core dep 18/18, PASSED ✓
```