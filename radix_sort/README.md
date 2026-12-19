# radix_sort ★ Fully Functionally Verified

Formally verified 11-bit fused radix sort for `u32`, `u64`, and `i64` slices, plus binary search, proving sortedness and element preservation.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add radix_sort
```

## Exported Public Functions

| Function | Contract |
|----------|----------|| `is_sorted_u32(data: &[u32]) -> bool` | Check if `u32` slice is sorted non-decreasing. Proof: `true` iff every adjacent pair satisfies `data[i] <= data[i+1]`. |
| `is_sorted_u64(data: &[u64]) -> bool` | Check if `u64` slice is sorted. Proof: same as above for `u64`. |
| `is_sorted_i64(data: &[i64]) -> bool` | Check if `i64` slice is sorted. Proof: same for signed integers. |
| `binary_search_u64(data: &[u64], target: u64) -> Option<usize>` | Binary search in sorted slice. Proof: `Some(i)` implies `data[i] == target` and slice is sorted. |
| `sort_u32(data: &mut [u32])` | In-place radix sort. Proof: result is sorted, length unchanged, all elements preserved (permutation). |
| `sort_u64(data: &mut [u64])` | In-place radix sort for `u64`. Proof: sorted result, elements preserved. |
| `sort_i64(data: &mut [i64])` | In-place radix sort for `i64`. Proof: sorted result, sign handling correct. |

## Performance Design

- **11-bit fused radix**: processes 11 bits (2048 buckets) per pass, reducing passes from 32 (LSD on u32) to 3, or 64 (LSD on u64) to 6.
- **Counting sort**: O(n + k) per pass with k = 2048 buckets; cache-friendly for typical workloads.
- **Branchless digit extraction**: `(x >> shift) & 0x7FF` extracts 11-bit digit without conditional logic.
- **Element preservation**: multiset of input/output elements proven identical (no data loss).

📖 [Full API reference](https://maraca.dev/seeds/radix_sort)

## License

Apache-2.0