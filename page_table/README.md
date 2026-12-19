# page_table

Formally verified x86-64 4-level page-table entry (PTE) encoding, canonical VA decomposition, and W^X enforcement.

```
maraca add page_table
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- Kernel memory management: building PML4 -> PDPT -> PD -> PT tables and huge-page mappings.
- Bootloaders: early identity mapping and kernel VA relocation.
- Hypervisors: stage-2 page tables, W^X-protected guest memory windows.
- Security hardening: machine-checked Write-XOR-Execute entry construction.

## Public API

| Item | Description |
| --- | --- |
| `FLAG_PRESENT` … `FLAG_NO_EXECUTE`, `PHYS_ADDR_MASK`, `FLAGS_MASK` | PTE flag & mask constants |
| `Error` | `UnalignedPhysicalAddress`, `PhysicalAddressOutOfRange`, `WriteExecuteViolation` |
| `Pte { pub raw: u64 }` | 64-bit PML4E / PDPTE / PDE / PTE wrapper |
| `Pte::empty`, `new_4k`, `new_4k_wx`, `new_2m`, `new_1g` | validated entry constructors |
| `Pte::is_present` / `is_writable` / `is_user` / `is_huge` / `is_no_execute` / `is_wx_safe` | flag queries |
| `Pte::phys_addr() -> u64` | extract 52-bit physical frame address |
| `is_canonical_va`, `p4_index`, `p3_index`, `p2_index`, `p1_index`, `page_offset` | VA decomposition |
| `compose_va(p4, p3, p2, p1, off) -> u64` | reconstruct canonical 48-bit VA |
| `translate_4k` / `translate_2m` | huge/4K leaf translation with offset preservation |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`ValidIndex`, `ValidPageOffset`, `PhysAligned4K`,
`PhysAligned2M`, `PhysAligned1G`, `WxSafeRaw`); every public function is verified:

- Index extractors ensure `result < 512` and exact `va / 2^k % 512` equivalence.
- `compose_va` ensures the result is canonical (low 47-bit or `0xFFFF_…` range).
- `new_4k` / `new_2m` / `new_1g` ensure `PhysAligned4K/2M/1G phys_addr` on `Ok`.
- `new_4k_wx` ensures both physical alignment *and* `WxSafeRaw` (no writable+executable page).
- `translate_4k` / `translate_2m` ensure offset preservation and `pa < 2^52`.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let rw = Pte::new_4k_wx(0x2000_0000, FLAG_PRESENT | FLAG_WRITABLE | FLAG_NO_EXECUTE).unwrap();
assert!(rw.is_wx_safe());
assert_eq!(translate_4k(rw, 0xFFFF_8000_0000_0ABC), Some(0x2000_0ABC));
assert_eq!(p4_index(0xFFFF_8880_1234_5678), 256);
```

## License

Apache-2.0. See [LICENSE](LICENSE).