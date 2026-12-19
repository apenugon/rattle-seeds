# gpt_part

Formally verified UEFI GPT (GUID Partition Table) header & partition parser with verified CRC-32 integrity and LBA non-overlap checks.

```
maraca add gpt_part
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes). Composes the verified `crc32` seed for
integrity checks.

## Use cases

- Bootloaders & kernels: enumerate disks and mount root filesystems from GPT layouts.
- Storage drivers: validate GPT headers/entries read from block devices.
- Installers/partition tools: sanity-check partition tables before writing.
- VMMs: virtual disk images with UEFI/GPT partitioning.

## Public API

| Item | Description |
| --- | --- |
| `Error` | `BufferTooShort`, `InvalidSignature`, `InvalidHeaderSize`, `HeaderCrcMismatch`, `EntriesCrcMismatch`, `InvalidLbaRange`, `InvalidEntryLayout` |
| `GptHeader { revision, header_size, header_crc32, my_lba, alternate_lba, first/last_usable_lba, disk_guid, partition_entry_lba, num/size_of_partition_entry, partition_entry_array_crc32 }` | parsed GPT header (LBA 1) |
| `GptPartition { type_guid, unique_guid, first_lba, last_lba, attributes }` | non-empty partition entry |
| `parse_header(&[u8]) -> Result<GptHeader, Error>` | CRC-32-verified header parse (≥ 92 bytes) |
| `parse_partitions(&hdr, &[u8]) -> Result<Vec<GptPartition>, Error>` | CRC-verified entry array, filtered to usable range |
| `partitions_non_overlapping(&[GptPartition]) -> bool` | pairwise LBA overlap check |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`MinGptHeaderSize = 92`); every public function
is verified:

- `parse_header` ensures every `Ok h` has `MinGptHeaderSize (92) ≤ h.header_size` and
  `h.first_usable_lba ≤ h.last_usable_lba` (checked after CRC-32 verification).
- `parse_partitions` ensures `length ps ≤ hdr.num_partition_entries` — no over-read even with
  corrupt entry counts; every partition is proved inside the usable LBA range.
- `partitions_non_overlapping` decides exact pairwise interval disjointness with no overflow.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let hdr = parse_header(&lba1_sector).unwrap();    // signature + CRC-32 verified
let parts = parse_partitions(&hdr, &entries_buf).unwrap();
assert!(partitions_non_overlapping(&parts));
for p in &parts { mount(&p.type_guid, p.first_lba); }
```

## License

Apache-2.0. See [LICENSE](LICENSE).