# consistent_hash

**100% mathematically spec-verified** (`8/8 full_spec`, `0` axioms, `0` holes, `8/8` proof-level mutants killed = `100.0%`) consistent hashing: Google Jump Hash (Lamping & Veach 2014), rendezvous/HRW hashing, and sorted-ring lookup for Rattle. Composes verified `xxhash v0.2` (`6/6 full_spec`).

## Highlights

- **Formally Proved Google Jump Consistent Hash:** `jump_hash` implements Lamping & Veach's `O(ln N)` loop in exact 64-bit integer arithmetic with `JUMP_MULT = 2862933555777941757` and `POW2_31 = 2^31`; every result is machine-checked `< num_buckets`.
- **Rendezvous / HRW:** `rendezvous_score` uses the proved `xxh64(key, node_id)`; `rendezvous_select` picks argmax (lowest index breaks ties); `rendezvous_top2` returns two distinct argmax indices for primary + replica placement.
- **O(log N) Consistent Hash Ring:** `ring_lookup` binary search **proved bit-for-bit equal** to the linear clockwise scan `ring_lookup_spec`, wrapping past the last token to index 0.

## Quick Start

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
| `jump_hash(key: u64, num_buckets: u32) -> u32` | equals `jump_hash_spec`: full Lamping & Veach jump loop; result `< num_buckets` (requires `1 ≤ n ≤ 2^31 − 1`) |
| `jump_hash_bytes(key: &[u8], num_buckets: u32) -> u32` | equals `jump_hash_bytes_spec`: `jump_hash` composed with the proved `xxh64(key, 0)` |
| `rendezvous_score(key: &[u8], node_id: u64) -> u64` | equals `hrw_score_spec`: the proved `xxh64(key, node_id)` rendezvous score |
| `rendezvous_select(key: &[u8], nodes: &[u64]) -> Option<usize>` | equals `hrw_select_spec`: argmax score, lowest index breaks ties; `None` on empty node list |
| `rendezvous_top2(key: &[u8], nodes: &[u64]) -> Option<(usize, usize)>` | equals `hrw_top2_spec`: two distinct argmax indices (primary ≥ secondary); `None` if `< 2` nodes |
| `ring_lookup(ring_tokens: &[u64], key_hash: u64) -> Option<usize>` | equals `ring_lookup_spec`: O(log N) binary search **proved equal** to the linear clockwise scan; wraps past the last token to index 0; `None` iff ring empty (requires sorted ring) |
| `ring_lookup_bytes(ring_tokens: &[u64], key: &[u8]) -> Option<usize>` | equals `ring_lookup_bytes_spec`: `ring_lookup` composed with the proved `xxh64(key, 0)` |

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

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`8/8` public functions — **100% Fully Spec-Verified**) |
| Verified Together | `xxhash v0.2` (also `6/6 full_spec`) — bytes APIs compose the proved `xxh64` |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `8/8` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing |

## Verify

```sh
maraca audit                # 100% full_spec (8/8), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 1/1 test passing
maraca audit --mutate       # 100% proof-level mutation kill rate (8/8)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
## License

Apache-2.0 (declared in [`maraca.toml`](maraca.toml)).