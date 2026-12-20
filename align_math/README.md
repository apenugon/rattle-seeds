# align_math

Formally verified kernel page, cache-line, and DMA address alignment plus memory-region arithmetic: alignment predicates, overflow-checked rounding, PFN conversion, interval overlap/containment, and PCIe DMA boundary-crossing checks. Zero dependencies, zero `unsafe`, every function `#[total]`.

| | |
|---|---|
| Version | `0.2.0` |
| Verification | **12/12 `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (17/17, `maraca audit --mutate`) |
| Tests | 2/2 passing (`maraca verify`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Highlights

- **Value-level specs, both directions:** predicates like `is_aligned`, `is_power_of_two`, and `regions_overlap` are proved as exact equivalences (`result ≡ true ↔ ...`) against mathematical definitions (`IsAligned`, `IsPow2`, `ValidRange`) in `specs/Lib.antt`.
- **Overflow discipline:** `align_up`, `page_align_up`, `page_count`, and `pfn_to_addr` return `Option` and are proved equal to `align_up_spec` / `page_count_spec` / `pfn_to_addr_spec` — `None` exactly on `u64` overflow.
- **Power-of-two fast path:** alignment rounding uses mask arithmetic (`addr & (align - 1)`) when `align` is a power of two, modulo otherwise — both proved equal to the same spec.
- **4 KiB page constants:** `page_align_down`/`page_align_up`/`addr_to_pfn`/`pfn_to_addr` are proved against the 4096-byte page definitions (`addr / 4096`, `pfn * 4096`).

## Install

```sh
maraca add align_math
```

```toml
[dependencies]
align_math = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `is_power_of_two(n) -> bool` | `result ≡ true ↔ IsPow2 n` (`n != 0 && n & (n-1) == 0`) |
| `is_aligned(addr, align) -> bool` | `requires 0 < align`; `result ≡ true ↔ IsAligned addr align` |
| `align_down(addr, align) -> u64` | equals `align_down_spec` (`addr - addr % align`); result `AlignedDown` |
| `align_up(addr, align) -> Option<u64>` | equals `align_up_spec`; `Some r` implies `AlignedUp`; `None` on overflow |
| `page_align_down(addr) -> u64` | equals `align_down_spec addr 4096`; 4 KiB-aligned result |
| `page_align_up(addr) -> Option<u64>` | equals `align_up_spec addr 4096`; `None` on overflow |
| `page_count(len, page_size) -> Option<u64>` | equals `page_count_spec`; `Some n` satisfies `len <= n * page_size < len + page_size` |
| `addr_to_pfn(addr) -> u64` | equals `addr / 4096` |
| `pfn_to_addr(pfn) -> Option<u64>` | equals `pfn_to_addr_spec`; `Some a` implies `a == pfn * 4096` and 4 KiB-aligned |
| `regions_overlap(a, b) -> bool` | `result ≡ true ↔` half-open intervals intersect (overflow-safe `ValidRange` requires) |
| `region_contains(outer, inner) -> bool` | `result ≡ true ↔` full containment (overflow-safe) |
| `dma_crosses_boundary(addr, len, boundary) -> bool` | `result ≡ true ↔` `addr / boundary != (addr + len - 1) / boundary` |

## Usage

```rust
use align_math::{align_up, page_count, regions_overlap, dma_crosses_boundary};

assert_eq!(align_up(0x1234, 4096), Some(0x2000));
assert_eq!(page_count(5000, 4096), Some(2));       // rounds up, overflow-checked

// Half-open interval intersection, overflow-safe
assert!(regions_overlap(0x1000, 0x2000, 0x2FFF, 0x10));
assert!(!regions_overlap(0x1000, 0x1000, 0x2000, 0x1000));

// PCIe DMA: does [addr, addr+len) straddle a 4 KiB boundary?
assert!(dma_crosses_boundary(0xFFE, 0x40, 4096));
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (17/17)
maraca audit                        # 12/12 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 2/2 test passing
```

## License

Apache-2.0 — see [LICENSE](LICENSE).