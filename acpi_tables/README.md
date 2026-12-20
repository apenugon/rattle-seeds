# acpi_tables

Formally verified ACPI RSDP (v1/v2), SDT header, MADT (APIC), and MCFG (PCIe ECAM) firmware table parser with exact mod-256 checksum verification. Zero `unsafe`, zero axioms, zero proof holes.

| | |
|---|---|
| Version | `0.2.0` |
| Verification | **6/6 `full_spec`** — every public function proved byte-for-byte equal to the exact spec in `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (6/6, `maraca audit --mutate`) |
| Tests | 1/1 passing (`maraca verify`) |
| Runtime | zero `unsafe`; every function `#[total]` |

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
maraca audit --mutate               # 100% proof-level mutation kill rate (6/6)
maraca audit                        # 6/6 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 1/1 test passing
```

## License

Apache-2.0 — see [LICENSE](LICENSE).