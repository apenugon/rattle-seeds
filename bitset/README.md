# bitset

Formally verified AVX2 `u64x4` SIMD dense bitset (`fixedbitset` equivalent). Honest status: the proofs are **shape-and-bounds contracts, not value-level specs** — 3 of 16 functions reach `full_spec`; the other 13 carry `bounds_only` contracts (capacity/length preservation, field invariants, one-sided bounds).

| | |
|---|---|
| Version | `0.1.1` |
| Verification | **`partial_spec` — 3/16 `full_spec`, 13/16 `bounds_only`** (`maraca audit`, PASSED ✓; no `[policy]` section in `Seed.toml`, so the effective policy level is `used_functional`) |
| Axioms / proof holes | **0 / 0** (all 16 contracts fully proved as written) |
| AnTT proof-level mutation kill rate | **29.4%** (5/17 mutants killed, `maraca audit --mutate`) — weak by design: bounds-only contracts cannot pin bit-level behavior |
| Tests | 1/1 passing (`maraca verify`, VERIFIED ✔) |
| Runtime | zero `unsafe`; AVX2 `u64x4` bulk set algebra, 4-way unrolled hardware `POPCNT`, `TZCNT` bit search |

## Install

```sh
maraca add bitset
```

```toml
[dependencies]
bitset = "0.1.1"
```

## Proven API (`specs/Lib.antt` + `proofs/Invariants.antt`)

`specs/Lib.antt` defines only two abbreviations — `WordsForBits n = (n + 63) / 64` and `BitCapacity w = w * 64`. Contracts are stated directly against them:

| Function | Proven property |
|---|---|
| `BitSet::new(num_bits) -> BitSet` | **full spec**: `requires num_bits ≤ 1e9`; `result.num_bits ≡ num_bits`; `length result.bits ≡ WordsForBits num_bits` |
| `BitSet::len(&self) -> usize` | **full spec**: `result ≡ self.num_bits` |
| `BitSet::word_len(&self) -> usize` | **full spec**: `result ≡ length self.bits` |
| `BitSet::is_empty(&self) -> bool` | `bounds_only`: `result ≡ true → num_bits ≡ 0` (one-way) |
| `set` / `clear` / `toggle` | `bounds_only`: `length self.bits` and `num_bits` preserved (field-preservation only) |
| `test(&self, bit) -> bool` | `bounds_only`: `num_bits ≤ bit → result ≡ false` (conditional only) |
| `clear_all` / `copy_from` | `bounds_only`: length & `num_bits` preserved |
| `count_ones(&self) -> usize` | `bounds_only`: `requires length self.bits ≤ 1e8`; `result ≤ BitCapacity (length self.bits)` |
| `union_with` / `intersect_with` / `difference_with` | `bounds_only`: length & `num_bits` preserved |
| `first_set(&self) -> Option<usize>` | `bounds_only`: `Some(i) ⇒ i < BitCapacity (length self.bits)` |
| `next_set(&self, from) -> Option<usize>` | `bounds_only`: `Some(i) ⇒ from ≤ i < BitCapacity (length self.bits)` |

The 12 surviving mutants are all no-op/constant-body mutations in these `bounds_only` functions — exactly what the contract strength predicts.

## Usage

```rust
use bitset::BitSet;

let mut a = BitSet::new(512);
a.set(0); a.set(63); a.set(64); a.set(300); a.set(511);

assert!(a.test(300));
assert!(!a.test(999));          // out-of-range always false (proved)
assert_eq!(a.count_ones(), 5);
assert_eq!(a.first_set(), Some(0));
assert_eq!(a.next_set(1), Some(63));

// SIMD-accelerated set algebra (AVX2 u64x4)
let mut b = BitSet::new(512);
b.set(64); b.set(200); b.set(511);

let mut u = BitSet::new(512);
u.copy_from(&a);
u.union_with(&b);
assert_eq!(u.count_ones(), 6);

let mut inter = BitSet::new(512);
inter.copy_from(&a);
inter.intersect_with(&b);
assert_eq!(inter.count_ones(), 2);
```

## Verify

```sh
maraca audit                        # 3/16 full_spec, 0 axioms, 0 proof holes (PASSED ✓)
maraca audit --mutate               # 29.4% kill rate (5/17) — bounds-only contracts
maraca verify                       # VERIFIED ✔, 1/1 test passing
```

## License

Apache-2.0 — see [LICENSE](LICENSE).