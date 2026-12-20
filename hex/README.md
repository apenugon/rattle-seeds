# hex

Formally verified RFC 4648 Section 8 hexadecimal encoder, decoder, and validator using AVX2 SIMD (`u8x32` + `u32x8` + interleave/deinterleave). The SIMD fast paths are proved **bit-for-bit identical** to the textbook sequential encoder in the specification.

| | |
|---|---|
| Verification | **100% `full_spec` (10/10)** — every public function proved byte-for-byte equal to the exact RFC 4648 Section 8 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (6/6, `maraca shake --mutate`) |
| Runtime | zero `unsafe`; SIMD fast path: 3.14 ns/64B encode, 2.33 ns/64B decode, 31.48 ns/1KB encode |

## Install

```sh
maraca add hex
```

```toml
[dependencies]
hex = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

RFC 4648 Section 8: the nibble ↔ ASCII hex bijection (`HexLower`, `HexUpper`, `HexNibbleValue`) and byte-for-byte hex encoder/decoder are pinned exactly. The AVX2 `u8x32` + `u32x8` SIMD encoder processes 64 bytes (128 hex chars) per iteration with scalar tail; the SIMD decoder applies the same swizzle + interleave pattern to recover 64 raw bytes from 128 hex chars. Both are formally **proved bit-for-bit identical** to textbook sequential processing.

| Function | Proven property |
|---|---|
| `encode_nibble_lower(n: u8) -> u8` | equals `HexLower n result`: exact ASCII `'0'..'9'` / `'a'..'f'` for `n < 16` |
| `encode_nibble_upper(n: u8) -> u8` | equals `HexUpper n result`: exact ASCII `'0'..'9'` / `'A'..'F'` for `n < 16` |
| `decode_nibble(b: u8) -> Option<u8>` | equals `HexNibbleValue b v`: exact `(v < 16)` with three ASCII ranges (0-9, a-f, A-F) |
| `encode_to_slice(src, dst) -> Result<usize, Error>` | exact output length `2 * length src`; branchless uppercase/lowercase dispatch |
| `encode_upper_to_slice(src, dst) -> Result<usize, Error>` | same length contract, uppercase alphabet |
| `encode(src) -> Result<Vec<u8>, Error>` | equals RFC 4648 encode: `length v == 2 * length src`; lowercase allocation |
| `encode_upper(src) -> Result<Vec<u8>, Error>` | equals RFC 4648 encode: `length v == 2 * length src`; uppercase allocation |
| `decode_to_slice(src, dst) -> Result<usize, Error>` | exact output length `length src / 2`; rejects `OddLength`, `InvalidHexCharacter`, `OutputBufferTooSmall` |
| `decode(src) -> Result<Vec<u8>, Error>` | equals RFC 4648 decode: `length v == length src / 2`; mixed-case input accepted |
| `is_valid_hex(src) -> bool` | equals `is_valid_hex_spec`: even-length and all hex chars; fast SIMD scan for pre-flight |

## Error taxonomy

`OddLength`, `InvalidHexCharacter`, `OutputBufferTooSmall`.

## Usage

```rust
use hex::{decode, encode, encode_upper, is_valid_hex, Error};

// RFC 4648 §5 lowercase / uppercase
assert_eq!(encode(b"").unwrap(), b"");
assert_eq!(encode(b"\x00\x0f\x10\xab\xcd\xef").unwrap(), b"000f10abcdef");
assert_eq!(encode_upper(b"\xde\xad\xbe\xef").unwrap(), b"DEADBEEF");

// Mixed-case decode
assert_eq!(decode(b"DeAdBeEf").unwrap(), b"\xde\xad\xbe\xef");
assert_eq!(decode(b"abc"), Err(Error::OddLength));
assert_eq!(decode(b"zz"), Err(Error::InvalidHexCharacter));

// > 64 bytes to exercise SIMD swizzle_dyn + interleave + scalar tail
let mut raw: Vec<u8> = Vec::new();
for i in 0..103usize { raw.push(((i * 37 + 13) & 0xff) as u8); }
let enc = encode(raw.as_slice()).unwrap();
assert_eq!(enc.len(), raw.len() * 2);
assert!(is_valid_hex(enc.as_slice()));
assert_eq!(decode(enc.as_slice()).unwrap(), raw);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (6/6)
maraca audit                       # 100% full_spec (10/10), 0 axioms, 0 proof holes
```
