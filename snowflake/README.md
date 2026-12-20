# snowflake

100% mathematically spec-verified 64-bit distributed Snowflake ID generator: custom-epoch builder, bitfield decomposer, and clock-regression-safe monotonic sequencer.

| | |
|---|---|
| Verification | **100% `full_spec` (9/9)** — every public function proved bit-for-bit equal to the exact bitfield + monotonic-sequencer spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca audit --mutate`) |
| Tests passed | **2** (`maraca verify`) |
| Runtime | zero `unsafe`, zero dependencies, every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add snowflake
```

```toml
[dependencies]
snowflake = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

64-bit ID layout: `1` unused sign bit | `41`-bit timestamp delta (ms since epoch, `MAX_TS_DELTA = 2^41`) | `5`-bit datacenter ID | `5`-bit worker ID | `12`-bit per-ms sequence (`0..4096`). Compose, decompose, and the clock-regression-safe monotonic sequencer are all pinned exactly.

| Function | Proven property |
|---|---|
| `compose(timestamp_delta, datacenter_id, worker_id, sequence) -> Option<u64>` | equals `compose_spec`: exact bitfield pack; `None` iff `timestamp_delta ≥ 2^41` or MSB set |
| `compose_with_epoch(unix_ms, epoch_ms, dc, wk, seq) -> Option<u64>` | equals `compose_with_epoch_spec`: `delta = unix_ms - epoch_ms`, `None` if `unix_ms < epoch_ms` or fields out of range |
| `timestamp_delta(id) -> u64` | equals `timestamp_delta_spec`: exact `41`-bit field extraction |
| `timestamp_ms(id, epoch_ms) -> Option<u64>` | equals `timestamp_ms_spec`: `epoch_ms + delta`, `None` on `u64` overflow |
| `datacenter_id(id) -> u8` | equals `datacenter_id_spec`: exact `5`-bit datacenter extraction (`0..32`) |
| `worker_id(id) -> u8` | equals `worker_id_spec`: exact `5`-bit worker extraction (`0..32`) |
| `sequence(id) -> u16` | equals `sequence_spec`: exact `12`-bit sequence extraction (`0..4096`) |
| `is_valid_snowflake(id) -> bool` | equals `is_valid_snowflake_spec`: `id < 2^63` (MSB sign bit clear) |
| `next_monotonic(last_id, now_delta, dc, wk) -> Option<u64>` | equals `next_monotonic_spec`: strictly monotonic; rejects clock regression, sequence exhaustion, invalid `last_id` |

## Usage

```rust
use snowflake::{compose, compose_with_epoch, datacenter_id, is_valid_snowflake, sequence, timestamp_ms, next_monotonic};

// Real Discord Snowflake example: id = 175928847299117063
const DISCORD_EPOCH_MS: u64 = 1_420_070_400_000;
let discord_id: u64 = 175928847299117063;
assert!(is_valid_snowflake(discord_id));
assert_eq!(timestamp_ms(discord_id, DISCORD_EPOCH_MS), Some(1_462_015_105_796));
assert_eq!(datacenter_id(discord_id), 1);

// Rebuild the exact same ID from epoch + fields
let rebuilt = compose_with_epoch(1_462_015_105_796, DISCORD_EPOCH_MS, 1, 0, 7).unwrap();
assert_eq!(rebuilt, discord_id);

// Monotonic sequencer: advances sequence within the same ms
let id0 = compose(1000, 3, 7, 0).unwrap();
let id1 = next_monotonic(id0, 1000, 3, 7).unwrap();
assert!(id1 > id0);
assert_eq!(sequence(id1), 1);

// Clock regression rejected
assert!(next_monotonic(id1, 999, 3, 7).is_none());
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (10/10)
maraca audit                       # 100% full_spec (9/9), 0 axioms, 0 proof holes
```