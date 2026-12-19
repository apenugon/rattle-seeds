# align_math

Formally verified kernel page, cache-line, and DMA address alignment & memory-region math.

```
maraca add align_math
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- Kernel page managers: page-size rounding, `page_count`, PFN <-> address conversion.
- Bootloaders: mapping memory regions, verifying kernel image alignment.
- DMA drivers: PCIe boundary-crossing checks for bus-master buffers.
- Hypervisors: MMIO/region overlap & containment when carving guest physical memory.

## Public API

| Item | Description |
| --- | --- |
| `PAGE_SIZE_4K`, `PAGE_SIZE_2M`, `PAGE_SIZE_1G` | `u64` page-size constants |
| `is_power_of_two(n) -> bool` | non-zero power-of-two test |
| `is_aligned(addr, align) -> bool` | divisibility test (pow2 fast path) |
| `align_down(addr, align) -> u64` | round down to multiple of `align` |
| `align_up(addr, align) -> Option<u64>` | round up, `None` on `u64` overflow |
| `page_align_down` / `page_align_up` | 4 KiB boundary rounding |
| `page_count(len, page_size) -> Option<u64>` | minimal page count, overflow-safe |
| `addr_to_pfn(addr) -> u64` / `pfn_to_addr(pfn) -> Option<u64>` | 4 KiB PFN conversion |
| `regions_overlap(...)` / `region_contains(...)` | half-open interval overlap / containment |
| `dma_crosses_boundary(addr, len, boundary) -> bool` | DMA boundary-crossing check |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`IsPow2`, `IsAligned`, `AlignedDown`,
`AlignedUp`, `ValidRange`); every public function carries machine-checked
`requires`/`ensures` contracts:

- `align_down` ensures `AlignedDown addr align result` (nearest lower multiple).
- `align_up` ensures `AlignedUp addr align r` for the returned `Some r`.
- `page_count` ensures `len ≤ n * page_size ∧ n * page_size < len + page_size` (minimal).
- `regions_overlap` / `region_contains` ensures exact interval semantics under `ValidRange`.
- `dma_crosses_boundary` ensures exact boundary-crossing equivalence.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let frame = align_down(0x1234_5678, 4096);          // 0x1234_5000
assert_eq!(page_count(4097, 4096), Some(2));
assert!(dma_crosses_boundary(0x1800, 4096, 4096)); // needs splitting
```

## License

Apache-2.0. See [LICENSE](LICENSE).