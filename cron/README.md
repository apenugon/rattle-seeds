# cron

**100% mathematically spec-verified** (`8/8 full_spec`, `0` axioms, `0` holes, `7/7` proof-level mutants killed = `100.0%`) fast, zero-allocation 5-field POSIX/Vixie cron expression parser, validator, and fixed-bitmask schedule matcher (`minute hour dom month dow`) with `@hourly` / `@daily` / `@weekly` / `@monthly` / `@yearly` shortcuts for Rattle.

## Highlights

- **Pure bitmask arithmetic:** `CronSchedule` stores five fixed-width masks (`u64`/`u32`/`u32`/`u16`/`u8`) — matching is branchless bit-test, no heap allocation during the hot path.
- **Two-sided error proofs:** `parse_field_mask` and `parse_cron` are proved with `elim` — every `Ok` result carries an exact mask spec, every `Err` variant pins the exact `CronError` (`Empty`, `WrongFieldCount`, `InvalidNumber`, `OutOfRange`, `InvalidStep`, `InvalidRange`).
- **Exact shortcut semantics:** `@daily` proved equal to `CronSchedule::daily(0, 0)`, `@hourly` equal to `CronSchedule::hourly(0)`, etc.

## Quick Start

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
| `is_valid_time(t: CronTime) -> bool` | exact biconditional `is_valid_time_spec`: `0..=59`, `0..=23`, `1..=31`, `1..=12`, `0..=6` |
| `bit_is_set_u64(mask: u64, bit: u8) -> bool` | exact biconditional `((mask / 2^bit) % 2) = 1` (`bit < 64`) |
| `CronSchedule::matches(&self, t: CronTime) -> bool` | equals `cron_matches_spec`: calendar validity + all 5 bitmasks set |
| `CronSchedule::every_minute() -> CronSchedule` | exact `ALL_MINUTES`/`ALL_HOURS`/`ALL_DOMS`/`ALL_MONTHS`/`ALL_DOWS` masks (`* * * * *`) |
| `CronSchedule::hourly(minute: u8) -> Result<CronSchedule, CronError>` | two-sided `elim`: `Ok` iff `minute ≤ 59` with exact `2^minute` mask; else `Err(OutOfRange)` |
| `CronSchedule::daily(hour: u8, minute: u8) -> Result<CronSchedule, CronError>` | two-sided `elim`: `Ok` iff `hour ≤ 23 ∧ minute ≤ 59` with exact `2^hour`, `2^minute` masks |
| `parse_field_mask(field: &[u8], min: u8, max: u8) -> Result<u64, CronError>` | exact two-sided equivalence to `parse_field_mask_spec`: `*`, `*/step`, `N`, `A-B`, `A-B/step`, comma lists |
| `parse_cron(expr: &[u8]) -> Result<CronSchedule, CronError>` | exact two-sided equivalence to `parse_cron_spec`: 5 whitespace-separated fields + all 5 `@` shortcuts |

## Usage

```rust
use cron::{parse_cron, CronSchedule, CronTime, CronError};

let s = parse_cron(b"*/5 * * * *").unwrap();
assert!(s.matches(CronTime { minute: 0, hour: 12, dom: 15, month: 6, dow: 3 }));
assert!(!s.matches(CronTime { minute: 14, hour: 0, dom: 1, month: 1, dow: 0 }));

// Lists + ranges
let w = parse_cron(b"0,30 9-17 * * 1-5").unwrap();
assert!(w.matches(CronTime { minute: 30, hour: 17, dom: 10, month: 4, dow: 5 }));
assert!(!w.matches(CronTime { minute: 0, hour: 10, dom: 10, month: 4, dow: 0 }));

// Shortcuts equal constructors
assert_eq!(parse_cron(b"@daily").unwrap(), CronSchedule::daily(0, 0).unwrap());

// Exact error classification
assert_eq!(parse_cron(b"60 * * * *"), Err(CronError::OutOfRange));
assert_eq!(parse_cron(b"*/0 * * * *"), Err(CronError::InvalidStep));
assert_eq!(parse_cron(b"* * * *"), Err(CronError::WrongFieldCount));
assert_eq!(parse_cron(b"10-5 * * * *"), Err(CronError::InvalidRange));
assert_eq!(parse_cron(b"abc * * * *"), Err(CronError::InvalidNumber));
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`8/8` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `7/7` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `4/4` passing |

## Verify

```sh
maraca audit                # 100% full_spec (8/8), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 4/4 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (7/7)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).