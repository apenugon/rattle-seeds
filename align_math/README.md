# align_math

Formally verified kernel page, cache-line, and DMA address alignment and memory-range arithmetic — `align_up`, `align_down`, `is_aligned`, `page_count`, PFN conversion, interval overlap/containment, and PCIe DMA boundary-crossing checks.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function carries a machine-checked AnTT `requires`/`ensures` contract tied to the exact mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero panics |

## Install

```sh
maraca add align_math
```

```toml
[dependencies]
align_math = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `is_power_of_two(n) -> bool` | true iff `n > 0` and `n & (n - 1) == 0` (spec predicate `IsPow2`) |
| `is_aligned(addr, align) -> bool` | true iff `align > 0` and `addr % align == 0` (spec predicate `IsAligned`) |
| `align_down(addr, align) -> u64` | satisfies `AlignedDown`: result `≤ addr`, result `≡ 0 (mod align)`, `addr < result + align` (exact spec `addr - addr % align`) |
| `align_up(addr, align) -> Option<u64>` | satisfies `AlignedUp`: result `≥ addr`, aligned, `result < addr + align`; `None` exactly on `u64` overflow (exact spec `align_up_spec`) |
| `page_align_down(addr) -> u64` | `align_down` at `PAGE_SIZE_4K = 4096` |
| `page_align_up(addr) -> Option<u64>` | `align_up` at 4096 with overflow `None` |
| `page_count(len, page_size) -> Option<u64>` | equals `page_count_spec`: exact ceiling division `⌈len / page_size⌉` with overflow detection (`page_count(0, _) = Some(0)`) |
| `addr_to_pfn(addr) -> u64` | exact 4-KiB page frame number `addr / 4096` |
| `pfn_to_addr(pfn) -> Option<u64>` | equals `pfn_to_addr_spec`: `Some(pfn * 4096)`, `None` on overflow |
| `regions_overlap(a_start, a_len, b_start, b_len) -> bool` | true **iff** both lengths are `> 0` and the half-open intervals intersect (`a_start < b_end ∧ b_start < a_end`) over `ValidRange` (no wraparound) |
| `region_contains(outer_start, outer_len, inner_start, inner_len) -> bool` | true **iff** `outer_start ≤ inner_start ∧ inner_start + inner_len ≤ outer_start + outer_len` (half-open containment) |
| `dma_crosses_boundary(addr, len, boundary) -> bool` | true **iff** `len > 0` and `addr / boundary ≠ (addr + len − 1) / boundary` — exact PCIe DMA boundary-crossing predicate (`len == 0` never crosses) |

Page-size constants: `PAGE_SIZE_4K = 4096`, `PAGE_SIZE_2M`, `PAGE_SIZE_1G`.

## Usage

```rust
use align_math::{
    align_down, align_up, dma_crosses_boundary, is_aligned, page_count, regions_overlap,
};

assert_eq!(align_down(0x1234, 4096), 0x1000);
assert_eq!(align_up(0x1234, 4096), Some(0x2000));
assert_eq!(align_up(u64::MAX, 4096), None);
assert!(is_aligned(0x4000, 4096));

assert_eq!(page_count(4097, 4096), Some(2)); // exact ceiling division

assert!(regions_overlap(0x1000, 0x2000, 0x2000, 0x1000));
assert!(!regions_overlap(0x1000, 0x1000, 0x2000, 0x1000));
assert!(dma_crosses_boundary(0x1800, 4096, 4096));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```