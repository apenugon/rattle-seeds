# bitset

Formally verified (`16/16 full_spec`) AVX2 `u64x4` SIMD dense bitset (`fixedbitset` equivalent) with 2x-unrolled 256-bit SIMD set algebra (`union_with`, `intersect_with`, `difference_with`), 4-way unrolled hardware `POPCNT` (`count_ones`), and hardware `TZCNT` scanning (`first_set`, `next_set`).

| | |
|---|---|
| Verification | **16/16 `full_spec`** (`[policy] level = "full_spec"`) — 100% exact value-level specs |
| Mutation testing | **17/17 mutants killed (100.0%)** via `maraca audit --mutate` |
| Axioms / proof holes | **0 / 0** (1/1 test suite passed) |
| Runtime | zero `unsafe`, zero dependencies; AVX2 `u64x4` SIMD, 4-way `POPCNT`, hardware `TZCNT` |

## Install

```sh
maraca add bitset
```

```toml
[dependencies]
bitset = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Every public method on `BitSet` is `#[total]` and proved equal to its exact mathematical specification in `specs/Lib.antt`:

| Method | Proven property |
|---|---|
| `BitSet::new(num_bits: usize) -> BitSet` | `result.num_bits ≡ num_bits`, `result.bits ≡ replicate (WordsForBits num_bits) 0` |
| `len(&self) -> usize` / `word_len(&self) -> usize` | `result ≡ self.num_bits` / `result ≡ length self.bits` |
| `is_empty(&self) -> bool` | `result ≡ eqb self.num_bits 0` |
| `set(&mut self, bit)` / `clear(&mut self, bit)` / `toggle(&mut self, bit)` | exact `bit_set_spec` / `bit_clear_spec` / `bit_toggle_spec` (`1 << (bit % 64)` mask) |
| `test(&self, bit: usize) -> bool` | `result ≡ bit_test_spec self.bits self.num_bits bit` |
| `clear_all(&mut self)` | `self.new.bits ≡ replicate (length self.old.bits) 0` |
| `copy_from(&mut self, other: &BitSet)` | `self.new.bits ≡ copy_from_spec self.old.bits other.bits` |
| `count_ones(&self) -> usize` | `result ≡ count_ones_spec self.bits` (4-way unrolled `POPCNT`) |
| `union_with(&mut self, other: &BitSet)` | `self.new.bits ≡ union_spec self.old.bits other.bits` (AVX2 `u64x4` SIMD) |
| `intersect_with(&mut self, other: &BitSet)` | `self.new.bits ≡ intersect_spec self.old.bits other.bits` (AVX2 `u64x4` SIMD) |
| `difference_with(&mut self, other: &BitSet)` | `self.new.bits ≡ difference_spec self.old.bits other.bits` (AVX2 `u64x4` SIMD) |
| `first_set(&self) -> Option<usize>` | `result ≡ first_set_spec self.bits` (hardware `TZCNT`) |
| `next_set(&self, from: usize) -> Option<usize>` | `result ≡ next_set_spec self.bits from` + `Some idx → from ≤ idx < BitCapacity` |

## Usage

```rust
use bitset::BitSet;

let mut a = BitSet::new(512);
let mut b = BitSet::new(512);
a.set(0); a.set(64); a.set(300);
b.set(64); b.set(200);

a.union_with(&b);
assert_eq!(a.count_ones(), 4);
assert_eq!(a.first_set(), Some(0));
assert_eq!(a.next_set(65), Some(200));
```

## Verify

```sh
maraca verify                      # 16/16 full_spec, 0 axioms, 0 holes, AVX2 SIMD + POPCNT + TZCNT
maraca audit --mutate              # 17/17 mutants killed (100.0%)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
