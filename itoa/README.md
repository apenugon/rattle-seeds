# itoa

**100% mathematically spec-verified** high-speed decimal integer formatter using the 2-digit / 4-digit `DEC_DIGITS_LUT` algorithm (inspired by `dtolnay/itoa`) — zero heap allocations, zero runtime bounds checks, proved bit-for-bit identical to canonical base-10 decimal formatting.

| | |
|---|---|
| Verification | **100% `full_spec` (9/9)** — every public function proved equal to the exact decimal spec in `specs/Lib.antt` (`dec_digits_u` / `dec_digits_i` / `U64DecLen` / `I64DecLen` ...) |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Proof-level mutation kill rate | **100%** (9/9 mutants killed, `maraca audit --mutate`) |
| Tests | **1/1 passing** (`maraca verify`, boundaries incl. `i64::MIN`, `u128::MAX`) |
| Runtime | zero `unsafe`, zero heap allocation on write paths |

## Install

```sh
maraca add itoa
```

```toml
[dependencies]
itoa = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `format_u64_buf(n, buf: &mut [u8; 20]) -> usize` | writes canonical decimal into buffer, returns start offset; length ≡ `length (dec_digits_u n)` |
| `write_u64(n, dst) -> Option<usize>` | `Some k` ⇒ exact bytes `take k dst ≡ dec_digits_u n`, `U64DecLen k`; `None` iff `dst` too short |
| `write_i64(n, dst) -> Option<usize>` | same for signed decimal `dec_digits_i n` (sign byte handled exactly) |
| `write_u32` / `write_i32` | exact unsigned/signed decimal, bounded by `U32DecLen` / `I32DecLen` |
| `write_u128` / `write_i128` | exact 128-bit decimal (verified against `u128::MAX` / `i128::MIN`) |
| `format_u64(n) -> Vec<u8>` | equals `dec_digits_u n` exactly, `U64DecLen (length result)` |
| `format_i64(n) -> Vec<u8>` | equals `dec_digits_i n` exactly, `I64DecLen (length result)` |

## Usage

```rust
use itoa::{format_i64, format_u64, write_i64, write_u64};

// Zero-check decimal writing into stack buffers
let mut buf = [0u8; 24];
let n = write_i64(i64::MAX, &mut buf).unwrap();
assert_eq!(&buf[..n], b"9223372036854775807");
assert_eq!(write_i64(i64::MIN, &mut buf).unwrap(), 20);

// Convenience formatters (allocating)
assert_eq!(format_u64(u64::MAX), b"18446744073709551615");
assert_eq!(format_i64(-42), b"-42");
```

## Verify

```sh
maraca audit --mutate   # 9/9 mutants killed (100%), 9/9 full_spec, PASSED ✓
maraca verify           # 1/1 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](LICENSE).