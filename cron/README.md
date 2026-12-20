# cron

Fast, zero-allocation, formally verified 5-field POSIX/Vixie cron expression parser, validator, and fixed-bitmask schedule matcher (`minute hour dom month dow`) with `@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly` shortcuts. Zero `unsafe`, zero heap allocation, zero axioms, zero proof holes.

| | |
|---|---|
| Version | `0.1.0` |
| Verification | **8/8 `full_spec`** — every public function proved exact against `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]`; matching is pure bitmask arithmetic |

## Install

```sh
maraca add cron
```

```toml
[dependencies]
cron = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `is_valid_time(t) -> bool` | exact biconditional `is_valid_time_spec`: `0..=59`, `0..=23`, `1..=31`, `1..=12`, `0..=6` |
| `bit_is_set_u64(mask, bit) -> bool` | exact biconditional `((mask / 2^bit) % 2) = 1` (`bit < 64`) |
| `CronSchedule::matches(t) -> bool` | equals `cron_matches_spec`: calendar validity + all 5 bitmasks set |
| `CronSchedule::every_minute()` | exact `ALL_MINUTES`/`ALL_HOURS`/`ALL_DOMS`/`ALL_MONTHS`/`ALL_DOWS` masks (`* * * * *`) |
| `CronSchedule::hourly(minute)` | two-sided `elim`: `Ok` iff `minute ≤ 59` with exact `2^minute` mask; else `Err(OutOfRange)` |
| `CronSchedule::daily(hour, minute)` | two-sided `elim`: `Ok` iff `hour ≤ 23 ∧ minute ≤ 59` with exact `2^hour`, `2^minute` masks |
| `parse_field_mask(field, min, max) -> Result<u64, CronError>` | exact two-sided equivalence to `parse_field_mask_spec`: `*`, `*/step`, `N`, `A-B`, `A-B/step`, comma lists |
| `parse_cron(expr) -> Result<CronSchedule, CronError>` | exact two-sided equivalence to `parse_cron_spec`: 5 whitespace-separated fields + all 5 `@` shortcuts |

## Usage

In-crate `#[test]` vectors:

```rust
use cron::{parse_cron, CronTime};

let s = parse_cron(b"*/5 * * * *").unwrap();
assert!(s.matches(CronTime { minute: 0, hour: 12, dom: 15, month: 6, dow: 3 }));
assert!(!s.matches(CronTime { minute: 14, hour: 0, dom: 1, month: 1, dow: 0 }));

// Lists + ranges
let w = parse_cron(b"0,30 9-17 * * 1-5").unwrap();
assert!(w.matches(CronTime { minute: 30, hour: 17, dom: 10, month: 4, dow: 5 }));
assert!(!w.matches(CronTime { minute: 0, hour: 10, dom: 10, month: 4, dow: 0 }));

// Shortcuts equal constructors
assert_eq!(parse_cron(b"@daily").unwrap(), cron::CronSchedule::daily(0, 0).unwrap());

// Exact error classification
assert_eq!(parse_cron(b"60 * * * *"), Err(cron::CronError::OutOfRange));
assert_eq!(parse_cron(b"*/0 * * * *"), Err(cron::CronError::InvalidStep));
assert_eq!(parse_cron(b"* * * *"), Err(cron::CronError::WrongFieldCount));
```

## Verify

```sh
maraca audit                    # 8/8 full_spec, PASSED ✓
```