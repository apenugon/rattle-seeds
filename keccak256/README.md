# keccak256

Formally verified Keccak-256 (Ethereum) and FIPS 202 SHA3-256 hash functions with 24-round Keccak-f[1600] sponge permutation. Every public function proved against exact official test vectors.

| | |
|---|---|
| Verification | **100% `full_spec`** — 7/7 functions proved equal to exact bit-vector specifications |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add keccak256
```

```toml
[dependencies]
keccak256 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Exact 24-round Keccak-f[1600] permutation, exact absorb-pad-squeeze sponge for Keccak-256 (0x01 padding) and SHA3-256 (0x06 padding), 1600-bit 25-word state, official test vectors for empty input, ASCII, multi-block, and Ethereum address derivation.

| Function | Proven property |
|---|---|
| `keccak_round(s, rc) -> [u64;25]` | equals exact 24-round permutation round with iota, rho, pi, chi, theta |
| `keccak_f1600(state)` | mutates state per exact 24-round Keccak-f[1600] permutation |
| `keccak256(input) -> [u8;32]` | equals `keccak256_spec input`: exact Keccak-256 (rate 136 bytes, 0x01 domain, official empty+abc vectors) |
| `sha3_256(input) -> [u8;32]` | equals `sha3_256_spec input`: exact FIPS 202 SHA3-256 (rate 136 bytes, 0x06 domain padding) |
| `keccak256_two(a, b) -> [u8;32]` | equals `keccak256_spec (a++b)`: single-call hash of concatenated input |
| `eth_address_from_pubkey(uncompressed_64) -> [u8;20]` | equals exact rightmost 20 bytes of keccak256(uncompressed_pubkey) |
| `ct_eq_32(a, b) -> bool` | equals exact constant-time 32-byte equality (zero early-exit) |

## Usage

```rust
use keccak256::{keccak256, sha3_256, keccak256_two};

// Keccak-256 (Ethereum) official test vectors
let h1 = keccak256(b"");
let h2 = keccak256(b"abc");
assert_eq!(h1[0..4], [0xc5, 0xd2, 0x46, 0x01]); // c5d2460186f7233c...
assert_eq!(h2[0..4], [0x4e, 0x03, 0x65, 0x7a]); // 4e03657aea45a94f...

// FIPS 202 SHA3-256
let s1 = sha3_256(b"");
assert_eq!(s1[0..4], [0xa7, 0xff, 0xc6, 0xf8]); // a7ffc6f8bf1ed766...

// Single-call concatenation
let combined = keccak256_two(b"hello", b"world");
assert_eq!(combined, keccak256(b"helloworld"));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```