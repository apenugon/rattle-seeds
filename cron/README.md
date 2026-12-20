# `cron`

Fast, zero-allocation, **100% mathematically spec-verified (`8/8 full_spec`)** 5-field POSIX/Vixie cron expression parser, validator, and fixed-bitmask schedule matcher (`minute hour dom month dow`) with `@hourly`, `@daily`, `@weekly`, `@monthly`, and `@yearly` shortcuts for Rattle.

## What Is Formally Proved (`0` axioms, `0` proof holes)

Every public function and method is `#[total]` and proved **exact** against the mathematical specification in `specs/Lib.antt`:

| Function / Method | Machine-Checked Theorem |
|---|---|
| `is_valid_time` | Exact biconditional `result ≡ is_valid_time_spec` (`0..=59`, `0..=23`, `1..=31`, `1..=12`, `0..=6`) |
| `bit_is_set_u64` | Exact biconditional `result ≡ eqb ((mask / 2^bit) % 2) 1` |
| `CronSchedule::matches` | Exact biconditional `result ≡ cron_matches_spec` (checks calendar validity + all 5 bitmasks) |
| `CronSchedule::every_minute` | Exact all-valid-bits constants (`ALL_MINUTES`, `ALL_HOURS`, `ALL_DOMS`, `ALL_MONTHS`, `ALL_DOWS`) |
| `CronSchedule::hourly` | Exact two-sided `elim`: `Ok` iff `minute ≤ 59` with exact `2^minute` mask |
| `CronSchedule::daily` | Exact two-sided `elim`: `Ok` iff `hour ≤ 23 × minute ≤ 59` with exact `2^hour` & `2^minute` masks |
| `parse_field_mask` | Exact two-sided `elim` against `parse_field_mask_spec` (`*`, `*/step`, `N`, `A-B`, `A-B/step`, comma lists) |
| `parse_cron` | Exact two-sided `elim` against `parse_cron_spec` (5 whitespace-separated fields + all 5 `@` shortcuts) |

## Usage

```toml
[dependencies]
cron = "0.1.0"
```

```rust
use cron::{parse_cron, CronTime};

let sched = parse_cron(b"*/5 9-17 * * 1-5").unwrap();
assert!(sched.matches(CronTime { minute: 15, hour: 10, dom: 20, month: 12, dow: 1 }));
```

## License

Apache-2.0
