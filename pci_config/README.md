# pci_config

**100% mathematically spec-verified** (`5/5 full_spec`, `0` axioms, `0` holes, `5/5` proof-level mutants killed = `100.0%`) PCI/PCIe configuration-space toolkit: ECAM address math, Type 0/1 64-byte header parser, 32-bit/64-bit BAR decoding, and a cycle-safe capability linked-list walk.

## Highlights

- **ECAM offset spec:** `ecam_offset` is proved equal to `ecam_offset_spec` (`bus * 2^20 + device * 2^15 + function * 2^12 + reg`) with a second `ensures` that any `Some` result satisfies `ValidEcamOffset` (`device < 32`, `function < 8`, `reg < 4096`, 4-byte aligned).
- **Tag-exact header parse:** `parse_header` is a two-sided `elim` on `header_tag_spec` — `BufferTooShort` (`< 64B`) and `DeviceNotPresent` (`vendor_id == 0xFFFF`) fire **iff** the spec tag says so; all fields byte-exact via `le16_spec` (incl. `header_type = cfg[14] % 128`, 4-byte-aligned `cap_ptr`).
- **Exact BAR decoding:** `decode_bar32` / `decode_bar64` are proved equal to `bar32_*_spec` / `bar64_*_spec` for kind (Io / Memory32 / Memory64), base, size (via size-probe masks), and prefetchable bit.
- **Cycle-safe capability walk:** `walk_capabilities` is proved equal to `walk_caps_list_spec`, bounded by `MaxPciCaps = 48`, with `CapabilityCycle` and `InvalidCapabilityOffset` detected exactly when the spec tag fires.

## Quick Start

```toml
[dependencies]
pci_config = "0.2.0"
```

```rust
use pci_config::{decode_bar32, ecam_offset, walk_capabilities, BarKind, PciHeader};

assert_eq!(ecam_offset(0, 31, 7, 0x10), Some((31 << 15) | (7 << 12) | 0x10));
assert_eq!(ecam_offset(0, 32, 0, 0), None); // device < 32 guard

let io_bar = decode_bar32(0xC001, 0xFFFF_FFE1);
assert_eq!(io_bar.kind, BarKind::Io);
assert_eq!(io_bar.base_addr, 0xC000);
assert_eq!(io_bar.size, 32);

// cfg = 256 bytes of config space read at `off`
let hdr: PciHeader = parse_header(&cfg).unwrap();
let caps = walk_capabilities(&cfg).unwrap(); // cycle-safe, ≤ 48 entries
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`5/5` public functions — **100% Fully Spec-Verified**, `maraca audit` PASSED ✓) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules (`maraca verify`) |
| Proof Mutation Testing | `5/5` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing (ECAM math, IO/64-bit BAR decode, MSI→PCIe cap walk) |

## Error taxonomy

`BufferTooShort`, `DeviceNotPresent`, `InvalidCapabilityOffset`, `CapabilityCycle`.

## Verify

```sh
maraca audit --mutate   # 5/5 mutants killed (100%), 5/5 full_spec, PASSED ✓
maraca verify           # 1/1 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](LICENSE).