# merkle

Formally verified RFC 6962 Certificate Transparency (SHA-256), BLAKE3, and Ethereum/OpenZeppelin Keccak-256 Merkle tree hashing and inclusion-proof verification. Composed end-to-end on verified sha256, blake3, and keccak256 dependencies.

| | |
|---|---|
| Verification | **100% `full_spec`** — 11/11 functions proved equal to exact RFC 6962 + domain-separated specs |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add merkle
```

```toml
[dependencies]
merkle = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Exact RFC 6962 domain separation (leaf prefix 0x00, node prefix 0x01), BLAKE3 0x01 leaf prefix, Keccak-256 ordered and sorted-pair hashing, exact proof-of-inclusion verification with 32-byte digests and bounded path indices.

| Function | Proven property |
|---|---|
| `hash_leaf_sha256(data) -> [u8;32]` | equals exact sha256(0x00 \|\| data) per RFC 6962 domain separation |
| `hash_node_sha256(left, right) -> [u8;32]` | equals exact sha256(0x01 \|\| left \|\| right) |
| `hash_leaf_blake3(data) -> [u8;32]` | equals exact blake3(0x01 \|\| data) with key_len 0, output_len 32 |
| `hash_node_blake3(left, right) -> [u8;32]` | equals exact blake3(0x01 \|\| left \|\| right) |
| `hash_leaf_keccak256(data) -> [u8;32]` | equals exact keccak256(0x01 \|\| data) (Ethereum domain separation) |
| `hash_node_keccak256(left, right) -> [u8;32]` | equals exact keccak256(0x01 \|\| left \|\| right) |
| `hash_pair_sorted_keccak256(a, b) -> [u8;32]` | equals hash_node_keccak256(min(a,b), max(a,b)) (OpenZeppelin sorted pair) |
| `verify_proof_sha256(leaf, proof, root, is_left) -> bool` | equals exact inclusion proof with path indices |
| `verify_proof_blake3(leaf, proof, root, is_left) -> bool` | equals exact BLAKE3 inclusion proof |
| `verify_proof_keccak256(leaf, proof, root, is_left) -> bool` | equals exact Keccak-256 inclusion proof |
| `verify_sorted_proof_keccak256(leaf, proof, root, is_left) -> bool` | equals exact sorted-pair inclusion proof |

## Usage

```rust
use merkle::{hash_leaf_sha256, hash_node_sha256, hash_leaf_keccak256, 
             verify_proof_sha256};

// RFC 6962 domain separation
let leaf = hash_leaf_sha256(b"cert0");
// leaf != sha256(b"cert0") due to 0x00 prefix
let node = hash_node_sha256(&leaf, &leaf);
// node != sha256(leaf ++ leaf) due to 0x01 prefix

// BLAKE3 domain separation
let blake_leaf = hash_leaf_blake3(b"alice");

// Keccak-256 (Ethereum) ordered proof
let l0 = hash_leaf_keccak256(b"tx0");
let l1 = hash_leaf_keccak256(b"tx1");
let root = hash_node_keccak256(&l0, &l1);

let proof = [l1];
let is_left = true;
assert!(verify_proof_keccak256(&l0, &proof, &root, is_left));

// Inclusion proof verification (SHA-256)
let leaf2 = hash_leaf_sha256(b"data");
assert!(verify_proof_sha256(&leaf2, &[], &leaf2, true)); // empty proof
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```