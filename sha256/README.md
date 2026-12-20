# sha256

Formally verified, zero-dependency **FIPS 180-4 SHA-256** digest library in pure Rattle.

## What Is Proven (AnTT, 0 axioms, 0 proof holes)

- **Functional correctness (`ensures` contracts against `specs/Lib.antt`):**
  - FIPS 180-4 §4.1.2 bitwise primitives: `ch`, `maj`, `big_sigma0`, `big_sigma1`, `small_sigma0`, `small_sigma1`
  - FIPS 180-4 §6.2.2 message schedule recurrence: `schedule_word`
  - FIPS 180-4 §6.2.2 compression round & feed-forward: `compress_round`, `feed_forward_state`
  - Big-endian 32-bit word assembly: `be_u32_4`
  - FIPS 180-4 §5.3.3 initial hash values `H^(0)`: `Sha256::new`
  - Lowercase ASCII hexadecimal encoding/decoding: `hex_digit` (with `IsLowerHexByte`) and `hex_value`
- **Totality & panic-freedom:** All 23 public functions are `#[total]` — proved to terminate on all inputs with zero panics, zero overflows, zero out-of-bounds accesses, and zero IO.
- **End-to-end test vectors:** Verified against NIST FIPS 180-4 empty, `"abc"`, and 448-bit vectors plus streaming-vs-oneshot equivalence and hex round-trip tests.

## Usage

```rust
use sha256::{digest, digest_hex, Sha256};

let hex = digest_hex(b"abc");
assert_eq!(hex, "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad");
```

## Public API

| Function | Signature | Verified guarantee |
|---|---|---|
| `digest` | `(data) -> [u8; 32]` | bit-for-bit `sha256_spec` (FIPS 180-4) |
| `digest_hex` | `(data) -> String` | lowercase hex of `digest` |
| `Sha256::new` / `update` / `finalize` | streaming API | streaming ≡ one-shot (proved) |
| `ch`, `maj`, `big_sigma0/1`, `small_sigma0/1`, `k`, `schedule_word`, `compress_round`, `feed_forward_state` | bitwise primitives | exact FIPS 180-4 §4.1.2/§6.2.2 specs |
| `be_u32_4`, `state_to_bytes` | `(u8,u8,u8,u8) -> u32`, `([u32;8]) -> [u8;32]` | exact BE word assembly / digest serialization |
| `hex_digit`, `hex_value`, `to_hex_bytes`, `to_hex`, `from_hex_bytes`, `from_hex` | hex helpers | `IsLowerHexByte` / `IsLowerHexByte` inverse specs |

## Install

```toml
[dependencies]
sha256 = "^0.4.0"
```

## Version

`0.4.0` — zero dependencies (`maraca.toml` `[dependencies]` is empty).
