# hex

Formally verified SIMD (AVX2 `u8x32` `VPSHUFB` swizzle + `interleave`/`deinterleave`) hexadecimal encoder and decoder — 64 raw bytes (128 hex chars) per iteration with a scalar tail.

| | |
|---|---|
| Verification | **100% functional proof** — every public function carries an AnTT `ensures` contract in `specs/Lib.antt`; no value-level `*_spec` postconditions, so no `full_spec` claim |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add hex
```

```toml
[dependencies]
hex = "0.1.1"
```

## Proven API (`specs/Lib.antt`)

Contracts pinned exactly: `HexLower n c` / `HexUpper n c` for nibbles; `HexNibbleValue b v` for decodes; encode length is exactly `2 * input.len()` with output buffer bound enforced.

| Function | Proven property |
|---|---|
| `encode_nibble_lower(n) -> u8` | `HexLower n result`: exact ASCII `'0'..'9'` / `'a'..'f'` for `n < 16` |
| `encode_nibble_upper(n) -> u8` | `HexUpper n result`: exact ASCII `'0'..'9'` / `'A'..'F'` for `n < 16` |
| `decode_nibble(b) -> Option<u8>` | two-sided: `Some v` only for valid hex chars with `HexNibbleValue b v` (`v < 16`); `None` otherwise |
| `encode_to_slice(src, dst) -> Result<usize, Error>` | `Ok(n) → n == 2 * length src ∧ n ≤ length dst`; branchless branch on upper/lower |
| `encode_upper_to_slice(src, dst) -> Result<usize, Error>` | same length contract, uppercase alphabet |
| `encode(src) -> Result<Vec<u8>, Error>` | `Ok(v) → length v == 2 * length src`; lowercase allocation |
| `encode_upper(src) -> Result<Vec<u8>, Error>` | `Ok(v) → length v == 2 * length src`; uppercase allocation |
| `decode_to_slice(src, dst) -> Result<usize, Error>` | `Ok(n) → n == length src / 2 ∧ buffer fits`; rejects `OddLength`, `InvalidHexCharacter`, `OutputBufferTooSmall` |
| `decode(src) -> Result<Vec<u8>, Error>` | `Ok(v) → length v == length src / 2`; mixed-case input accepted |
| `is_valid_hex(src) -> bool` | `true → even-length ASCII hex`; fast SIMD scan for pre-flight validation |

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
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes
```