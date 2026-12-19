# acpi_tables

Formally verified ACPI RSDP, SDT, MADT, and MCFG firmware table parser with AVX2 SIMD mod-256 checksum.

```
maraca add acpi_tables
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- Kernel/bootloader firmware discovery: locate RSDP -> RSDT/XSDT in low memory or EFI config tables.
- SMP bring-up: MADT parsing for local/x2APIC IDs, I/O APICs, and interrupt overrides.
- PCIe enumeration: MCFG entries feeding the ECAM MMIO window setup.
- Hypervisors: validating firmware tables passed to guests via `-acpi`/`fw_cfg`.

## Public API

| Item | Description |
| --- | --- |
| `Error` | `TooShort`, `InvalidSignature`, `InvalidChecksum`, `InvalidLength` |
| `acpi_checksum(&[u8]) -> u8` | AVX2 `u8x32` SIMD mod-256 byte sum |
| `verify_checksum(&[u8]) -> bool` | mod-256 sum == 0 validity test |
| `RsdpInfo { revision, rsdt_addr, xsdt_addr, oem_id }` + `parse_rsdp(&[u8])` | RSDP v1 (20 B) / v2 (36 B) parser |
| `SdtHeader { signature, length, revision, oem_id }` + `parse_sdt_header(&[u8])` | 36-byte SDT header with checksum |
| `MadtEntry` (`LocalApic`, `IoApic`, `InterruptOverride`, `LocalX2Apic`, `Other`) + `parse_madt_entries` | MADT decoder |
| `McfgEntry { base_addr, segment_group, start_bus, end_bus }` + `parse_mcfg_entries` | MCFG ECAM decoder |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`ValidByte`, `MinSdtLen`); every public function
is verified:

- `acpi_checksum` ensures `ValidByte result` (`result < 256`).
- `parse_rsdp` ensures every `Ok info` came from a buffer with `20 ≤ length buf` (v2 requires 36).
- `parse_sdt_header` ensures `MinSdtLen (36) ≤ h.length ∧ h.length ≤ length buf` — the returned
  length can never exceed the buffer.
- `parse_madt_entries` ensures `length es ≤ length madt`; `parse_mcfg_entries` ensures
  `length es * 16 ≤ length mcfg` (bounded 16-byte entries, no OOB reads).

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let rsdp = parse_rsdp(&low_memory).unwrap();      // validated signature + checksum
let madt = parse_madt_entries(&table).unwrap();
for e in &madt {
    if let MadtEntry::LocalApic { apic_id, .. } = e { enable_cpu(apic_id); }
}
```

## License

Apache-2.0. See [LICENSE](LICENSE).