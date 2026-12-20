# snowflake

**100% mathematically spec-verified** 64-bit distributed **Snowflake ID** generator, custom-epoch builder, bitfield decomposer, and clock-regression-safe monotonic sequencer for Rattle.

- **9/9 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the mathematical bitfield specification in `specs/Lib.antt`
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`), 0 axioms, 0 proof holes, zero `unsafe`, zero heap allocations
- Verified against real Discord & Twitter Snowflake IDs, clock-regression rejection, and per-ms sequence exhaustion

## Usage

```toml
[dependencies]
snowflake = "0.1.0"
```

```rust
use snowflake::{compose_with_epoch, next_monotonic, timestamp_ms, DISCORD_EPOCH_MS};

let id = compose_with_epoch(1462015105796, DISCORD_EPOCH_MS, 1, 0, 7).unwrap();
assert_eq!(id, 175928847299117063);
let next = next_monotonic(id, 41944705796, 1, 0).unwrap();
assert!(next > id);
```
