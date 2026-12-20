# atoi

**100% mathematically spec-verified** (`6/6 full_spec`, `0` axioms, `0` holes, `6/6` proof-level mutants killed = `100.0%`) SWAR 8-digit-at-a-time decimal & hex integer parser for Rattle. 64-bit SWAR folding is **proved bit-for-bit identical** to textbook digit-by-digit decimal arithmetic — 3 multiplications for 8 digits instead of 8 serial `mul 10` iterations.

## Highlights

- **Formally Proved 64-bit SWAR 8-Digit Decimal Parser:** `parse_8_digits_swar` uses 3 SWAR multiplications (`*10`, `*100`, `*10000`) and 3 masks (`0x0F0F...`, `0x00FF...`, `0x0000_FFFF...`) to fold 8 ASCII digits in a single `u64`, machine-checked equal to `dec_val8` in AnTT.
- **Exact Overflow & Sign Semantics:**
  - `parse_u64` proved equal to `parse_u64_spec`: digit-by-digit `acc * 10 + d` with the exact `U64_MAX_SPEC = 18446744073709551615` bound (accepts `u64::MAX`, rejects `18446744073709551616`).
  - `parse_i64` proved equal to `parse_i64_spec` over ℤ with `-`/`+` sign handling and the exact `i64::MIN = -2^63` edge case.
  - `parse_u32`/`parse_i32` proved equal to their specs by exact range-check on the 64-bit result.
  - `parse_hex_u64` proved equal to `parse_hex_u64_spec`: `0..=9`, `a..=f`, `A..=F`, no `0x` prefix, `U64_MAX_SPEC` overflow guard.

## Quick Start

```sh
maraca add atoi
```

```toml
[dependencies]
atoi = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_8_digits_swar(chunk: &[u8]) -> Option<u64>` | equals `parse_8_digits_spec`: SWAR bit-parallel fold ≡ textbook decimal; `None` if `len < 8` or any non-digit; `Some(v)` implies `EightDigitBound v` |
| `parse_u64(src: &[u8]) -> Option<u64>` | equals `parse_u64_spec`: SWAR-accelerated decimal, exact `u64::MAX` overflow check (`18446744073709551616` → `None`) |
| `parse_i64(src: &[u8]) -> Option<i64>` | equals `parse_i64_spec`: `-`/`+` signs over ℤ, exact `i64::MIN = -2^63` edge case |
| `parse_u32(src: &[u8]) -> Option<u32>` | equals `parse_u32_spec`: `parse_u64` then `0..=4294967295` range check |
| `parse_i32(src: &[u8]) -> Option<i32>` | equals `parse_i32_spec`: `parse_i64` then `-2147483648..=2147483647` range check |
| `parse_hex_u64(src: &[u8]) -> Option<u64>` | equals `parse_hex_u64_spec`: 1..=16 hex digits, no `0x` prefix, overflow-checked |

## Usage

```rust
use atoi::{parse_8_digits_swar, parse_hex_u64, parse_i32, parse_i64, parse_u32, parse_u64};

// 64-bit SWAR 8-digit parallel fold, proved ≡ textbook decimal
assert_eq!(parse_8_digits_swar(b"12345678"), Some(12345678));
assert_eq!(parse_8_digits_swar(b"99999999"), Some(99999999));
assert_eq!(parse_8_digits_swar(b"1234a678"), None);

// u64 decimal with exact overflow rejection
assert_eq!(parse_u64(b""), None);
assert_eq!(parse_u64(b"18446744073709551615"), Some(u64::MAX));
assert_eq!(parse_u64(b"18446744073709551616"), None);

// Signed i64 with the i64::MIN edge case
assert_eq!(parse_i64(b"-9223372036854775808"), Some(i64::MIN));
assert_eq!(parse_i64(b"-9223372036854775809"), None);

// Narrower ranges
assert_eq!(parse_u32(b"4294967295"), Some(u32::MAX));
assert_eq!(parse_i32(b"-2147483648"), Some(i32::MIN));

// Hex (no 0x prefix)
assert_eq!(parse_hex_u64(b"DeadBeef01234567"), Some(0xdeadbeef01234567));
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`6/6` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `6/6` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing |

## Verify

```sh
maraca audit                # 100% full_spec (6/6), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 1/1 test passing
maraca audit --mutate       # 100% proof-level mutation kill rate (6/6)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).