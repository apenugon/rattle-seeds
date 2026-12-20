# align_math

Formally verified kernel page, cache-line, and DMA address alignment and memory-range arithmetic: `align_up`/`align_down`, `is_aligned`, `page_count`, PFN conversion, half-open interval overlap/containment, and PCIe DMA boundary-crossing checks. Every function `#[total]`, zero panics, zero `unsafe`.

| | |
|---|---|
| Version | `0.2.0` |
| Verification | **12/12 `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` with machine-checked `requires`/`ensures` contracts (`maraca audit`, PASSED ✓) |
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

Overflow-safe everywhere: `align_up`/`page_count`/`pfn_to_addr` return `None` on `u64` overflow. Non-power-of-two alignments take a proved modulo path.

| Function | Proven property |
|---|---|
| `is_power_of_two(n) -> bool` | exact biconditional `n > 0 && n & (n-1) == 0` (`IsPow2`) |
| `is_aligned(addr, align) -> bool` | exact biconditional: `addr % align == 0` (`IsAligned`, requires `0 < align`) |
| `align_down(addr, align) -> u64` | equals `align_down_spec`: largest multiple `≤ addr`, proved `AlignedDown` |
| `align_up(addr, align) -> Option<u64>` | equals `align_up_spec`: smallest multiple `≥ addr` or `None` on overflow, proved `AlignedUp` |
| `page_align_down(addr) -> u64` | equals `align_down_spec addr 4096` |
| `page_align_up(addr) -> Option<u64>` | equals `align_up_spec addr 4096` |
| `page_count(len, page_size) -> Option<u64>` | equals `page_count_spec`: minimal pages `n` with `len ≤ n·page_size < (len+1)·page_size` |
| `addr_to_pfn(addr) -> u64` | equals `addr / 4096` (4 KiB PFN conversion) |
| `pfn_to_addr(pfn) -> Option<u64>` | equals `pfn_to_addr_spec`: `Some(pfn * 4096)` or overflow `None`; result 4 KiB-aligned |
| `regions_overlap(a_start, a_len, b_start, b_len) -> bool` | exact biconditional half-open intersection test, overflow-safe `ValidRange` inputs |
| `region_contains(outer_start, outer_len, inner_start, inner_len) -> bool` | exact biconditional containment `outer ≤ inner ∧ inner_end ≤ outer_end` |
| `dma_crosses_boundary(addr, len, boundary) -> bool` | exact biconditional: first/last byte in different boundary blocks (PCIe DMA checks) |

## Usage

In-crate `#[test]` vectors:

```rust
use align_math::*;

assert_eq!(align_down(0x1234, 4096), 0x1000);
assert_eq!(align_up(0x1234, 4096), Some(0x2000));
assert_eq!(align_up(0x2000, 4096), Some(0x2000));  // already aligned
assert_eq!(align_up(u64::MAX, 4096), None);         // overflow-safe

assert_eq!(page_count(0, 4096), Some(0));
assert_eq!(page_count(4097, 4096), Some(2));
assert_eq!(addr_to_pfn(0x1234_5678), 0x12345);
assert_eq!(pfn_to_addr(0x12345), Some(0x1234_5000));

assert!(regions_overlap(0x1000, 0x2000, 0x2000, 0x1000));
assert!(!regions_overlap(0x1000, 0x1000, 0x2000, 0x1000)); // half-open: touching ≠ overlap
assert!(region_contains(0x1000, 0x4000, 0x2000, 0x1000));
assert!(dma_crosses_boundary(0x1800, 4096, 4096));
```

## Verify

```sh
maraca audit                    # 12/12 full_spec, PASSED ✓
```