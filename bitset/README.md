# bitset

Formally verified AVX2 `u64x4` SIMD dense bitset (fixedbitset equivalent), proved with shape-and-bounds contracts on 16 public functions: capacity, length, and field-preservation invariants pinned for every operation.

| | |
|---|---|
| Verification | **3/16 `full_spec`** — 3 functions reach full spec; remaining 13 carry `bounds_only` (shape & field-preservation) contracts |
| Policy | `used_functional` |
| Axioms / proof holes | **0 / 0** |
| Design | AVX2 `u64x4` SIMD, 2×-unrolled bulk bitwise algebra; 4-way unrolled hardware `POPCNT`; `TZCNT` bit search; zero `unsafe` |
| Runtime | zero `unsafe`; zero heap after construction; fixed-capacity allocation `ceil(num_bits/64)` words |

## Install

```sh
maraca add bitset
```

```toml
[dependencies]
bitset = "0.1.1"
```

## Proven API (`specs/Lib.antt`)

All 16 public functions carry AnTT contracts. Full spec proofs are pinned for the 3 functions where the contract fully specifies behaviour. The other 13 are proved with **bounds & shape** invariants: capacity preservation (`length self.bits` invariant), field invariants (`num_bits` unchanged), and pre/post conditions on every operation.

| Function | Proven property |
|---|---|
| `BitSet::new(num_bits: usize) -> BitSet` | `num_bits ≤ 1e9`; `result.num_bits ≡ num_bits`; `length result.bits ≡ WordsForBits num_bits` (full spec) |
| `BitSet::len(&self) -> usize` | `result ≡ self.num_bits` (full spec) |
| `BitSet::word_len(&self) -> usize` | `result ≡ length self.bits` (full spec) |
| `BitSet::is_empty(&self) -> bool` | `result ≡ true → num_bits ≡ 0` |
| `BitSet::set` / `clear` / `toggle` | length & `num_bits` preserved; single-word mask applied when `bit < num_bits` |
| `BitSet::test(&self, bit) -> bool` | `num_bits ≤ bit → result ≡ false` (out-of-range always false) |
| `BitSet::clear_all` / `copy_from` | length & `num_bits` preserved; words zeroed / copied up to `min(len)` |
| `BitSet::count_ones(&self) -> usize` | `length self.bits ≤ 1e8`; `result ≤ BitCapacity(length self.bits)` (4-way unrolled POPCNT) |
| `BitSet::union_with` / `intersect_with` / `difference_with` | length & `num_bits` preserved; AVX2 2×-unrolled `u64x4` SIMD set algebra |
| `BitSet::first_set(&self) -> Option<usize>` | `length self.bits ≤ 1e8`; `Some(i) ⇒ i < BitCapacity(length self.bits)` (TZCNT) |
| `BitSet::next_set(&self, from) -> Option<usize>` | `length self.bits ≤ 1e8`; `Some(i) ⇒ from ≤ i < BitCapacity(length self.bits)` |

## Usage

```rust
use bitset::BitSet;

let mut a = BitSet::new(512);
a.set(0); a.set(63); a.set(64); a.set(300); a.set(511);

assert!(a.test(300));
assert!(!a.test(999));          // out-of-range always false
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
maraca audit                        # 3/16 full_spec, 0 axioms, 0 proof holes (policy: used_functional)
maraca shake --mutate               # proof-level mutation kill rate
```

📖 [Full API reference](https://maraca.dev/seeds/bitset) · Apache-2.0
