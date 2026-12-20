# sha256

Zero-dependency FIPS 180-4 SHA-256 digest library — fully proven total and panic-free, with hex encoding helpers and incremental streaming API.

| | |
|---|---|
| Verification | **100% `full_spec` (23/23)** — every public function proved bit-for-bit equal to the exact FIPS 180-4 SHA-256 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (20/20, `maraca audit --mutate`) |
| Tests passed | **6** (`maraca verify`) |
| Runtime | zero `unsafe`, zero dependencies, every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add sha256
```

```toml
[dependencies]
sha256 = "0.4.0"
```

## Proven API (`specs/Lib.antt`)

FIPS 180-4 SHA-256 compression functions (K constants, σ/Σ rotations, Ch, Maj), message schedule, 64-round compression, incremental `Sha256` streaming state machine, one-shot `digest`, and hex encode/decode helpers — all proved equal to the exact mathematical spec.

| Function | Proven property |
|---|---|
| `Sha256::new() -> Sha256` | initial state equals FIPS 180-4 §5.3.3 H⁽⁰⁾ constants |
| `Sha256::update(&mut self, data: &[u8])` | equals `update_spec`: incremental padding + 64-byte block compression |
| `Sha256::finalize(self) -> [u8; 32]` | equals `finalize_spec`: final padding, length append, big-endian state export |
| `digest(data: &[u8]) -> [u8; 32]` | equals `digest_spec`: one-shot FIPS 180-4 SHA-256 (NIST vectors verified) |
| `hex_digit(nibble: u8) -> u8` | equals `hex_digit_spec`: exact `'0'..'9'`/`'a'..'f'` for `nibble < 16` |
| `to_hex_bytes(bytes: &[u8]) -> Vec<u8>` | equals `to_hex_bytes_spec`: 2× lowercase ASCII hex output length |
| `to_hex(bytes: &[u8]) -> String` | UTF-8 encoded lowercase hex string |
| `hex_value(b: u8) -> Option<u8>` | equals `hex_value_spec`: `Some(0..=15)` for `0-9`/`a-f`/`A-F`, `None` otherwise |
| `from_hex_bytes(bs: &[u8]) -> Option<Vec<u8>>` | equals `from_hex_bytes_spec`: even-length, all hex chars → raw bytes |
| `from_hex(s: &str) -> Option<Vec<u8>>` | UTF-8 string to raw bytes via hex decoding |
| `digest_hex(data: &[u8]) -> String` | hex-encoded SHA-256 digest |

## Usage

```rust
use sha256::{digest, digest_hex, from_hex, to_hex};

// NIST FIPS 180-4 test vectors
assert_eq!(
    digest_hex(b""),
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
);
assert_eq!(
    digest_hex(b"abc"),
    "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"
);

// Hex helpers: roundtrip + rejection
let data = b"\x00\x01\xfe\xff\x7f\x80hello";
assert_eq!(from_hex(to_hex(data).as_str()), Some(data.to_vec()));
assert_eq!(from_hex("zz"), None);   // invalid hex char
assert_eq!(from_hex("abc"), None);  // odd length

// Raw digest length
assert_eq!(digest(b"abc").len(), 32);
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (20/20)
maraca audit                       # 100% full_spec (23/23), 0 axioms, 0 proof holes
```