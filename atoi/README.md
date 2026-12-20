# atoi

Formally verified SWAR 8-digit-at-a-time decimal and hexadecimal integer parser. 64-bit bit-parallel folding is **proved bit-for-bit identical** to textbook digit-by-digit decimal arithmetic — 3 multiplications for 8 digits instead of 8 serial `mul 10` iterations. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (6/6)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add atoi
```

```toml
[dependencies]
atoi = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

The 8-digit SWAR kernel (`parse_8_digits_at_spec` / `dec_val8`) is the headline result: 64-bit bit-parallel validation and folding is formally **proved identical** to exact textbook decimal parsing (`Some(v)` with `v < 100_000_000` iff all 8 bytes are ASCII digits). The full-precision parsers reuse it as a fast path with an exact `u64::MAX` overflow guard.

| Function | Proven property |
|---|---|
| `parse_8_digits_swar(chunk) -> Option<u64>` | equals `parse_8_digits_spec`: SWAR bit-parallel fold ≡ textbook decimal; `None` if `len < 8` or any non-digit |
| `parse_u64(src) -> Option<u64>` | equals `parse_u64_spec`: SWAR-accelerated decimal, exact `u64::MAX` overflow check (`18446744073709551616` → `None`) |
| `parse_i64(src) -> Option<i64>` | equals `parse_i64_spec`: `-`/`+` signs over ℤ, exact `i64::MIN = -2^63` edge case |
| `parse_u32(src) -> Option<u32>` | equals `parse_u32_spec`: `parse_u64` then `0..=4294967295` range check |
| `parse_i32(src) -> Option<i32>` | equals `parse_i32_spec`: `parse_i64` then `-2147483648..=2147483647` range check |
| `parse_hex_u64(src) -> Option<u64>` | equals `parse_hex_u64_spec`: 1..=16 hex digits, no `0x` prefix, overflow-checked |

## Usage

```rust
use atoi::{parse_8_digits_swar, parse_hex_u64, parse_i64, parse_u64};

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

// Hex (no 0x prefix)
assert_eq!(parse_hex_u64(b"DeadBeef01234567"), Some(0xdeadbeef01234567));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec (6/6), 0 axioms, 0 proof holes
```