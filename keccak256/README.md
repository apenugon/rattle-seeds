# keccak256

Formally verified Keccak-256 (Ethereum) and FIPS 202 SHA3-256 with the 24-round Keccak-f[1600] sponge permutation, zero dependencies. All 7 public functions proved against exact official test vectors in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (7/7)** — every public function proved equal to its exact spec |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 8 tests passed) |
| Proof mutation kill rate | **100%** (8/8 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; 1600-bit `[u64; 25]` state |

## Install

```sh
maraca add keccak256
```

```toml
[dependencies]
keccak256 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `keccak_round(s: [u64; 25], rc: u64) -> [u64; 25]` | ≡ `keccak_round_spec`: exact round with iota, rho, pi, chi, theta |
| `keccak_f1600(state: &mut [u64; 25])` | ≡ `keccak_f1600_spec`: exact 24-round Keccak-f[1600] permutation |
| `keccak256(input: &[u8]) -> [u8; 32]` | ≡ `keccak256_spec input`: Keccak-256 sponge (rate 136 bytes, `0x01` domain padding) |
| `sha3_256(input: &[u8]) -> [u8; 32]` | ≡ `sha3_256_spec input`: FIPS 202 SHA3-256 (rate 136 bytes, `0x06` domain padding) |
| `keccak256_two(a: &[u8], b: &[u8]) -> [u8; 32]` | ≡ `keccak256_spec (a ++ b)`: single-call hash of the concatenation |
| `eth_address_from_pubkey(uncompressed_64: &[u8; 64]) -> [u8; 20]` | ≡ `eth_address_spec`: last 20 bytes `digest[12..32]` of `keccak256(x‖y)` (no `0x04` prefix) |
| `ct_eq_32(a: &[u8; 32], b: &[u8; 32]) -> bool` | exact constant-time 32-byte equality (XOR-accumulate, no early exit) |

## Usage

```rust
use keccak256::{ct_eq_32, keccak256, keccak256_two, sha3_256};

// Official Keccak-256 (Ethereum) test vectors
assert_eq!(&keccak256(b"")[..4], &[0xc5, 0xd2, 0x46, 0x01]); // c5d2460186f7233c...
assert_eq!(&keccak256(b"abc")[..4], &[0x4e, 0x03, 0x65, 0x7a]); // 4e03657aea45a94f...

// FIPS 202 SHA3-256 (different padding domain)
assert_eq!(&sha3_256(b"")[..4], &[0xa7, 0xff, 0xc6, 0xf8]); // a7ffc6f8bf1ed766...

// Single-call concatenation
assert_eq!(keccak256_two(b"hello", b"world"), keccak256(b"helloworld"));
assert!(ct_eq_32(&keccak256(b"abc"), &keccak256(b"abc")));
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (7/7), 0 axioms, 0 holes, 8/8 mutants killed
maraca verify           # VERIFIED ✔ — 8 tests passed, 0 proof holes
```