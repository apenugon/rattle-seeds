# pci_config

**100% mathematically spec-verified** (`5/5 full_spec`) PCI/PCIe configuration-space toolkit: ECAM address math, Type 0/1 64-byte header parser, 32-bit/64-bit BAR decoding, and a cycle-safe capability linked-list walk — all proved against value-level specs in `specs/Lib.antt`.

## Highlights

- **ECAM offset spec:** `ecam_offset` is proved equal to `ecam_offset_spec` (`bus * 2^20 + device * 2^15 + function * 2^12 + reg`) with a second `ensures` that any `Some` result satisfies `ValidEcamOffset` (`device < 32`, `function < 8`, `reg < 4096`, 4-byte aligned).
- **Tag-exact header parse:** `parse_header` is a two-sided `elim` on `header_tag_spec` — `BufferTooShort` (<64B) and `DeviceNotPresent` (`vendor_id == 0xFFFF`) **iff** the spec tag says so; all fields byte-exact via `le16_spec`.
- **Exact BAR decoding:** `decode_bar32`/`decode_bar64` are proved equal to `bar32_*_spec`/`bar64_*_spec` for kind (Io / Memory32 / Memory64), base, size (via size-probe masks), and prefetchable bit.
- **Cycle-safe capability walk:** `walk_capabilities` is proved equal to `walk_caps_list_spec`, bounded by `MaxPciCaps = 48`, with `CapabilityCycle` and `InvalidCapabilityOffset` detected exactly when the spec tag fires.

## Install

```sh
maraca add pci_config
```

```toml
[dependencies]
pci_config = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `ecam_offset(bus, device, function, reg) -> Option<usize>` | equals `ecam_offset_spec`; `Some` implies `ValidEcamOffset` |
| `parse_header(cfg) -> Result<PciHeader, Error>` | tag-exact `BufferTooShort` (<256B cfg read) / `DeviceNotPresent` (`vendor_id == 0xFFFF`); `vendor_id`, `device_id`, `command`, `status`, class fields, `header_type`, `cap_ptr`, `irq_line` byte-exact |
| `decode_bar32(raw, size_mask) -> BarInfo` | equals `bar32_is_io/base/size/prefetch_spec`: exact kind, base, size, prefetchable |
| `decode_bar64(raw_lo, raw_hi, mask_lo, mask_hi) -> BarInfo` | equals `bar64_base/size/prefetch_spec`; kind always `Memory64` |
| `walk_capabilities(cfg) -> Result<Vec<PciCap>, Error>` | exactly `walk_caps_list_spec` entries, `length <= 48`; tag-exact `BufferTooShort` (<256B), `InvalidCapabilityOffset`, `CapabilityCycle` |

## Error taxonomy

`BufferTooShort`, `DeviceNotPresent`, `InvalidCapabilityOffset`, `CapabilityCycle`.

## Usage

```rust
use pci_config::{decode_bar32, ecam_offset, parse_header, walk_capabilities};

let off = ecam_offset(0, 0x1f, 0, 0x10).unwrap(); // ECAM address for BDF 00:1f.0
let cfg = read_config_dword_range(off);           // 256+ bytes of config space

let hdr = parse_header(&cfg).unwrap();
assert_ne!(hdr.vendor_id, 0xFFFF);

assert_eq!(decode_bar32(0x1000, 0xFFFF_FFF0).kind, pci_config::BarKind::Memory32);

let caps = walk_capabilities(&cfg).unwrap();      // cycle-safe, <= 48 entries
```

## Verify

```sh
maraca audit    # 5/5 full_spec — Fully Spec-Verified, PASSED
```

## License

Apache-2.0 — see [LICENSE](LICENSE).