# cron_expr

Formally verified zero-allocation 5-field POSIX/Vixie cron expression parser, 64-bit bitmask matcher, Gregorian calendar helpers, and next-fire scheduler.

| | |
|---|---|
| Verification | **100% `full_spec` (11/11)** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (13/13, `maraca shake --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add cron_expr
```

```toml
[dependencies]
cron_expr = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Grammar pinned exactly: 5 whitespace-separated fields; each field is a comma-list of `*`, `n`, `a-b`, `*/s`, `a-b/s`, `n/s` atoms. DOW `7` normalises to `0`. All masks are `u64` with bits set only within the field's range.

| Function | Proven property |
|---|---|
| `is_leap_year(year) -> bool` | equals `is_leap_year_spec`: exact Gregorian predicate `(y%4==0 && y%100!=0) \|\| y%400==0` |
| `days_in_month(year, month) -> Option<u8>` | equals `days_in_month_spec`: 31/30/29-28 by month; `None` for month outside `1..=12` |
| `parse_field(bs, start, end, min_v, max_v, allow_dow7) -> Option<u64>` | equals `parse_field_spec`: exact bitmask of a single POSIX cron field slice |
| `CronSchedule::parse(expr) -> Option<CronSchedule>` | equals `parse_cron_spec`: `None` iff malformed (empty field, bad atom, over-range value, wrong field count, trailing junk) |
| `CronSchedule::minute_mask(&self) -> u64` | equals the compiled minute bitmask |
| `CronSchedule::hour_mask(&self) -> u64` | equals the compiled hour bitmask |
| `CronSchedule::dom_mask(&self) -> u64` | equals the compiled day-of-month bitmask |
| `CronSchedule::month_mask(&self) -> u64` | equals the compiled month bitmask |
| `CronSchedule::dow_mask(&self) -> u64` | equals the compiled day-of-week bitmask (DOW 7 folded to 0) |
| `CronSchedule::matches(&self, m, h, dom, month, dow) -> bool` | equals spec: exact AND of the five bitmask lookups |
| `CronSchedule::next_same_day(&self, start_hour, start_min, dom, month, dow) -> Option<(u8, u8)>` | equals `next_same_day_spec`: earliest `(h, m)` on or after the start with all five fields matching, or `None` if the day itself does not match |

## Usage

```rust
use cron_expr::{CronSchedule, days_in_month, is_leap_year};

// Every 15 minutes during business hours Mon-Fri
let sched = CronSchedule::parse(b"*/15 9-17 * * 1-5").unwrap();
assert!(sched.matches(0, 9, 20, 12, 1));
assert!(sched.matches(45, 17, 20, 12, 5));
assert!(!sched.matches(10, 9, 20, 12, 1));
assert!(!sched.matches(0, 18, 20, 12, 1));
assert!(!sched.matches(0, 9, 20, 12, 0));  // Sunday excluded

assert_eq!(sched.next_same_day(9, 1, 20, 12, 1), Some((9, 15)));
assert_eq!(sched.next_same_day(17, 46, 20, 12, 1), None);
assert_eq!(sched.next_same_day(9, 0, 20, 12, 0), None);  // Sunday not a match day

// DOW 7 normalises to 0 (Sunday)
let sun = CronSchedule::parse(b"30 6 * * 7").unwrap();
assert!(sun.matches(30, 6, 1, 1, 0));
assert_eq!(sun.dow_mask(), 1);

// Malformed expressions rejected
assert_eq!(CronSchedule::parse(b"*/0 * * * *"), None);
assert_eq!(CronSchedule::parse(b"60 * * * *"), None);
assert_eq!(CronSchedule::parse(b"* * * *"), None);
assert_eq!(CronSchedule::parse(b"* * * * * extra"), None);

// Gregorian calendar
assert!(is_leap_year(2000));
assert!(!is_leap_year(1900));
assert!(is_leap_year(2024));
assert_eq!(days_in_month(2024, 2), Some(29));
assert_eq!(days_in_month(2026, 2), Some(28));
assert_eq!(days_in_month(2026, 13), None);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (13/13)
maraca audit                       # 100% full_spec (11/11), 0 axioms, 0 proof holes
```