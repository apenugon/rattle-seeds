# civil_time ★ Fully Functionally Verified

Formally verified calendar and civil time arithmetic with Howard Hinnant's `days_from_civil` / `civil_from_days` algorithm (branchless leap year handling), plus RFC 3339 parsing and formatting.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add civil_time
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `is_leap_year(year: u32) -> bool` | Gregorian leap year check. Proof: year divisible by 4 and (not by 100 or by 400). |
| `days_in_month(year: u32, month: u8) -> u8` | Days in month (28-31). Proof: result in range `1..=31`, month 1..=12, leap year handled. |
| `days_since_0000_03_01(year: u32, month: u8, day: u8) -> u64` | Days from fixed epoch. Proof: valid month/day, deterministic day count. |
| `days_from_civil(year: u32, month: u8, day: u8) -> i64` | Hinnant's days-from-civil algorithm. Proof: deterministic, handles all leap years correctly. |
| `civil_from_days(unix_days: i64) -> Date` | Inverse of `days_from_civil`. Proof: roundtrip `days_from_civil(civil_from_days(d)) == d`. |
| `weekday_from_days(unix_days: i64) -> u8` | Day of week (0=Sunday). Proof: result in range `0..=7`. |
| `to_unix_timestamp(dt: DateTime) -> i64` | Convert to Unix epoch seconds. Proof: deterministic timestamp. |
| `from_unix_timestamp(ts: i64) -> DateTime` | Convert from Unix epoch. Proof: roundtrip with `to_unix_timestamp`. |
| `format_rfc3339(dt: DateTime) -> [u8; 20]` | Format as RFC 3339 (`2026-12-19T10:24:28Z`). Proof: 20 bytes, valid ASCII, correct calendar fields. |
| `parse_rfc3339(s: &[u8]) -> Option<DateTime>` | Parse RFC 3339. Proof: `Some(dt)` only if input is valid RFC 3339 format. |

## Performance Design

- **Branchless Hinnant algorithm**: `days_from_civil` and `civil_from_days` use arithmetic-only leap year handling (no conditional branches).
- **400-year cycle optimization**: Gregorian leap year logic compressed into O(1) arithmetic.
- **Fixed-size RFC 3339 buffer**: 20-byte output, zero allocation.
- **Zero bounds checks**: all calendar field validation (month 1..=12, day 1..=31, clock 0..=23/59/59) proven via AnTT.

📖 [Full API reference](https://maraca.dev/seeds/civil_time)

## License

Apache-2.0