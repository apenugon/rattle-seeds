# consistent_hash

**100% mathematically spec-verified** consistent hashing: Google Jump Hash (Lamping & Veach 2014), rendezvous/HRW hashing, and sorted-ring lookup:

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Verified Together | `xxhash` (also 100% `full_spec`) — bytes APIs compose the proved `xxh64` |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add consistent_hash
```

```toml
[dependencies]
consistent_hash = "0.1.0"
xxhash = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: `JUMP_MULT = 2862933555777941757`, `POW2_31 = 2^31`, `POW2_33 = 2^33` (jump-hash LCG).

| Function | Proven property |
|---|---|
| `jump_step(key: u64) -> u64` | equals `jump_step_spec`: exact one LCG step `(key * JUMP_MULT + 1) mod 2^64` |
| `jump_hash(key, num_buckets) -> u32` | equals `jump_hash_spec`: full Lamping & Veach jump loop; result `< num_buckets` (requires `1 ≤ n ≤ 2^31 − 1`) |
| `jump_hash_bytes(key, num_buckets) -> u32` | equals `jump_hash_bytes_spec`: `jump_hash` composed with the proved `xxh64(key, 0)` |
| `rendezvous_score(key, node_id) -> u64` | equals `hrw_score_spec`: the proved `xxh64(key, node_id)` rendezvous score |
| `rendezvous_select(key, nodes) -> Option<usize>` | equals `hrw_select_spec`: argmax score, lowest index breaks ties; `None` on empty node list |
| `rendezvous_top2(key, nodes) -> Option<(usize, usize)>` | equals `hrw_top2_spec`: two distinct argmax indices (primary ≥ secondary); `None` if `< 2` nodes |
| `ring_lookup(ring_tokens, key_hash) -> Option<usize>` | equals `ring_lookup_spec`: O(log N) binary search **proved equal** to the linear clockwise scan; wraps past the last token to index 0; `None` iff ring empty (requires sorted ring) |
| `ring_lookup_bytes(ring_tokens, key) -> Option<usize>` | equals `ring_lookup_bytes_spec`: `ring_lookup` composed with the proved `xxh64(key, 0)` |

## Usage

```rust
use consistent_hash::{jump_hash, rendezvous_select, rendezvous_top2, ring_lookup};

assert_eq!(jump_hash(0, 1), 0);

// Rendezvous (HRW): top-2 primary always matches plain select
let nodes: [u64; 4] = [101, 202, 303, 404];
let p = rendezvous_select(b"session:abc", &nodes).unwrap();
let (p2, s2) = rendezvous_top2(b"session:abc", &nodes).unwrap();
assert_eq!(p, p2);
assert!(p2 != s2);

// Sorted ring: clockwise lookup with wrap-around
let ring: [u64; 4] = [100, 250, 500, 900];
assert_eq!(ring_lookup(&ring, 100), Some(0));
assert_eq!(ring_lookup(&ring, 101), Some(1));
assert_eq!(ring_lookup(&ring, 901), Some(0)); // wrap-around!
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```