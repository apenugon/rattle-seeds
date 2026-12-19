# pci_config

Formally verified PCI/PCIe ECAM config-space offset math, Type 0/1 header parser, BAR32/64 decoder, and cycle-safe capability walker.

```
maraca add pci_config
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- PCI/PCIe bus enumeration in kernels and bootloaders via MMIO ECAM windows.
- Device drivers: decoding BARs to size & map MMIO/IO regions.
- Hypervisors: guest device passthrough and capability validation (MSI, PCIe caps).
- Firmware handoff: verifying config-space layout before driver probe.

## Public API

| Item | Description |
| --- | --- |
| `Error` | `BufferTooShort`, `DeviceNotPresent`, `InvalidCapabilityOffset`, `CapabilityCycle` |
| `ecam_offset(bus, device, function, reg_offset) -> Option<usize>` | ECAM byte offset with bounds checks |
| `PciHeader { … }` + `parse_header(&[u8])` | 64-byte Type 0/1 header decode (rejects `0xFFFF` vendor) |
| `BarKind { Io, Memory32, Memory64 }` | BAR type |
| `BarInfo { kind, base_addr, size, prefetchable }` | decoded BAR descriptor |
| `decode_bar32(raw, size_mask) -> BarInfo` | 32-bit BAR decode |
| `decode_bar64(raw_lo, raw_hi, mask_lo, mask_hi) -> BarInfo` | 64-bit MMIO BAR pair decode |
| `PciCap { id, offset, next }` + `walk_capabilities(&[u8])` | capability linked-list walk, cycle-safe |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`ValidEcamOffset`, `MaxPciCaps`); every public
function is verified:

- `ecam_offset` ensures `ValidEcamOffset off`: `off < 256 MiB ∧ off % 4 ≡ 0`.
- `parse_header` ensures `64 ≤ len cfg ∧ vendor_id ≠ 0xFFFF` on every `Ok`.
- `decode_bar32` ensures `base_addr < 2^32`; `decode_bar64` ensures 16-byte alignment.
- `walk_capabilities` ensures `length caps ≤ 48` (every dword-aligned offset in `0x40..0xFE`),
  so the linked list terminates even with adversarial `next` pointers.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let off = ecam_offset(0, 31, 7, 0x10).unwrap();  // safe MMIO address within the ECAM window
let bar = decode_bar64(0xFE00_0004, 0x1, 0xFFE0_0000, 0xFFFF_FFFF);
assert_eq!(bar.size, 0x20_0000);                 // 2 MiB MMIO BAR
let caps = walk_capabilities(&cfg_space).unwrap(); // provably cycle-free
```

## License

Apache-2.0. See [LICENSE](LICENSE).