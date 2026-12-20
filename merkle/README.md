# merkle

**100% mathematically spec-verified** Merkle tree hashing and inclusion-proof verification for Rattle — **Verified Together (3)** on top of the formally verified [`blake3`](https://maraca.dev/#/seed/blake3) and [`keccak256`](https://maraca.dev/#/seed/keccak256) seeds from `maraca.dev`.

Every single public function is `#[total]`, zero `unsafe`, zero axioms, zero proof holes, and proved bit-for-bit identical to its mathematical specification in `specs/Lib.antt` — composing end-to-end with `blake3_hash_spec` and `keccak256_spec`!

## Verification Certificate

- **Spec compliance:** `8/8 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Verified Together:** Composes formally verified `blake3` (`^0.2.1`) and `keccak256` (`^0.1.0`) end-to-end across crate boundaries
- **Proof-level mutation testing:** `100.0%` mutants killed via `maraca shake --mutate`

## What Is Mathematically Proved (`specs/Lib.antt`)

| Function | Machine-Checked End-to-End Spec |
|---|---|
| `hash_leaf_blake3(data)` | `result ≡ blake3_hash_spec (0 ∷ data.now)` (RFC 6962-style `0x00` domain separation) |
| `hash_node_blake3(left, right)` | `result ≡ blake3_hash_spec (1 ∷ (left.now ++ right.now))` (`0x01` internal node separation) |
| `hash_leaf_keccak256(data)` | `result ≡ keccak256_spec data.now` (Ethereum leaf hashing) |
| `hash_node_keccak256(left, right)` | `result ≡ keccak256_spec (left.now ++ right.now)` (Ethereum ordered internal node) |
| `hash_pair_sorted_keccak256(a, b)` | `result ≡ hash_pair_sorted_keccak256_spec a.now b.now` (OpenZeppelin commutative sorted pair `Keccak256(min(a,b) || max(a,b))`) |
| `verify_proof_blake3(leaf, siblings, is_right, expected_root)` | `result ≡ verify_proof_blake3_spec leaf.now siblings.now is_right.now expected_root.now` (constant-time root comparison) |
| `verify_proof_keccak256(leaf, siblings, is_right, expected_root)` | `result ≡ verify_proof_keccak256_spec leaf.now siblings.now is_right.now expected_root.now` (constant-time root comparison) |
| `verify_sorted_proof_keccak256(leaf, siblings, expected_root)` | `result ≡ verify_sorted_proof_keccak256_spec leaf.now siblings.now expected_root.now` (OpenZeppelin sorted proof verification) |

## Usage

Add to your `maraca.toml`:

```toml
[dependencies]
merkle = "^0.1.0"
```

```rust
use merkle::{hash_leaf_blake3, hash_node_blake3, verify_proof_blake3};

let l0 = hash_leaf_blake3(b"alice");
let l1 = hash_leaf_blake3(b"bob");
let root = hash_node_blake3(&l0, &l1);
assert!(verify_proof_blake3(&l0, &[l1], &[false], &root));
```

## Verify Locally

```bash
maraca shake --mutate
```
