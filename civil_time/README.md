# civil_time

Formally verified branchless `O(1)` proleptic Gregorian calendar & RFC 3339 codec using Howard Hinnant's `days_from_civil` / `civil_from_days` algorithms.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact calendar/timestamp/format spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, branchless O(1) date math, no heap allocation |

## Install

```sh
maraca add civil_time
```

```toml
[dependencies]
civil_time = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Input validity: `ValidMonth m` means `1 ≤ m ≤ 12`; `ValidDay` bounds by month; `ValidClock h mi s` means `h ≤ 24`, `mi, s ≤ 60` (leap second allowed).

| Function | Proven property |
|---|---|
| `is_leap_year(year) -> bool` | equals `is_leap_year_spec`: exact Gregorian rule `(y % 4 == 0) ∧ (y % 100 != 0 ∨ y % 400 == 0)` |
| `days_in_month(year, month) -> u8` | equals `days_in_month_spec` including leap February; result `≤ 31` |
| `days_since_0000_03_01(year, month, day) -> u64` | equals `days_since_0000_03_01_spec` (Hinnant); result `≤ 3652425` |
| `days_from_civil(year, month, day) -> i64` | equals `days_from_civil_spec`: exact days since 1970-01-01 in `[-719468, 2932957]` |
| `civil_from_days(unix_days) -> Date` | exact inverse: year/month/day per `civil_year_spec` / `civil_month_spec` / `civil_day_spec` on the Hinnant era decomposition |
| `weekday_from_days(unix_days) -> u8` | equals `weekday_from_days_spec`: `(unix_days + 4) mod 7` in `0..7` (0 = Thursday, epoch day) |
| `to_unix_timestamp(dt) -> i64` | equals `to_unix_timestamp_spec`: `days_from_civil·86400 + hour·3600 + minute·60 + second` |
| `from_unix_timestamp(ts) -> DateTime` | exact inverse round-trip of `to_unix_timestamp_spec` over `[-62135596800, 253402300799]` (year 0001–9999) |
| `format_rfc3339(dt) -> [u8; 20]` | equals `format_rfc3339_spec`: exact 20-byte `YYYY-MM-DDTHH:MM:SSZ` encoding with zero-padded digit arithmetic |
| `parse_rfc3339(s) -> Option<DateTime>` | strict RFC 3339 validation & parsing: exact separators/layout, `ValidMonth`/`ValidDay` (rejects e.g. Feb 30, accepts leap Feb 29), `ValidClock`; round-trips with `format_rfc3339`/`to_unix_timestamp` |

## Usage

```rust
use civil_time::{
    from_unix_timestamp, is_leap_year, parse_rfc3339, to_unix_timestamp, DateTime,
};

assert!(is_leap_year(2000));
assert!(!is_leap_year(1900));

// Unix epoch
let epoch = from_unix_timestamp(0);
assert_eq!((epoch.year, epoch.month, epoch.day), (1970, 1, 1));

// Exact round-trip
let dt = DateTime { year: 2026, month: 12, day: 19, hour: 10, minute: 0, second: 0 };
let ts = to_unix_timestamp(dt);
assert_eq!(ts, 1797674400);
assert_eq!(to_unix_timestamp(from_unix_timestamp(ts)), ts);

// Strict RFC 3339 codec
let parsed = parse_rfc3339(b"2026-12-19T10:00:00Z").unwrap();
assert_eq!(parsed.year, 2026);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```