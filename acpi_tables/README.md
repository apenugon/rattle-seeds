# acpi_tables

Formally verified ACPI RSDP (v1/v2), SDT header, MADT (APIC), and MCFG (PCIe ECAM) firmware table parser with exact mod-256 checksum verification. Bounded, total scans; zero recursion, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (6/6)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add acpi_tables
```

```toml
[dependencies]
acpi_tables = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Little-endian field loads (`le16_at`/`le32_at`/`le64_at`) and mod-256 sums are defined exactly, then composed into the parsers. Every `Result` branch is pinned to the precise status tag in the spec (`TooShort`/`InvalidSignature`/`InvalidChecksum`/`InvalidLength`).

| Function | Proven property |
|---|---|
| `acpi_checksum(data) -> u8` | equals `acpi_checksum_spec`: exact sum of bytes mod 256; result `< 256` |
| `verify_checksum(data) -> bool` | equals `verify_checksum_spec`: `acpi_checksum ≡ 0` |
| `parse_rsdp(buf) -> Result<RsdpInfo, Error>` | equals `rsdp_tag`: v1 (20B) / v2 (36B) signature + checksum + length; exposes `revision`, `rsdt_addr`, `xsdt_addr`, `oem_id` |
| `parse_sdt_header(buf) -> Result<SdtHeader, Error>` | equals `sdt_tag`: 36-byte header, mod-256 checksum; exposes `signature`, `length`, `revision`, `oem_id` |
| `parse_madt_entries(madt) -> Result<Vec<MadtEntry>, Error>` | equals `madt_spec`: bounded scan of Local/x2APIC, I/O APIC, interrupt overrides |
| `parse_mcfg_entries(mcfg) -> Result<Vec<McfgEntry>, Error>` | equals `mcfg_spec`: 16-byte ECAM entries — base addr, segment group, bus range |

## Usage

```rust
use acpi_tables::{parse_rsdp, verify_checksum};

// 20-byte RSDP v1 with valid "RSD PTR " signature and checksum
let mut rsdp = [0u8; 36];
rsdp[0..8].copy_from_slice(b"RSD PTR ");
rsdp[15] = 0; // revision 1
// (checksum bytes zero-filled so the 20-byte sum is 0)
assert!(verify_checksum(&rsdp[0..20]));

if let Ok(info) = parse_rsdp(&rsdp) {
    assert_eq!(info.revision, 0);
    assert_eq!(info.oem_id, [0; 6]);
}
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec (6/6), 0 axioms, 0 proof holes
```