# pci_config

Formally verified PCI / PCIe Enhanced Configuration Access Mechanism (ECAM) address math, configuration header parsing, 32-bit/64-bit BAR decoding, and cycle-safe PCI capability linked-list traversal.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function's result (including every `Err` case) is proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, bounded capability walk (≤ 48 entries, cycle-detected) |

## Install

```sh
maraca add pci_config
```

```toml
[dependencies]
pci_config = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `ecam_offset(bus, device, function, reg_offset) -> Option<usize>` | equals `ecam_offset_spec`: `bus·2²⁰ + device·2¹⁵ + function·2¹² + reg_offset`; `None` unless `device < 32`, `function < 8`, `reg_offset < 4096`, `reg_offset % 4 == 0` |
| `parse_header(cfg: &[u8]) -> Result<PciHeader, Error>` | exact little-endian (`le16_spec`) field decoding of vendor/device/command/status/revision/prog-if/subclass/class/… ; `Err(BufferTooShort)` iff `cfg.len() < 64`, `Err(DeviceNotPresent)` iff `vendor_id == 0xffff`, and no other error on the `Ok` path |
| `decode_bar32(raw, size_mask) -> BarInfo` | exact `bar32_is_io_spec` / `bar32_base_spec` / `bar32_size_spec` / `bar32_prefetch_spec`: I/O vs MMIO discrimination, base masking (4-byte for I/O, 16-byte for MMIO), size from `2³² − mask`, prefetchable bit for MMIO |
| `decode_bar64(raw_lo, raw_hi, mask_lo, mask_hi) -> BarInfo` | exact `bar64_base_spec` / `bar64_size_spec` / `bar64_prefetch_spec`: 64-bit base `raw_hi·2³² + (raw_lo − raw_lo % 16)`, size `2⁶⁴ − masked`, prefetchable bit |
| `walk_capabilities(cfg: &[u8]) -> Result<Vec<PciCap>, Error>` | equals `walk_caps_list_spec` element-for-element (packed `id·2¹⁶ + offset·2⁸ + next`); length ≤ 48; cycle-safe via visited-bit tracking — `Err(CapabilityCycle)` on revisits, `Err(InvalidCapabilityOffset)` for offsets `< 64` or `> 252`, `Err(BufferTooShort)` when the buffer ends mid-list |

## Usage

```rust
use pci_config::{decode_bar32, decode_bar64, ecam_offset, parse_header, walk_capabilities, BarKind};

// ECAM: bus 0, device 31, function 7, register 0x10
assert_eq!(ecam_offset(0, 31, 7, 0x10), Some((31 << 15) | (7 << 12) | 0x10));
assert_eq!(ecam_offset(0, 32, 0, 0), None); // device must be < 32

// BAR decoding
let io = decode_bar32(0xC001, 0xFFFF_FFE1);
assert_eq!(io.kind, BarKind::Io);
assert_eq!(io.base_addr, 0xC000);
assert_eq!(io.size, 32);

let bar = decode_bar64(0xFE00_0004, 0x0000_0001, 0xFFE0_0000, 0xFFFF_FFFF);
assert_eq!(bar.base_addr, 0x0000_0001_FE00_0000);
assert_eq!(bar.size, 0x20_0000); // 2 MiB MMIO BAR

// Capability walk is cycle-safe: MSI (0x05) at 0x40 chains to PCIe (0x10) at 0x60
let mut cfg = [0u8; 256];
cfg[0..2].copy_from_slice(&0x8086u16.to_le_bytes()); // Intel vendor id
cfg[6] = 0x10;      // Capabilities List bit
cfg[52] = 0x40;     // first capability at offset 0x40
cfg[0x40] = 0x05; cfg[0x41] = 0x60; // MSI -> next at 0x60
cfg[0x60] = 0x10; cfg[0x61] = 0x00; // PCIe -> end

let hdr = parse_header(&cfg).unwrap();
assert_eq!(hdr.vendor_id, 0x8086);
let caps = walk_capabilities(&cfg).unwrap();
assert_eq!(caps[0].id, 0x05);
assert_eq!(caps[1].id, 0x10);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```