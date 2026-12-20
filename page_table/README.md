# page_table

Formally verified x86-64 four-level paging primitives: canonical VA checks, page-table index extraction, PTE bit packing, huge-page translation, and machine-checked W^X enforcement.

| | |
|---|---|
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **21/21 `full_spec`** — every public function proved against `specs/Lib.antt` |
| Axioms / holes | **0 / 0** |
| Runtime | zero dependencies, zero `unsafe`, hot-path `#[inline(always)]` |

## Install

```sh
maraca add page_table
```

```toml
[dependencies]
page_table = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

The spec pins canonical 48-bit virtual-address composition, 4K/2M/1G physical-address alignment, PTE raw bit packing, W^X safety, physical-frame extraction, and 4K/2M translation.

| Function | Proven property |
|---|---|
| `is_canonical_va(va) -> bool` | exact iff `va < 2^47` or sign-extended upper-half VA |
| `p4_index`, `p3_index`, `p2_index`, `p1_index` | exact table-index extraction, each in `0..512` |
| `page_offset(va) -> usize` | exact `va % 4096`, guaranteed `< 4096` |
| `compose_va(...)` | exact canonical VA recombination from indices and offset |
| `Pte::empty()` | raw `0`, present-safe W^X entry |
| `Pte::new_4k`, `new_4k_wx`, `new_2m`, `new_1g` | exact bit packing plus alignment, range, and W^X error tags |
| `Pte::is_present/is_writable/is_user/is_huge/is_no_execute` | exact individual flag reads |
| `Pte::is_wx_safe() -> bool` | exact `is_wx_safe_spec`: writable present page must be NX |
| `Pte::phys_addr() -> u64` | exact 52-bit physical frame extraction |
| `translate_4k(pte, va)` | exact present-check translation preserving low 12 bits |
| `translate_2m(pde, va)` | exact present + huge translation preserving low 21 bits |

## Usage

```rust
use page_table::{is_canonical_va, page_offset, p4_index, translate_4k, Pte, FLAG_PRESENT, FLAG_USER, FLAG_WRITE_THROUGH};

let va: u64 = 0x0000_2AAA_AAAA_A000;
assert!(is_canonical_va(va));
assert_eq!(p4_index(va), ((va >> 39) & 0x1ff) as usize);
assert_eq!(page_offset(va), 0);

let pte = Pte::new_4k_wx(0x10_0000, FLAG_PRESENT | FLAG_USER | FLAG_WRITE_THROUGH).unwrap();
assert!(pte.is_wx_safe());
assert_eq!(translate_4k(pte, va), Some(0x10_0000));
```

## Verify

```sh
maraca audit
```