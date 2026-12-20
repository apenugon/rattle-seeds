# merkle

**100% mathematically spec-verified** Merkle tree hashing and inclusion-proof verification for Rattle — **Verified Together (4)** on top of the 100% `full_spec` verified [`sha256`](https://maraca.dev/#/seed/sha256) (`^0.4.0`), [`blake3`](https://maraca.dev/#/seed/blake3) (`^0.2.1`), and [`keccak256`](https://maraca.dev/#/seed/keccak256) (`^0.1.0`) seeds from `maraca.dev`.

Every single public function is `#[total]`, zero `unsafe`, zero axioms, zero proof holes, and proved bit-for-bit identical to its mathematical specification in `specs/Lib.antt` — composing end-to-end with `sha256_spec`, `blake3_hash_spec`, and `keccak256_spec`!

## Verification Certificate

- **Version:** `0.2.0` — **Spec compliance:** `11/11 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Verified Together (4):** Composes formally verified `sha256 v0.4.0`, `blake3 v0.2.1`, and `keccak256 v0.1.0` end-to-end across crate boundaries (3 deps + self = 4 verified seeds)
- **Proof-level mutation testing:** `15/15 mutants killed (100.0%)` via `maraca shake --mutate`

## What Is Mathematically Proved (`specs/Lib.antt`)

| Function | Machine-Checked End-to-End Spec |
|---|---|
| `hash_leaf_sha256(data)` | `result ≡ sha256_spec (0 ∷ data.now)` (RFC 6962 §2.1 CT leaf separation) |
| `hash_node_sha256(left, right)` | `result ≡ sha256_spec (1 ∷ (left.now ++ right.now))` (RFC 6962 §2.1 CT internal node) |
| `hash_leaf_blake3(data)` | `result ≡ blake3_hash_spec (0 ∷ data.now)` (domain-separated BLAKE3 leaf) |
| `hash_node_blake3(left, right)` | `result ≡ blake3_hash_spec (1 ∷ (left.now ++ right.now))` (domain-separated BLAKE3 internal node) |
| `hash_leaf_keccak256(data)` | `result ≡ keccak256_spec data.now` (Ethereum leaf hashing) |
| `hash_node_keccak256(left, right)` | `result ≡ keccak256_spec (left.now ++ right.now)` (Ethereum ordered internal node) |
| `hash_pair_sorted_keccak256(a, b)` | `result ≡ hash_pair_sorted_keccak256_spec a.now b.now` (OpenZeppelin commutative sorted pair) |
| `verify_proof_sha256(leaf, siblings, is_right, root)` | `result ≡ verify_proof_sha256_spec ...` (RFC 6962 CT constant-time verifier) |
| `verify_proof_blake3(leaf, siblings, is_right, root)` | `result ≡ verify_proof_blake3_spec ...` (BLAKE3 constant-time verifier) |
| `verify_proof_keccak256(leaf, siblings, is_right, root)` | `result ≡ verify_proof_keccak256_spec ...` (Ethereum ordered verifier) |
| `verify_sorted_proof_keccak256(leaf, siblings, root)` | `result ≡ verify_sorted_proof_keccak256_spec ...` (OpenZeppelin sorted verifier) |

## Usage

Current version `0.2.0`. Exact `maraca.toml` dependency snippet (including the transitive `Verified Together` composition):

```toml
[dependencies]
merkle = "^0.2.0"

# merkle's own maraca.toml:
sha256 = "^0.4.0"
blake3 = "^0.2.1"
keccak256 = "^0.1.0"
```

```rust
use merkle::{hash_leaf_sha256, hash_node_sha256, verify_proof_sha256};

let l0 = hash_leaf_sha256(b"cert0");
let l1 = hash_leaf_sha256(b"cert1");
let root = hash_node_sha256(&l0, &l1);
assert!(verify_proof_sha256(&l0, &[l1], &[false], &root));
```
