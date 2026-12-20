# gpt_part

Formally verified UEFI GPT (GUID Partition Table) header and partition-array parser. Composes the formally verified Slicing-by-16 `crc32` seed for full UEFI header CRC-32 and partition-entry-array CRC-32 verification, exact field decoding, usable-LBA bounds checks, and pairwise partition non-overlap validation.

| | |
|---|---|
| Verification | **100% `full_spec`** — every result (including every `Err` case) proved equal to the exact UEFI spec in `specs/Lib.antt`, with CRC-32 checked against `Rattle.crc32.specs.crc32_spec` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add gpt_part
```

```toml
[dependencies]
gpt_part = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_header(lba1: &[u8]) -> Result<GptHeader, Error>` | exact little-endian `le32`/`le64` and 16-byte GUID decoding; CRC-32 verified over the UEFI header image with the header CRC field zeroed (`header_crc_image_spec`). `Err` exactly when: `BufferTooShort` (`len < 92`), `InvalidSignature` (not `"EFI PART"`), `InvalidHeaderSize`, `HeaderCrcMismatch`, or `InvalidLbaRange` |
| `parse_partitions(hdr, entries_buf) -> Result<Vec<GptPartition>, Error>` | extracts only active entries with exact type/unique GUID + LBA decoding; array CRC-32 verified against `partition_entry_array_crc32`; `Err` exactly when `BufferTooShort`, `InvalidEntryLayout`, `EntriesCrcMismatch`, or `InvalidLbaRange` (entry LBAs outside `[first_usable_lba, last_usable_lba]`) |
| `partitions_non_overlapping(parts) -> bool` | `true` **iff** every partition is well-formed (`first_lba ≤ last_lba`) and all pairs are strictly disjoint (`a.last < b.first` or vice versa) — exact `non_overlap_spans_spec` predicate, proved both directions |

Decoded `GptHeader`: revision, header_size, header_crc32, my_lba, alternate_lba, first/last_usable_lba, disk_guid, partition_entry_lba, num_partition_entries, size_of_partition_entry, partition_entry_array_crc32. Decoded `GptPartition`: type_guid, unique_guid, first_lba, last_lba, attributes.

## Usage

```rust
use gpt_part::{parse_header, parse_partitions, partitions_non_overlapping};
use crc32::crc32;

// Build a valid 92-byte GPT header (LBA 1) with "EFI PART" signature ...
let mut lba1 = [0u8; 512];
lba1[0..8].copy_from_slice(b"EFI PART");
// ... header_size = 92, LBAs, entry array pointer, counts ...
let hcrc = crc32(&lba1[0..92]);
lba1[16..20].copy_from_slice(&hcrc.to_le_bytes());

let hdr = parse_header(&lba1).unwrap();          // CRC-32 verified
let parts = parse_partitions(&hdr, &entries).unwrap(); // array CRC + LBA bounds checked
assert!(partitions_non_overlapping(&parts));     // pairwise disjoint LBAs proved
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```