# civil_time

**100% mathematically spec-verified** (`10/10 full_spec`, `0` axioms, `0` holes, `10/10` proof-level mutants killed = `100.0%`) branchless `O(1)` proleptic Gregorian calendar & RFC 3339 codec using Howard Hinnant's `days_from_civil` / `civil_from_days` algorithms for Rattle. Zero `unsafe`, zero heap allocation.

## Highlights

- **Branchless `O(1)` calendar math:** Howard Hinnant's era decomposition (`civil_from_days`), forward `days_since_0000_03_01`, and shift-to-ℕ weekday arithmetic are each proved bit-for-bit equal to their AnTT specs.
- **Exact Gregorian leap-year rule:** `is_leap_year_spec` pinned to `(y % 4 == 0) ∧ (y % 100 != 0 ∨ y % 400 == 0)`; `days_in_month_spec` includes leap February, `result ≤ 31`.
- **Strict RFC 3339 codec:** `format_rfc3339` proved equal to `format_rfc3339_spec` — exact 20-byte `YYYY-MM-DDTHH:MM:SSZ` output with zero-padded digit arithmetic. `parse_rfc3339` validated by `parse_rfc3339_ok_spec` — rejects e.g. Feb 30, accepts leap Feb 29, enforces `ValidMonth`/`ValidDay`/`ValidClock`.

## Quick Start

```sh
maraca add civil_time
```

```toml
[dependencies]
civil_time = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Input validity: `ValidMonth m` means `1 ≤ m ≤ 12`; `ValidDay` bounds by month; `ValidClock h mi s` means `h < 24`, `mi, s < 60`.

| Function | Proven property |
|---|---|
| `is_leap_year(year: u32) -> bool` | equals `is_leap_year_spec`: exact Gregorian rule `(y % 4 == 0) ∧ (y % 100 != 0 ∨ y % 400 == 0)` |
| `days_in_month(year: u32, month: u8) -> u8` | equals `days_in_month_spec` including leap February; result `≤ 31` |
| `days_since_0000_03_01(y, m, d) -> u64` | equals `days_since_0000_03_01_spec` (Hinnant); result `≤ 3652425` |
| `days_from_civil(y, m, d) -> i64` | equals `days_from_civil_spec`: exact days since 1970-01-01 in `[-719468, 2932957]` |
| `civil_from_days(unix_days: i64) -> Date` | exact inverse: `year`/`month`/`day` per `civil_year_spec` / `civil_month_spec` / `civil_day_spec` on the Hinnant era decomposition |
| `weekday_from_days(unix_days: i64) -> u8` | equals `weekday_from_days_spec`: `(unix_days + 719471) mod 7` in `0..7` (0 = Sunday; 1970-01-01 = Thursday = `4`) |
| `to_unix_timestamp(dt: DateTime) -> i64` | equals `to_unix_timestamp_spec`: `days_from_civil·86400 + hour·3600 + minute·60 + second` |
| `from_unix_timestamp(ts: i64) -> DateTime` | exact inverse round-trip of `to_unix_timestamp_spec` over `[-62135596800, 253402300799]` (year 0001–9999) |
| `format_rfc3339(dt: DateTime) -> [u8; 20]` | equals `format_rfc3339_spec`: exact 20-byte `YYYY-MM-DDTHH:MM:SSZ` encoding with zero-padded digit arithmetic |
| `parse_rfc3339(s: &[u8]) -> Option<DateTime>` | strict RFC 3339 validation & parsing: exact separators/layout, `ValidMonth`/`ValidDay` (rejects e.g. Feb 30, accepts leap Feb 29), `ValidClock`; round-trips with `format_rfc3339`/`to_unix_timestamp` |

## Usage

```rust
use civil_time::{from_unix_timestamp, is_leap_year, parse_rfc3339, to_unix_timestamp, DateTime};

assert!(is_leap_year(2000));
assert!(!is_leap_year(1900));

// Unix epoch (1970-01-01 = Thursday = weekday 4)
let epoch = from_unix_timestamp(0);
assert_eq!((epoch.year, epoch.month, epoch.day), (1970, 1, 1));

// Exact round-trip
let dt = DateTime { year: 2026, month: 12, day: 19, hour: 10, minute: 0, second: 0 };
let ts = to_unix_timestamp(dt);
assert_eq!(ts, 1797674400);
assert_eq!(to_unix_timestamp(from_unix_timestamp(ts)), ts);

// Strict RFC 3339 codec (rejects Feb 29 in non-leap years)
let parsed = parse_rfc3339(b"2026-12-19T10:00:00Z").unwrap();
assert_eq!(parsed.year, 2026);
assert!(parse_rfc3339(b"2024-02-29T23:59:59Z").is_some());
assert!(parse_rfc3339(b"2026-02-29T00:00:00Z").is_none());
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`10/10` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `10/10` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing |

## Verify

```sh
maraca audit                # 100% full_spec (10/10), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 1/1 test passing
maraca audit --mutate       # 100% proof-level mutation kill rate (10/10)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).