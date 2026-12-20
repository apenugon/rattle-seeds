# `blake3`

Official-test-vector-compliant, zero-dependency, **100% end-to-end mathematically proved** BLAKE3 cryptographic hash function, keyed MAC, KDF, and XOF for Rattle.

## Highlights

- **9/9 `full_spec ★` — Fully Spec-Verified** (`0` axioms, `0` proof holes, **`10/10` proof-mutation kill rate (100.0%)** via `maraca shake --mutate`).
- **Complete end-to-end bit-for-bit proof in `specs/Lib.antt`:**
  - `quarter_round`: `result ≡ g_spec a b c d mx my`
  - `permute_msg`: `result ≡ permute_spec m.now`
  - `round_compress`: `result ≡ round_spec s.now m.now`
  - `compress`: `result ≡ blake3_compress_spec cv.now block_words.now counter block_len flags` (all 7 rounds + feed-forward)
  - `hash`: `result ≡ blake3_hash_spec input.now` (zero-copy chunk compression + arbitrary-length Merkle-tree stack folding!)
  - `keyed_hash`: `result ≡ blake3_keyed_hash_spec key.now input.now`
  - `derive_key`: `result ≡ blake3_derive_key_spec context.now key_material.now`
  - `hash_xof`: `result ≡ blake3_xof_spec input.now out_len`
  - `ct_eq_32`: exact biconditional `result ≡ true ↔ BytesEq32 a.now b.now`
- **Cross-checked against official `BLAKE3/test_vectors.json`** — exact byte-for-byte match for empty, 3 B, 64 B, 1024 B, 1025 B, 2048 B, 3072 B, keyed MAC, KDF, and 65-byte XOF vectors.

## Quick Start

```toml
# maraca.toml
[dependencies]
blake3 = "0.2.1"
```

```rust
use blake3::{ct_eq_32, derive_key, hash, hash_xof, keyed_hash};

let digest = hash(b"hello rattle");
let xof = hash_xof(b"hello rattle", 64);
let key = derive_key("my-app 2026 session key", b"secret-material");
let mac = keyed_hash(&key, b"payload");
assert!(ct_eq_32(&digest, &hash(b"hello rattle")));
```
