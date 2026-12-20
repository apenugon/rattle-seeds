# atoi

Formally verified SWAR 8-digit-at-a-time decimal and hexadecimal integer parser with parallel validation and folding using 64-bit bit-parallel arithmetic. Zero axioms, zero proof holes, all public functions carry machine-checked AnTT contracts.

| | |
|---|---|
| Verification | **100% contract-verified** — every public function carries AnTT `requires`/`ensures` contracts; no `full_spec` level declared |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add atoi
```

```toml
[dependencies]
atoi = "0.1.1"
```

## Proven API (`specs/Lib.antt`)

SWAR 8-digit parallel validation: 3 multiplications instead of 8 serial iterations; early overflow detection via `checked_mul`/`checked_add`; all indexing proven via AnTT.

| Function | Proven property |
|---|---|
| `parse_8_digits_swar(chunk) -> Option<u64>` | `None` if `len < 8`; else `Some(v)` iff all 8 bytes are ASCII digits, `v < 100_000_000` (`EightDigitBound`) |
| `parse_u64(src) -> Option<u64>` | `None` if empty; `Some` if valid decimal, no overflow; SWAR fast-path for first 8/16 digits |
| `parse_i64(src) -> Option<i64>` | `None` if empty; handles `-`/`+` signs; `i64::MIN` edge case exact |
| `parse_u32(src) -> Option<u32>` | `None` if empty or `> u32::MAX`; else valid decimal in `0..=4294967295` |
| `parse_i32(src) -> Option<i32>` | `None` if empty or out of range; else valid decimal in `-2147483648..=2147483647` |
| `parse_hex_u64(src) -> Option<u64>` | `None` if empty or invalid hex; else `Some` with no overflow (1..=16 hex digits) |

## Usage

```rust
use atoi::{parse_8_digits_swar, parse_u64, parse_i64, parse_u32, parse_i32, parse_hex_u64};

// SWAR 8-digit parallel validation
assert_eq!(parse_8_digits_swar(b"12345678"), Some(12345678));
assert_eq!(parse_8_digits_swar(b"00000000"), Some(0));
assert_eq!(parse_8_digits_swar(b"99999999"), Some(99999999));
assert_eq!(parse_8_digits_swar(b"1234a678"), None);

// u64 decimal with overflow detection
assert_eq!(parse_u64(b""), None);
assert_eq!(parse_u64(b"0"), Some(0));
assert_eq!(parse_u64(b"18446744073709551615"), Some(u64::MAX));
assert_eq!(parse_u64(b"18446744073709551616"), None);

// Signed i64 with MIN edge case
assert_eq!(parse_i64(b"-9223372036854775808"), Some(i64::MIN));
assert_eq!(parse_i64(b"-9223372036854775809"), None);
assert_eq!(parse_i64(b"9223372036854775807"), Some(i64::MAX));

// u32/i32 range checks
assert_eq!(parse_u32(b"4294967295"), Some(u32::MAX));
assert_eq!(parse_i32(b"-2147483648"), Some(i32::MIN));

// Hex parsing (no 0x prefix)
assert_eq!(parse_hex_u64(b"DeadBeef01234567"), Some(0xdeadbeef01234567));
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # contract-verified, 0 axioms, 0 proof holes
```