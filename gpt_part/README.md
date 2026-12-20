# gpt_part

**100% mathematically spec-verified** (`3/3 full_spec`) UEFI GPT (GUID Partition Table) header and partition-array parser with verified CRC-32 integrity, byte-exact field decoding, LBA usability bounds, and pairwise partition non-overlap validation.

## Highlights

- **Verified CRC-32:** composes the formally verified Slicing-by-16 `crc32` seed (v0.3.1, 12/12 pub fns proved; audit confirms the call site as functionally verified). `parse_header` rebuilds the header image with the CRC field zeroed (`header_crc_image_spec`) and compares against the stored CRC; `parse_partitions` verifies the partition-entry-array CRC.
- **Tag-exact specs:** both parsers are proved as two-sided `elim`s on `parse_header_tag_spec` / `parse_parts_tag_spec` — each `Error` variant is produced **iff** the spec tag says so.
- **Byte-exact decoding:** GUIDs via `guid_spec`, LBA fields via `le64_spec`, scalars via `le32_spec` — every `Ok` field equality is an `ensures` clause.
- **Non-overlap proof:** `partitions_non_overlapping` is proved both directions: `true` implies every pair of spans is disjoint (and every span is non-inverted); `false` refutes that conjunction.

## Install

```sh
maraca add gpt_part
```

```toml
[dependencies]
gpt_part = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_header(lba1) -> Result<GptHeader, Error>` | tag-exact: `BufferTooShort` (<92B), `InvalidSignature` (`EFI PART`), `InvalidHeaderSize`, `HeaderCrcMismatch`, `InvalidLbaRange` (`first_usable > last_usable`); all 12 fields byte-exact incl. `disk_guid` |
| `parse_partitions(hdr, entries_buf) -> Result<Vec<GptPartition>, Error>` | CRC-verified (`EntriesCrcMismatch`), layout/bounds-checked (`InvalidEntryLayout`, `BufferTooShort`, `InvalidLbaRange`); returns exactly the active (non-zero-GUID) partitions inside the usable-LBA range, `length <= num_partition_entries`, fields byte-exact |
| `partitions_non_overlapping(parts) -> bool` | proved equivalence with the pairwise-disjoint predicate over LBA spans |

## Error taxonomy

`BufferTooShort`, `InvalidSignature`, `InvalidHeaderSize`, `HeaderCrcMismatch`, `EntriesCrcMismatch`, `InvalidLbaRange`, `InvalidEntryLayout`.

## Usage

```rust
use gpt_part::{parse_header, parse_partitions, partitions_non_overlapping};

let hdr = parse_header(lba1).unwrap();              // "EFI PART" + header CRC-32 verified
let parts = parse_partitions(&hdr, entries).unwrap(); // array CRC-32 verified
assert!(partitions_non_overlapping(&parts));          // proved disjoint LBA spans

for p in &parts {
    assert!(p.first_lba <= p.last_lba);
}
```

## Verify

```sh
maraca audit                # 3/3 full_spec, dep crc32 v0.3.1 PASSED (12/12 proved, call ✓ verified), 0 axioms
maraca verify               # VERIFIED ✔, 1/1 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (3/3)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).