# page_table

Formally verified x86-64 4-level paging (PML4 → PDPT → PD → PT): canonical virtual-address decomposition/composition, physical-address masks, huge-page translation, and machine-checked **W^X (Write XOR Execute)** page-table-entry enforcement.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` (including `Pte` constructors and every `Err` tag) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, `#[inline(always)]` hot path |

## Install

```sh
maraca add page_table
```

```toml
[dependencies]
page_table = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Flag constants: `FLAG_PRESENT/WRITABLE/USER/WRITE_THROUGH/NO_CACHE/ACCESSED/DIRTY/HUGE_PAGE/GLOBAL/NO_EXECUTE` (bit 63), `PHYS_ADDR_MASK = 0x000F_FFFF_FFFF_F000`.

| Function | Proven property |
|---|---|
| `is_canonical_va(va) -> bool` | true **iff** `va < 2⁴⁷` or `va ≥ 0xFFFF_8000_0000_0000` (sign-extended 48-bit canonical form) |
| `p4_index / p3_index / p2_index / p1_index(va) -> usize` | exact index extraction, each guaranteed in `0..512` (`ValidIndex`): e.g. `p4_index = (va / 2³⁹) % 512` |
| `page_offset(va) -> usize` | exact `va % 4096`, guaranteed `< 4096` |
| `compose_va(p4, p3, p2, p1, off) -> u64` | equals `compose_va_spec`: exact recombination with sign extension for `p4 ≥ 256`; result guaranteed canonical |
| `Pte::empty / new_4k / new_4k_wx / new_2m / new_1g(phys, flags) -> Result<Pte, Error>` | equals `pte_raw_4k_spec` / `pte_raw_huge_spec` bit packing; `Err(PhysicalAddressOutOfRange)` iff `phys ≥ 2⁵²`, `Err(UnalignedPhysicalAddress)` on misalignment (4K/2M/1G), and `new_4k_wx` additionally `Err(WriteExecuteViolation)` unless the W^X predicate holds |
| `Pte::is_present / is_writable / is_user / is_huge / is_no_execute / is_wx_safe() -> bool` | exact single-bit flag reads; `is_wx_safe` equals `is_wx_safe_spec`: a present+writable page must be non-executable (NX bit set) |
| `Pte::phys_addr() -> u64` | equals `phys_addr_spec`: `raw & PHYS_ADDR_MASK` (52-bit physical frame, 4K-aligned) |
| `translate_4k(pte, va) -> Option<u64>` | equals `translate_4k_spec`: `Some(phys + va % 4096)` iff present, `None` otherwise; result proven `< 2⁵²` with matching page offset |
| `translate_2m(pde, va) -> Option<u64>` | equals `translate_2m_spec`: `Some(phys + va % 2MiB)` iff present **and** huge (bit 7), `None` otherwise |

## Usage

```rust
use page_table::{
    is_canonical_va, page_offset, p4_index, translate_4k, Pte, FLAG_PRESENT, FLAG_USER,
    FLAG_WRITE_THROUGH,
};

assert!(is_canonical_va(0x0000_7FFF_FFFF_F000));
assert!(!is_canonical_va(0x0001_0000_0000_0000));

let va: u64 = 0x0000_2AAA_AAAA_A000;
assert_eq!(p4_index(va), ((va >> 39) & 0x1ff) as usize);
assert_eq!(page_offset(va), 0);

// W^X-enforced PTE: writable page must not be executable
let pte = Pte::new_4k_wx(0x10_0000, FLAG_PRESENT | FLAG_USER | FLAG_WRITE_THROUGH).unwrap();
assert!(pte.is_wx_safe());
assert_eq!(translate_4k(pte, va), Some(0x10_0000)); // phys frame + page offset
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```