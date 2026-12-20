# snowflake

**100% mathematically spec-verified** 64-bit distributed **Snowflake ID** generator, custom-epoch builder, bitfield decomposer, and clock-regression-safe monotonic sequencer for Rattle.

Layout: `[0 (1 bit)] [timestamp_delta (41 bits)] [datacenter_id (5 bits)] [worker_id (5 bits)] [sequence (12 bits)]`

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact packing/decomposition spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero heap allocations |

## Install

```sh
maraca add snowflake
```

```toml
[dependencies]
snowflake = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Each result is pinned to the matching spec function (`compose_spec`, `timestamp_delta_spec`, …).

| Function | Proven property |
|---|---|
| `compose(timestamp_delta, dc_id, worker_id, sequence) -> Option<u64>` | equals `compose_spec`: exact 41/5/5/12-bit packing; `None` iff any field overflows its width |
| `compose_with_epoch(ts_ms, epoch_ms, dc_id, wk_id, sequence) -> Option<u64>` | same packing with `timestamp_delta = ts_ms - epoch_ms` (checked subtraction) |
| `timestamp_delta(id) -> u64` | exact 41-bit field extraction `(id >> 22)`, inverse of `compose_spec` |
| `timestamp_ms(id, epoch_ms) -> Option<u64>` | `Some(epoch + timestamp_delta(id))`, `None` on overflow |
| `datacenter_id(id) -> u8` | exact 5-bit field extraction `(id >> 17) & 0x1f` |
| `worker_id(id) -> u8` | exact 5-bit field extraction `(id >> 12) & 0x1f` |
| `sequence(id) -> u16` | exact 12-bit field extraction `id & 0xfff` |
| `is_valid_snowflake(id) -> bool` | true iff sign bit is 0 (`id >> 63 == 0`) |
| `next_monotonic(last_id, now_delta, dc_id, wk_id) -> Option<u64>` | equals `next_monotonic_spec`: clock-regression-safe — `None` on regression (`now < last_ts`), sequence+1 within the same ms, sequence reset to 0 when time advances |

Epoch constants: `TWITTER_EPOCH_MS = 1288834974657`, `DISCORD_EPOCH_MS = 1420070400000`.

## Usage

```rust
use snowflake::{
    compose_with_epoch, datacenter_id, is_valid_snowflake, sequence, timestamp_ms,
    worker_id, DISCORD_EPOCH_MS,
};

// Real Discord Snowflake example
let id: u64 = 175928847299117063;
assert!(is_valid_snowflake(id));
assert_eq!(timestamp_ms(id, DISCORD_EPOCH_MS), Some(1462015105796));
assert_eq!(datacenter_id(id), 1);
assert_eq!(worker_id(id), 0);
assert_eq!(sequence(id), 7);

// Rebuild is bit-exact
assert_eq!(
    compose_with_epoch(1462015105796, DISCORD_EPOCH_MS, 1, 0, 7).unwrap(),
    id
);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```