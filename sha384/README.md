# sha384

Formally verified FIPS 180-4 SHA-384 and SHA-512 cryptographic hash functions — 64-bit ARX compression, incremental streaming API, and hex encoding helpers, zero dependencies.

| | |
|---|---|
| Verification | **100% `full_spec` (21/21)** — every public function proved bit-for-bit equal to the exact FIPS 180-4 SHA-384/512 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (18/18, `maraca audit --mutate`) |
| Tests passed | **6** (`maraca verify`) |
| Runtime | zero `unsafe`, zero dependencies, every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add sha384
```

```toml
[dependencies]
sha384 = "0.4.0"
```

## Proven API (`specs/Lib.antt`)

FIPS 180-4 64-bit compression functions (K constants, σ/Σ rotations, Ch, Maj), message schedule, 80-round compression, incremental `Sha384`/`Sha512` streaming state machines, one-shot `digest384`/`digest512`, and hex encoding helpers — all proved equal to the exact mathematical spec.

| Function | Proven property |
|---|---|
| `Sha384::new() -> Sha384` | initial state equals FIPS 180-4 §5.3.5 H⁽⁰⁾ constants (384-bit truncation) |
| `Sha384::update(&mut self, data: &[u8])` | equals `update_spec`: incremental 128-byte block compression |
| `Sha384::finalize(self) -> [u8; 48]` | equals `finalize_spec`: final padding (128-bit length), big-endian state export (48 bytes) |
| `Sha512::new() -> Sha512` | initial state equals FIPS 180-4 §5.3.5 H⁽⁰⁾ constants (full 512-bit) |
| `Sha512::update(&mut self, data: &[u8])` | equals `update_spec`: incremental 128-byte block compression |
| `Sha512::finalize(self) -> [u8; 64]` | equals `finalize_spec`: final padding (128-bit length), big-endian state export (64 bytes) |
| `digest384(data: &[u8]) -> [u8; 48]` | equals `digest384_spec`: one-shot FIPS 180-4 SHA-384 (NIST vectors verified) |
| `digest512(data: &[u8]) -> [u8; 64]` | equals `digest512_spec`: one-shot FIPS 180-4 SHA-512 (NIST vectors verified) |
| `hex_digit(nibble: u8) -> u8` | equals `hex_digit_spec`: exact `'0'..'9'`/`'a'..'f'` for `nibble < 16` |
| `to_hex_bytes(bytes: &[u8]) -> Vec<u8>` | equals `to_hex_bytes_spec`: 2× lowercase ASCII hex output length |
| `to_hex(bytes: &[u8]) -> String` | UTF-8 encoded lowercase hex string |

## Usage

```rust
use sha384::{digest384, digest512, Sha384, to_hex};

// NIST FIPS 180-4 SHA-384("") test vector
assert_eq!(
    to_hex(digest384(b"").as_slice()).as_str(),
    "38b060a751ac96384cd9327eb1b1e36a21fdb71114be07434c0cc7bf63f6e1da274edebfe76f65fbd51ad2f14898b95b"
);

// NIST FIPS 180-4 SHA-512("abc") test vector
assert_eq!(
    to_hex(digest512(b"abc").as_slice()).as_str(),
    "ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a2192992a274fc1a836ba3c23a3feebbd454d4423643ce80e2a9ac94fa54ca49f"
);

// Incremental API equals one-shot
let mut h = Sha384::new();
h.update(b"abc");
assert_eq!(h.finalize(), digest384(b"abc"));

// Hex output length
assert_eq!(to_hex(&digest384(b"")).len(), 96); // 48 bytes → 96 hex chars
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (18/18)
maraca audit                       # 100% full_spec (21/21), 0 axioms, 0 proof holes
```