# base32

Formally verified RFC 4648 §6 (**Standard Base32**) and §7 (**Base32Hex**) encoder and strict canonical decoder — pairs with `totp` for decoding `otpauth://` secrets. Zero `unsafe`, zero axioms, zero proof holes.

| | |
|---|---|
| Version | `0.1.0` |
| Verification | **9/9 `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (9/9, `maraca audit --mutate`) |
| Tests | 3/3 passing (`maraca verify`) |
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

Decoder is strict: rejects invalid-length inputs (rem 1/3/6), malformed padding, invalid alphabet characters, and non-zero trailing pad bits.

| Function | Proven property |
|---|---|
| `encode_char_std(v) -> Option<u8>` | equals `b32_encode_char_spec false v`: 5-bit value → `A-Z2-7` byte (`None` for `v ≥ 32`) |
| `decode_char_std(b) -> Option<u8>` | equals `b32_decode_char_spec false b`: case-insensitive `A-Z`/`a-z`, `2-7` → 5-bit value |
| `encode_char_hex(v) -> Option<u8>` | equals `b32_encode_char_spec true v`: 5-bit value → `0-9A-V` byte |
| `decode_char_hex(b) -> Option<u8>` | equals `b32_decode_char_spec true b`: case-insensitive `0-9`, `A-V`/`a-v` → 5-bit value |
| `encoded_len(n, padded) -> usize` | equals `b32_encoded_len_spec`: exact RFC 4648 encoded byte length |
| `encode(input, padded) -> Vec<u8>` | equals `b32_encode_spec false padded`: full §6 Standard Base32 with optional `=` padding |
| `encode_hex(input, padded) -> Vec<u8>` | equals `b32_encode_spec true padded`: full §7 Base32Hex with optional `=` padding |
| `decode(input) -> Option<Vec<u8>>` | equals `b32_decode_spec false`: strict canonical §6 decode (padded or unpadded, case-insensitive) |
| `decode_hex(input) -> Option<Vec<u8>>` | equals `b32_decode_spec true`: strict canonical §7 decode |

## Usage

Official RFC 4648 vectors (in-crate `#[test]`):

```rust
use base32::{encode, encode_hex, decode, decode_hex};

assert_eq!(encode(b"foobar", true).as_slice(), b"MZXW6YTBOI======");
assert_eq!(encode(b"foobar", false).as_slice(), b"MZXW6YTBOI");
assert_eq!(encode_hex(b"foobar", true).as_slice(), b"CPNMUOJ1E8======");

// Case-insensitive roundtrip
assert_eq!(decode(b"mzxw6ytboi").unwrap().as_slice(), b"foobar");
assert_eq!(decode_hex(b"cpnmuoj1e8").unwrap().as_slice(), b"foobar");

// Strict rejections
assert!(decode(b"MZ======").is_none());   // non-zero trailing pad bits
assert!(decode(b"MY=").is_none());        // malformed padding
assert!(decode(b"MZXW6YT8").is_none());   // '8' not in Std Base32
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (9/9)
maraca audit                        # 9/9 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 3/3 test passing
```

## License

Apache-2.0 — see the workspace root [LICENSE](../LICENSE).
