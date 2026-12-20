# page_table

**100% mathematically spec-verified** (`21/21 full_spec`, `0` axioms, `0` holes, `24/24` proof-level mutants killed = `100.0%`) x86-64 four-level paging primitives: canonical VA checks, page-table index extraction, PTE bit packing, huge-page translation, and machine-checked **W^X (Write XOR Execute)** enforcement.

## Highlights

- **Exact Canonical VA Decomposition:** `is_canonical_va` proved iff `va < 2^47` or sign-extended upper half; `p4/p3/p2/p1_index` and `page_offset` proved as exact bit-field extractions; `compose_va` proved to be their exact inverse for valid indices.
- **Exact PTE Bit Packing:** `Pte::new_4k` / `new_2m` / `new_1g` are tag-exact constructors — `PhysicalAddressOutOfRange` (≥ 2^52) and `UnalignedPhysicalAddress` fire **iff** the spec tag says so, and `Ok` entries are bit-identical to `pte_raw_*_spec`.
- **Machine-Checked W^X:** `Pte::new_4k_wx` rejects a present + writable + executable page with `WriteExecuteViolation` **iff** the W^X spec fires; `is_wx_safe` and `phys_addr` (52-bit frame extraction) are proved exact.
- **Exact Translation:** `translate_4k` / `translate_2m` proved equal to their specs, preserving the low 12 / 21 bits of `va` respectively.

## Quick Start

```toml
[dependencies]
page_table = "0.2.0"
```

```rust
use page_table::{is_canonical_va, p4_index, page_offset, translate_4k, Error, FLAG_NO_EXECUTE, FLAG_PRESENT, FLAG_USER, FLAG_WRITABLE, Pte};

let va: u64 = 0xFFFF_8000_0000_0ABC;
assert!(is_canonical_va(va));
assert_eq!(p4_index(va), ((va >> 39) & 0x1ff) as usize);
assert_eq!(page_offset(va), 0xABC);

let pte = Pte::new_4k_wx(0x2000_0000, FLAG_PRESENT | FLAG_WRITABLE | FLAG_NO_EXECUTE).unwrap();
assert!(pte.is_wx_safe());
assert_eq!(Pte::new_4k_wx(0x2000_0000, FLAG_PRESENT | FLAG_WRITABLE), Err(Error::WriteExecuteViolation));
assert_eq!(translate_4k(pte, va), Some(0x2000_0ABC));
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`21/21` public functions + impl methods — **100% Fully Spec-Verified**, `maraca audit` PASSED ✓) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules (`maraca verify`) |
| Proof Mutation Testing | `24/24` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `2/2` passing (canonical/decompose roundtrip + W^X/translation) |

## Error taxonomy

`UnalignedPhysicalAddress`, `PhysicalAddressOutOfRange`, `WriteExecuteViolation`.

## Verify

```sh
maraca audit --mutate   # 24/24 mutants killed (100%), 21/21 full_spec, PASSED ✓
maraca verify           # 2/2 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](LICENSE).