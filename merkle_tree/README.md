# merkle_tree

Formally verified domain-separated SHA-256 binary Merkle tree (RFC 6962 style) with odd-node promotion and constant-time inclusion proof builder/verifier.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to its exact spec in `specs/Lib.antt` |
| Verified Together (2) | composes `sha256 ^0.4.0`; machine-checked chain from FIPS 180-4 SHA-256 rounds through every hash here |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`, zero panics (`#[total]`) |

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
| `leaf_hash(payload)` | equals `leaf_hash_spec`: exact `SHA-256(0x00 ‖ payload)` domain-separated leaf (RFC 6962 §2.1) |
| `node_hash(left, right)` | equals `node_hash_spec`: exact `SHA-256(0x01 ‖ left ‖ right)` internal node |
| `empty_root()` | equals `empty_root_spec`: exact `SHA-256([])` = `e3b0c442…b7852b855` |
| `ct_eq_hash(a, b)` | equals `ct_eq_hash_spec`: constant-time no-early-exit 32-byte equality |
| `merkle_level(nodes)` | equals `merkle_level_spec`: pairwise `node_hash` with trailing odd node promoted unchanged (anti-CVE-2012-2459); output length `(n+1)/2` |
| `merkle_root(leaves)` | equals `merkle_root_spec`: `empty_root()` for `[]`, `leaves[0]` for one leaf, iterative pairing otherwise |
| `compute_proof_root(leaf, sibs, dirs)` | equals spec: exact directional hash fold of the proof path |
| `verify_inclusion(leaf, sibs, dirs, root)` | equals spec: constant-time `true` iff folded root equals expected (mismatched lengths rejected) |
| `build_proof(leaves, index)` | equals `build_proof_spec`: `None` iff `index ≥ len`; otherwise the exact sibling/direction path |

## Usage

```rust
use merkle_tree::{build_proof, ct_eq_hash, empty_root, leaf_hash, merkle_root, verify_inclusion};

assert!(ct_eq_hash(&merkle_root(&[]), &empty_root()));  // e3b0c442…b7852b855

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
maraca shake --mutate              # proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```