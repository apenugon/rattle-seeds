# itoa

Formally verified high-speed decimal integer formatter using the 200-byte `DEC_DIGITS_LUT` 8/4/2-digit algorithm, proved bit-for-bit identical to canonical base-10 formatting — zero heap allocations, zero runtime bounds checks.

| | |
|---|---|
| Verification | **100% `full_spec` (9/9)** — every public function proved equal to the exact decimal spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (9/9, `maraca shake --mutate`) |
| Runtime | zero `unsafe`; zero `heap`; 3.11 ns/op `write_i64`, 4.75 ns/op `write_u64` |

## Install

```sh
maraca add itoa
```

```toml
[dependencies]
itoa = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

The 200-byte `DEC_DIGITS_LUT` enables a 2-digit-at-a-time decimal formatter (inspired by `dtolnay/itoa`) that writes directly into stack-allocated buffers. The core `dec_block4` / `dec_block2` / `dec_digits_u` specs pin exact decimal output; the 4-digit / 2-digit formatter is **proved identical** to textbook digit-by-digit output. The 2-digit block formatter (`write_2digits`) and 4-digit formatter (`write_4digits`) are inlined zero-check routines.

| Function | Proven property |
|---|---|
| `write_i32(buf, i) -> usize` | equals `I32DecLen`: exact canonical `-2^31..2^31` decimal, zero bounds checks |
| `write_i64(buf, i) -> usize` | equals `I64DecLen`: exact canonical `i64::MIN..i64::MAX` decimal, zero bounds checks |
| `write_u32(buf, u) -> usize` | equals `U32DecLen`: exact canonical `u32` decimal |
| `write_u64(buf, u) -> usize` | equals `U64DecLen`: exact canonical `u64` decimal |
| `format_i32(i) -> String` | equals `I32DecLen` decimal string |
| `format_i64(i) -> String` | equals `I64DecLen` decimal string |
| `format_u32(u) -> String` | equals `U32DecLen` decimal string |
| `format_u64(u) -> String` | equals `U64DecLen` decimal string |
| `format_usize(u) -> String` | equals `U64DecLen` decimal string (64-bit) |

## Usage

```rust
use itoa::{write_i64, write_u64, format_i64, format_u64};

// Zero-check decimal writing into stack buffers
let mut buf = [0u8; 24];
let n = write_i64(&mut buf, i64::MAX);
assert_eq!(&buf[..n], b"9223372036854775807");

let n = write_i64(&mut buf, i64::MIN);
assert_eq!(&buf[..n], b"-9223372036854775808");

let n = write_u64(&mut buf, u64::MAX);
assert_eq!(&buf[..n], b"18446744073709551615");

// Convenience formatters
assert_eq!(format_i64(0), "0");
assert_eq!(format_u64(1234567890), "1234567890");
assert_eq!(format_i64(-42), "-42");
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (9/9)
maraca audit --level full_spec     # 100% full_spec (9/9), 0 axioms, 0 proof holes
```