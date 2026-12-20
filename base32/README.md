# base32

Formally verified RFC 4648 §6 (**Standard Base32**) and §7 (**Base32Hex**) encoder and strict canonical decoder — pairs with `totp` for decoding `otpauth://` secrets.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add base32
```

```toml
[dependencies]
base32 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Canonicality pinned exactly: padded length is a multiple of 8; invalid residues `% 8 ∈ {1, 3, 6}` rejected; non-zero trailing pad bits rejected; padding must be a trailing contiguous run of `=`.

| Function | Proven property |
|---|---|
| `encode_char_std(v) -> Option<u8>` | equals `b32_encode_char_spec false v`: `A-Z 2-7` for `v < 32`, `None` otherwise |
| `decode_char_std(b) -> Option<u8>` | equals `b32_decode_char_spec false b`: case-insensitive inverse; `Some v → v < 32` |
| `encode_char_hex(v) -> Option<u8>` | equals `b32_encode_char_spec true v`: `0-9 A-V` for `v < 32`, `None` otherwise |
| `decode_char_hex(b) -> Option<u8>` | equals `b32_decode_char_spec true b`: case-insensitive inverse; `Some v → v < 32` |
| `encoded_len(n, padded) -> usize` | equals `b32_encoded_len_spec`: exact RFC 4648 encoded byte length (padded is a multiple of 8) |
| `encode(input, padded) -> Vec<u8>` | equals `b32_encode_spec`: exact RFC 4648 §6 Standard Base32 with optional `=` padding |
| `encode_hex(input, padded) -> Vec<u8>` | equals `b32_encode_hex_spec`: exact RFC 4648 §7 Base32Hex |
| `decode(input) -> Option<Vec<u8>>` | equals `b32_decode_spec`: strict two-sided — rejects `len % 8 ∈ {1, 3, 6}`, invalid chars, malformed padding, non-zero trailing bits |
| `decode_hex(input) -> Option<Vec<u8>>` | equals `b32_decode_hex_spec`: strict Base32Hex decode |

## Usage

```rust
use base32::{decode, decode_hex, encode, encode_hex, encoded_len};

// RFC 4648 §10 Standard Base32 vectors (padded)
assert_eq!(encode(b"", true).as_slice(), b"");
assert_eq!(encode(b"f", true).as_slice(), b"MY======");
assert_eq!(encode(b"fo", true).as_slice(), b"MZXQ====");
assert_eq!(encode(b"foo", true).as_slice(), b"MZXW6===");
assert_eq!(encode(b"foob", true).as_slice(), b"MZXW6YQ=");
assert_eq!(encode(b"fooba", true).as_slice(), b"MZXW6YTB");
assert_eq!(encode(b"foobar", true).as_slice(), b"MZXW6YTBOI======");

// Unpadded + case-insensitive roundtrip
assert_eq!(encode(b"foobar", false).as_slice(), b"MZXW6YTBOI");
assert_eq!(decode(b"mzxw6ytboi").unwrap(), b"foobar");

// Base32Hex vectors
assert_eq!(encode_hex(b"foobar", true).as_slice(), b"CPNMUOJ1E8======");
assert_eq!(decode_hex(b"cpnmuoj1e8").unwrap(), b"foobar");

// Strict rejections
assert!(decode(b"A").is_none());            // len % 8 == 1
assert!(decode(b"AAA").is_none());          // len % 8 == 3
assert!(decode(b"AAAAAA").is_none());       // len % 8 == 6
assert!(decode(b"MZ======").is_none());     // non-zero trailing pad bits
assert!(decode(b"MY==MY==").is_none());     // interior '='
assert!(decode_hex(b"CPNMUOJW").is_none()); // 'W' not in Base32Hex

assert_eq!(encoded_len(1, true), 8);
assert_eq!(encoded_len(1, false), 2);
assert_eq!(encoded_len(6, false), 10);
assert_eq!(encoded_len(6, true), 16);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```