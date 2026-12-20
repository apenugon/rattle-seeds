# merkle_tree

Formally verified domain-separated SHA-256 binary Merkle tree (RFC 6962 style) with odd-node promotion and constant-time inclusion proof builder/verifier. Composes verified `sha256 ^0.4.0`; all 9 public functions `#[total]`, proved equal to the exact specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (9/9)** — dependency chain: `sha256` 23/23 pub fns proved |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 1 test passed) |
| Proof mutation kill rate | **100%** (11/11 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`, zero panics (`#[total]`), constant-time hash comparison |

## Install

```sh
maraca add merkle_tree
```

```toml
[dependencies]
merkle_tree = "0.1.0"
sha256 = "^0.4.0"
```

## Proven API (`specs/Lib.antt`, composing `sha256_spec`)

| Function | Proven property |
|---|---|
| `leaf_hash(payload: &[u8]) -> [u8; 32]` | ≡ `leaf_hash_spec`: exact `SHA-256(0x00 ‖ payload)` domain-separated leaf (RFC 6962 §2.1) |
| `node_hash(left, right: &[u8; 32]) -> [u8; 32]` | ≡ `node_hash_spec`: exact `SHA-256(0x01 ‖ left ‖ right)` internal node |
| `empty_root() -> [u8; 32]` | ≡ `empty_root_spec`: exact `SHA-256([])` = `e3b0c442…b7852b855` |
| `ct_eq_hash(a, b: &[u8; 32]) -> bool` | ≡ `ct_eq_hash_spec`: constant-time no-early-exit 32-byte equality |
| `merkle_level(nodes: &[[u8; 32]]) -> Vec<[u8; 32]>` | ≡ `merkle_level_spec`: pairwise `node_hash` with trailing odd node promoted unchanged (anti-CVE-2012-2459); output length `(n+1)/2` |
| `merkle_root(leaves: &[[u8; 32]]) -> [u8; 32]` | ≡ `merkle_root_spec`: `empty_root()` for `[]`, `leaves[0]` for one leaf, iterative pairing otherwise |
| `compute_proof_root(leaf, siblings, is_right) -> [u8; 32]` | ≡ `compute_proof_root_spec`: exact directional hash fold (`is_right[i]`: sibling is RIGHT child) |
| `verify_inclusion(leaf, siblings, is_right, expected_root) -> bool` | ≡ `verify_inclusion_spec`: constant-time `true` iff folded root matches; mismatched lengths rejected |
| `build_proof(leaves: &[[u8; 32]], index: usize) -> Option<(Vec<[u8; 32]>, Vec<bool>)>` | ≡ `build_proof_spec`: `None` iff `index ≥ len`; otherwise exact sibling/direction path |

## Usage

```rust
use merkle_tree::{build_proof, ct_eq_hash, empty_root, leaf_hash, merkle_root, verify_inclusion};

assert!(ct_eq_hash(&merkle_root(&[]), &empty_root())); // e3b0c442…b7852b855

// 5-leaf (odd-count) tree: every inclusion proof verifies
let leaves: [_[u8; 32]; 5] = [leaf_hash(b"tx0"), leaf_hash(b"tx1"), leaf_hash(b"tx2"),
                              leaf_hash(b"tx3"), leaf_hash(b"tx4")];
let root = merkle_root(&leaves);
for i in 0..5 {
    let (sibs, dirs) = build_proof(&leaves, i).unwrap();
    assert!(verify_inclusion(&leaves[i], sibs.as_slice(), dirs.as_slice(), &root));
    assert!(!verify_inclusion(&leaf_hash(b"tampered"), sibs.as_slice(), dirs.as_slice(), &root));
}
assert!(build_proof(&leaves, 5).is_none());
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (9/9), 0 axioms, 0 holes, 11/11 mutants killed
maraca verify           # VERIFIED ✔ — 1 test passed, 0 proof holes
```