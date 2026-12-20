# bloom_filter

**100% mathematically spec-verified** Bloom filter with Kirsch–Mitzenmacher (2006) double hashing, plus proven set-like union/intersect operations:

| | |
|---|---|
| Version | `0.1.0` |
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (15/15, `maraca audit --mutate`) |
| Tests | 1/1 passing (`maraca verify`) |
| Verified Together | `xxhash` (also 100% `full_spec`) — probe hashing uses the proved `xxh64` |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add bloom_filter
```

```toml
[dependencies]
bloom_filter = "0.1.0"
xxhash = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: `SEED2 = 0x9E37_79B9_7F4A_7C15` (golden-ratio second seed); the second hash is `xxh64(item, SEED2) | 1` (odd multiplier so every probe is reachable).

| Function | Proven property |
|---|---|
| `probe_index(h1, h2, k, m_bits) -> usize` | equals `probe_index_spec`: `(h1 + k * h2) mod 2^64 mod m_bits`; result `< m_bits` |
| `BloomFilter::new(num_words, num_hashes)` | words in `1..=1048576`, hashes in `1..=16`; starts all-zero (`is_empty` holds) |
| `bit_len / num_hashes / word_len` | return exactly `words * 64`, the hash count, and the word count |
| `is_empty(&self) -> bool` | equals `all_zero_go`: true iff every bit is clear |
| `get_bit(&self, pos) -> bool` | equals `bloom_get_bit_spec`: exact bit read of the backing word array |
| `insert(&mut self, item)` | equals `bloom_insert_spec`: sets exactly the `k` Kirsch–Mitzenmacher probe positions |
| `contains(&self, item) -> bool` | equals `bloom_contains_spec`: **zero false negatives** — every inserted item is contained (false positives possible, as specified) |
| `clear(&mut self)` | all-clear post-state, shape preserved |
| `union / intersect(&self, other) -> Option<BloomFilter>` | bitwise OR / AND over the words; `None` iff shapes mismatch; union contains everything either side contained |

## Usage

```rust
use bloom_filter::BloomFilter;

let mut a = BloomFilter::new(16, 4); // 1024 bits, 4 hashes
assert!(a.is_empty());
assert_eq!(a.bit_len(), 1024);

a.insert(b"apple");
a.insert(b"banana");
assert!(a.contains(b"apple"));            // zero false negatives
assert!(!a.contains(b"definitely-not-inserted-xyz-12345"));

// Set-like ops are bitwise, with shape checking
let mut b = BloomFilter::new(16, 4);
b.insert(b"banana");
b.insert(b"cherry");
let u = a.union(&b).unwrap();
assert!(u.contains(b"apple") && u.contains(b"banana") && u.contains(b"cherry"));
let inter = a.intersect(&b).unwrap();
assert!(inter.contains(b"banana"));

assert!(a.union(&BloomFilter::new(8, 4)).is_none()); // shape mismatch
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (15/15)
maraca audit                        # 12/12 full_spec, 0 axioms, 0 proof holes, PASSED ✓
```