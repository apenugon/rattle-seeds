# snowflake

Formally verified 64-bit distributed Snowflake ID generator, custom-epoch builder, bitfield decomposer, and clock-regression-safe monotonic sequencer. Layout: `[0 (1b)] [timestamp_delta (41b)] [datacenter (5b)] [worker (5b)] [sequence (12b)]`. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (9/9)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add snowflake
```

```toml
[dependencies]
snowflake = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Bit widths are exact (`ts < 2^41`, `dc < 32`, `wk < 32`, `seq < 4096`); composition is `ts·2^22 + dc·2^17 + wk·2^12 + seq`. The monotonic sequencer rejects clock regression, increments the sequence within a timestamp, and resets it across boundaries — all pinned to `next_monotonic_spec`.

| Function | Proven property |
|---|---|
| `compose(ts, dc, wk, seq) -> Option<u64>` | equals `compose_spec`: `None` if any field exceeds its bit width |
| `compose_with_epoch(unix_ms, epoch_ms, dc, wk, seq) -> Option<u64>` | equals `compose_with_epoch_spec`: `None` if `unix_ms < epoch_ms` |
| `timestamp_delta(id) -> u64` | equals `timestamp_delta_spec`: 41-bit ms-delta field |
| `timestamp_ms(id, epoch_ms) -> Option<u64>` | equals `timestamp_ms_spec`: absolute ms, `None` on `u64` overflow |
| `datacenter_id(id) -> u8` | equals `datacenter_id_spec`: 5-bit field |
| `worker_id(id) -> u8` | equals `worker_id_spec`: 5-bit field |
| `sequence(id) -> u16` | equals `sequence_spec`: 12-bit field |
| `is_valid_snowflake(id) -> bool` | equals `is_valid_snowflake_spec`: `id < 2^63` (sign bit clear) |
| `next_monotonic(last_id, now_delta, dc, wk) -> Option<u64>` | equals `next_monotonic_spec`: clock-regression-safe; `None` on rewind or 4095 exhaustion |

## Usage

```rust
use snowflake::{compose_with_epoch, datacenter_id, next_monotonic, sequence, timestamp_ms, DISCORD_EPOCH_MS};

// Discord's real snowflake (epoch 2015-01-01)
let id = 175_928_847_299_117_063;
assert_eq!(timestamp_ms(id, DISCORD_EPOCH_MS), Some(1_462_015_105_796));
assert_eq!(datacenter_id(id), 1);

// Clock-regression-safe sequencing: rewind yields None
let now = compose_with_epoch(1_462_015_105_796, DISCORD_EPOCH_MS, 1, 0, 7).unwrap();
let next = next_monotonic(now, 1_462_015_105_796, 1, 0).unwrap();
assert_eq!(sequence(next), 8); // sequence incremented within the same ms
```

## Verify

```sh
maraca audit --level full_spec     # 100% full_spec (9/9), 0 axioms, 0 proof holes
```