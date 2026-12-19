# bitset ★ Fully Functionally Verified

Formally verified bitset with `u64` word-level operations, proving capacity bounds, bit position validity, and set operation correctness.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add bitset
```

## Exported Public Functions & Methods

| Function | Contract |
|----------|----------|
| `BitSet::new(num_bits: usize) -> BitSet` | Allocate bitset for `num_bits`. Proof: word count = `ceil(num_bits / 64)`, capacity = `num_bits` rounded up. |
| `BitSet::len(&self) -> usize` | Return configured bit count. Proof: equals constructor argument. |
| `BitSet::word_len(&self) -> usize` | Return word count. Proof: equals `ceil(len / 64)`. |
| `BitSet::is_empty(&self) -> bool` | Check if zero words allocated. Proof: `true` iff `len == 0`. |
| `BitSet::set(&mut self, bit: usize)` | Set bit at position. Proof: position < capacity, bit now set. |
| `BitSet::clear(&mut self, bit: usize)` | Clear bit. Proof: position < capacity, bit now clear. |
| `BitSet::toggle(&mut self, bit: usize)` | Flip bit. Proof: position < capacity, bit flipped. |
| `BitSet::test(&self, bit: usize) -> bool` | Query bit. Proof: position < capacity, result correct. |
| `BitSet::clear_all(&mut self)` | Zero all words. Proof: all bits clear, length unchanged. |
| `BitSet::copy_from(&mut self, other: &BitSet)` | Copy from other. Proof: result equals other's bits. |
| `BitSet::count_ones(&self) -> usize` | Count set bits. Proof: result ≤ len. |
| `BitSet::union_with(&mut self, other: &BitSet)` | Bitwise OR. Proof: result bit set iff either operand bit set. |
| `BitSet::intersect_with(&mut self, other: &BitSet)` | Bitwise AND. Proof: result bit set iff both bits set. |
| `BitSet::difference_with(&mut self, other: &BitSet)` | Bitwise AND NOT. Proof: result bit set iff self set and other clear. |
| `BitSet::first_set(&self) -> Option<usize>` | Find first set bit. Proof: `Some(i)` implies bit i set, i < len. |
| `BitSet::next_set(&self, from: usize) -> Option<usize>` | Find next set bit ≥ from. Proof: `Some(i)` implies i ≥ from, bit i set. |

## Performance Design

- **Word-level `u64` operations**: single 64-bit word handles 64 bits; set/clear/toggle are O(1).
- **Word-parallel set operations**: `union_with`, `intersect_with`, `difference_with` operate word-by-word with minimal overhead.
- **Efficient bit search**: `first_set` and `next_set` use `TRAILING_ZEROS` or linear scan within word blocks.
- **Zero bounds checks**: all bit indexing proven via AnTT (`bit < capacity` checked in contract).

📖 [Full API reference](https://maraca.dev/seeds/bitset)

## License

Apache-2.0