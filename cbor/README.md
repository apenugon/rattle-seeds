# cbor

Formally verified RFC 8949 §4.2.1 Core Deterministic CBOR encoder, strict canonical decoder, and non-recursive structural validator (WebAuthn/COSE/IoT safe).

| | |
|---|---|
| Version | `0.1.0` |
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (12/12, `maraca audit --mutate`) |
| Tests | 1/1 passing (`maraca verify`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add cbor
```

```toml
[dependencies]
cbor = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Canonicality pinned exactly: shortest-form integers only (`ai=24..27` rejected if the value fits a smaller form), `ai >= 28` (indefinite/reserved) rejected, `ai` in `20..23` (simple values other than `false`/`true`/`null`/`undefined`) rejected by the validator.

| Function | Proven property |
|---|---|
| `encode_head(major, arg) -> Option<Vec<u8>>` | equals `encode_head_spec`: shortest-form head bytes; `None` iff `major > 7` |
| `decode_head(bs, pos) -> Option<(u8, u64, usize)>` | equals `decode_head_spec`: two-sided — rejects truncation, reserved `ai >= 28`, and all non-shortest integer encodings |
| `encode_uint(v) -> Vec<u8>` | equals `encode_uint_spec`: canonical Major 0 unsigned integer |
| `encode_negint(n) -> Vec<u8>` | equals `encode_negint_spec`: canonical Major 1 negative integer representing `-(n+1)` |
| `encode_bytes(payload) -> Vec<u8>` | equals `encode_bytes_spec`: `head(2, len) ++ payload` |
| `encode_text(text) -> Vec<u8>` | equals `encode_text_spec`: `head(3, len) ++ text` |
| `encode_bool(b) -> u8` | equals `encode_bool_spec`: exact `0xF4` / `0xF5` |
| `encode_null() -> u8` | equals `encode_null_spec`: exact `0xF6` |
| `decode_bytes(bs, pos) -> Option<(Vec<u8>, usize)>` | equals `decode_bytes_spec`: two-sided Major 2 byte string |
| `decode_bool(bs, pos) -> Option<(bool, usize)>` | equals `decode_bool_spec`: two-sided boolean simple value |
| `validate_cbor(bs) -> bool` | equals `validate_cbor_spec`: non-recursive structural validity — canonical heads throughout, no trailing garbage, no indefinite-length forms; accepts tags (major 6) and simple values `false`/`true`/`null`/`undefined` (`0xF4..0xF7`) |

## Usage

```rust
use cbor::{encode_uint, encode_negint, encode_bytes, encode_text,
           encode_bool, encode_null, decode_head, decode_bytes, decode_bool,
           validate_cbor};

// RFC 8949 Appendix A canonical integer vectors
assert_eq!(encode_uint(0), vec![0x00]);
assert_eq!(encode_uint(23), vec![0x17]);
assert_eq!(encode_uint(24), vec![0x18, 0x18]);
assert_eq!(encode_uint(1000), vec![0x19, 0x03, 0xe8]);
assert_eq!(encode_negint(0), vec![0x20]);            // -1
assert_eq!(encode_negint(99), vec![0x38, 0x63]);     // -100

// Strict non-canonical rejection (§4.2.1)
assert_eq!(decode_head(&[0x18, 0x05], 0), None);       // overlong 1-byte uint 5
assert_eq!(decode_head(&[0x19, 0x00, 0xff], 0), None); // overlong 2-byte uint 255
assert_eq!(decode_head(&[0x19, 0x03, 0xe8], 0), Some((0, 1000, 3)));

let bs = encode_bytes(b"\x01\x02\x03\x04");
assert_eq!(bs, vec![0x44, 0x01, 0x02, 0x03, 0x04]);
assert_eq!(decode_bytes(bs.as_slice(), 0), Some((vec![1, 2, 3, 4], 5)));
assert_eq!(encode_text(b"IETF"), vec![0x64, 0x49, 0x45, 0x54, 0x46]);

assert_eq!(encode_bool(false), 0xF4);
assert_eq!(encode_bool(true), 0xF5);
assert_eq!(encode_null(), 0xF6);
assert_eq!(decode_bool(&[0xF5], 0), Some((true, 1)));

// Nested canonical map: {"a": 1, "b": [2, 3]}
let ok: [u8; 9] = [0xa2, 0x61, 0x61, 0x01, 0x61, 0x62, 0x82, 0x02, 0x03];
assert!(validate_cbor(&ok));
assert!(!validate_cbor(&[0x81, 0x18, 0x01, 0x00])); // non-canonical inside map
assert!(!validate_cbor(&[0xa2, 0x61, 0x61, 0x01]));  // truncated
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (12/12)
maraca audit                        # 11/11 full_spec, 0 axioms, 0 proof holes, PASSED ✓
```