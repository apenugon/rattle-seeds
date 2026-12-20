# align_math

Formally verified kernel page, cache-line, and DMA address alignment and memory-range arithmetic: `align_up`, `align_down`, `is_aligned`, `page_count`, PFN conversion, interval overlap/containment, and PCIe DMA boundary-crossing checks. Every function `#[total]`, zero panics.

| | |
|---|---|
| Verification | **100% spec-verified** — every public function carries machine-checked AnTT `requires`/`ensures` contract tied to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add align_math
```

```toml
[dependencies]
align_math = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Power-of-two fast paths for alignment; `None` on `u64` overflow; `ValidRange` guards region math; `dma_crosses_boundary` detects hardware boundary crossing.

| Function | Proven property |
|---|---|
| `is_power_of_two(n) -> bool` | biconditional: `true` iff `IsPow2 n` (non-zero power of two) |
| `is_aligned(addr, align) -> bool` | biconditional: `true` iff `IsAligned addr align` |
| `align_down(addr, align) -> u64` | equals `align_down_spec`; `AlignedDown` property: result aligned, `≤ addr`, `addr < result + align` |
| `align_up(addr, align) -> Option<u64>` | equals `align_up_spec`; `AlignedUp` property; `None` exactly on `u64` overflow |
| `page_align_down(addr) -> u64` | equals `align_down_spec addr 4096` |
| `page_align_up(addr) -> Option<u64>` | equals `align_up_spec addr 4096`; `None` on overflow |
| `page_count(len, page_size) -> Option<u64>` | equals `page_count_spec`: ceiling division `⌈len / page_size⌉`, overflow-safe |
| `addr_to_pfn(addr) -> u64` | exact 4-KiB page frame number: `addr / 4096` |
| `pfn_to_addr(pfn) -> Option<u64>` | equals `pfn_to_addr_spec`: `Some(pfn * 4096)`, `None` on overflow |
| `regions_overlap(a_start, a_len, b_start, b_len) -> bool` | biconditional: half-open intervals intersect over `ValidRange` |
| `region_contains(outer, outer_len, inner, inner_len) -> bool` | biconditional: half-open containment over `ValidRange` |
| `dma_crosses_boundary(addr, len, boundary) -> bool` | biconditional: `len > 0` and `addr / boundary ≠ (addr + len − 1) / boundary` |

## Usage

```rust
use align_math::{align_down, align_up, dma_crosses_boundary, is_aligned, page_count,
                 regions_overlap, region_contains, addr_to_pfn, pfn_to_addr};

assert_eq!(align_down(0x1234, 4096), 0x1000);
assert_eq!(align_up(0x1234, 4096), Some(0x2000));
assert_eq!(align_up(u64::MAX, 4096), None);
assert!(is_aligned(0x4000, 4096));

assert_eq!(page_count(4097, 4096), Some(2)); // exact ceiling division

assert_eq!(addr_to_pfn(0x1234_5678), 0x12345);
assert_eq!(pfn_to_addr(0x12345), Some(0x1234_5000));

assert!(regions_overlap(0x1000, 0x2000, 0x2000, 0x1000));
assert!(!regions_overlap(0x1000, 0x1000, 0x2000, 0x1000));
assert!(region_contains(0x1000, 0x4000, 0x2000, 0x1000));
assert!(dma_crosses_boundary(0x1800, 4096, 4096));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```