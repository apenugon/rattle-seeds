# `blake3`

Official-test-vector-compliant, zero-dependency, formally verified BLAKE3 cryptographic hash function, keyed MAC, KDF, and XOF for Rattle.

## Highlights

- **100% `full_functional` verified** — every public function (`compress`, `hash`, `keyed_hash`, `derive_key`, `hash_xof`, `ct_eq_32`) is proved `#[total]` with machine-checked AnTT contracts (`0` axioms, `0` proof holes).
- **Full BLAKE3 specification** — 7-round compression, single-chunk and full multi-chunk Merkle-tree hashing (`> 1024 B`), keyed MAC (`keyed_hash`), context-separated KDF (`derive_key`), extendable output (`hash_xof`), and constant-time comparison (`ct_eq_32`).
- **Cross-checked against official `BLAKE3/test_vectors.json`** — exact byte-for-byte match for empty, 3 B, 64 B, 1024 B, 1025 B, 2048 B, 3072 B, keyed MAC, KDF, and 65-byte XOF vectors.

## Quick Start

```toml
# maraca.toml
[dependencies]
blake3 = "0.1.0"
```

```rust
use blake3::{ct_eq_32, derive_key, hash, hash_xof, keyed_hash};

let digest = hash(b"hello rattle");
let xof = hash_xof(b"hello rattle", 64);
let key = derive_key("my-app 2026 session key", b"secret-material");
let mac = keyed_hash(&key, b"payload");
assert!(ct_eq_32(&digest, &hash(b"hello rattle")));
```
