# acpi_tables

**100% mathematically spec-verified** (`6/6 full_spec`) ACPI firmware table parser: RSDP (v1/v2), 36-byte SDT header, MADT (APIC interrupt controller), and MCFG (PCIe ECAM) — with an exact mod-256 byte-sum checksum proved against `acpi_checksum_spec` in `specs/Lib.antt`.

## Highlights

- **Checksum correctness pinned exactly:** `acpi_checksum` is proved equal to the mathematical byte-sum modulo 256 with a second `ensures` that the result satisfies `ValidByte`; `verify_checksum` is proved equal to `acpi_checksum(data) == 0`.
- **Tag-driven error specs:** each parser's `ensures` is a two-sided `elim` on a spec-computed status tag — `TooShort`, `InvalidSignature`, `InvalidChecksum`, `InvalidLength` are produced **iff** the spec tag says so, and `Ok` fields are proved byte-exact via `le16_at`/`le32_at`/`le64_at` little-endian readers.
- **Exact entry lists:** `parse_madt_entries` and `parse_mcfg_entries` are proved to return exactly the spec's decoded entry sequence (LocalApic, IoApic, InterruptOverride, LocalX2Apic, Other; and 16-byte MCFG allocations).

## Install

```sh
maraca add acpi_tables
```

```toml
[dependencies]
acpi_tables = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `acpi_checksum(data) -> u8` | equals `acpi_checksum_spec` (byte-sum mod 256); `ValidByte result` |
| `verify_checksum(data) -> bool` | equals `verify_checksum_spec`: `acpi_checksum(data) == 0` |
| `parse_rsdp(buf) -> Result<RsdpInfo, Error>` | tag-exact: `revision`, `rsdt_addr`, `xsdt_addr`, `oem_id` byte-exact; v1 (20B) / v2 (36B) |
| `parse_sdt_header(buf) -> Result<SdtHeader, Error>` | tag-exact 36-byte header: `signature`, `length`, `revision`, `oem_id` with `MinSdtLen <= length <= buf.len()` |
| `parse_madt_entries(madt) -> Result<Vec<MadtEntry>, Error>` | exactly `madt_spec`'s entry list, each variant's fields byte-exact |
| `parse_mcfg_entries(mcfg) -> Result<Vec<McfgEntry>, Error>` | exactly `mcfg_spec`'s `(base_addr, segment_group, start_bus, end_bus)` entries |

## Error taxonomy

`TooShort`, `InvalidSignature`, `InvalidChecksum`, `InvalidLength`.

## Usage

```rust
use acpi_tables::{parse_rsdp, verify_checksum, Error};

// A valid RSDP v2 sums to zero modulo 256
assert!(verify_checksum(&rsdp_bytes));

match parse_rsdp(&rsdp_bytes) {
    Ok(info) => {
        assert_eq!(info.revision, 2);
        let _ = info.xsdt_addr; // proved byte-exact via le64_at
    }
    Err(Error::InvalidChecksum) => panic!("ACPI checksum mismatch"),
    Err(e) => panic!("{e:?}"),
}
```

## Verify

```sh
maraca audit    # 6/6 full_spec — Fully Spec-Verified, PASSED
```

## License

Apache-2.0 — see [LICENSE](LICENSE).