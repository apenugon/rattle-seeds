# merkle

Formally verified RFC 6962 Certificate Transparency (SHA-256), BLAKE3, and Ethereum/OpenZeppelin Keccak-256 Merkle tree hashing and inclusion-proof verification, composed end-to-end on verified `sha256 ^0.4.0`, `blake3 ^0.2.1`, and `keccak256 ^0.1.0`. All 11 public functions `#[total]`, proved bit-for-bit equal to the exact specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (11/11)** — dependency chain: `sha256` 23/23, `blake3` 9/9, `keccak256` 7/7 pub fns proved |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 3 tests passed) |
| Proof mutation kill rate | **100%** (15/15 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; constant-time (no early-exit) proof comparison |

## Install

```sh
maraca add merkle
```

```toml
[dependencies]
merkle = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `hash_leaf_sha256(data) -> [u8; 32]` | ≡ RFC 6962 §2.1 `SHA-256(0x00 ‖ data)` |
| `hash_node_sha256(left, right) -> [u8; 32]` | ≡ `SHA-256(0x01 ‖ left ‖ right)` |
| `hash_leaf_blake3(data) -> [u8; 32]` | ≡ domain-separated `BLAKE3(0x00 ‖ data)` (leaf vs node separation proven even on 64-byte payloads) |
| `hash_node_blake3(left, right) -> [u8; 32]` | ≡ `BLAKE3(0x01 ‖ left ‖ right)` |
| `hash_leaf_keccak256(data) -> [u8; 32]` | ≡ domain-separated `Keccak-256(0x00 ‖ data)` |
| `hash_node_keccak256(left, right) -> [u8; 32]` | ≡ `Keccak-256(0x01 ‖ left ‖ right)` |
| `hash_pair_sorted_keccak256(a, b) -> [u8; 32]` | ≡ OpenZeppelin sorted-pair hash (order-independent: sorts `bytes_lt_32` before hashing) |
| `verify_proof_sha256(leaf, siblings, is_right, expected_root) -> bool` | ≡ exact RFC 6962 directional proof fold + constant-time root compare; `false` on length mismatch |
| `verify_proof_blake3(...)` | ≡ exact ordered BLAKE3 proof fold + constant-time compare |
| `verify_proof_keccak256(...)` | ≡ exact ordered Keccak-256 proof fold + constant-time compare |
| `verify_sorted_proof_keccak256(leaf, siblings, expected_root) -> bool` | ≡ order-independent sorted-pair proof fold |

## Usage

```rust
use merkle::{hash_leaf_sha256, hash_node_sha256, verify_proof_sha256};

let l0 = hash_leaf_sha256(b"cert0");
let l1 = hash_leaf_sha256(b"cert1");
let l2 = hash_leaf_sha256(b"cert2");
let l3 = hash_leaf_sha256(b"cert3");
let n01 = hash_node_sha256(&l0, &l1);
let n23 = hash_node_sha256(&l2, &l3);
let root = hash_node_sha256(&n01, &n23);

assert!(verify_proof_sha256(&l0, &[l1, n23], &[false, false], &root));
assert!(!verify_proof_sha256(&l0, &[l1, n23], &[true, false], &root)); // wrong direction
assert!(!verify_proof_sha256(&l0, &[l1], &[false, false], &root));     // short proof
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (11/11), 0 axioms, 0 holes, 15/15 mutants killed
maraca verify           # VERIFIED ✔ — 3 tests passed, 0 proof holes
```