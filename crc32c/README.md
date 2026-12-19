# crc32c

Formally verified Castagnoli CRC-32C checksum (NVMe, ext4, Btrfs, iSCSI, RocksDB) using zero-axiom Slicing-by-16.

```
maraca add crc32c
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- NVMe controllers: end-to-end data protection metadata (PI guard tag).
- ext4 / Btrfs: block-group and inode checksums.
- iSCSI & iSER digests, RocksDB/LevelDB/Snappy table checksums.
- virtio-blk / network drivers and kernel storage stacks needing RFC 3720 CRC-32C.

## Public API

| Item | Description |
| --- | --- |
| `crc32c(&[u8]) -> u32` | one-shot Castagnoli CRC-32C (reversed poly `0x82F63B78`) |
| `crc32c_update(running, &[u8]) -> u32` | extend an already-finalized checksum |
| `crc32c_bytes_le(&[u8]) -> [u8; 4]` | little-endian encoding (on-disk formats) |
| `Crc32c::new()` / `update(&[u8])` / `finalize()` | incremental hasher |
| `crc32c_fold(state, &[u8]) -> u32` | verified Slicing-by-16 fold over raw state |
| `crc_init()` / `crc_finalize(crc)` / `crc_step_byte(crc, byte)` | spec-step primitives |
| `crc_bit_step(c)` / `crc_byte_bits(c)` | bit-level spec steps (LSB-first, RFC 3720) |
| `mask(crc)` / `unmask(masked)` | LevelDB/RocksDB/gRPC masked-CRC convention |

## Formal verification guarantees

The complete mathematical Castagnoli specification lives in `specs/Lib.antt`
(`poly_castagnoli`, `crc_bit_step`, `crc_byte_bits`, `crc_step_byte`, `crc_init`,
`crc_finalize`, `crc32c_fold`, `crc32c_update_spec`, `crc32c_spec`, `crc32c_bytes_le_spec`,
`ValidCrc32c`). The fast Slicing-by-16 table implementation is proved *exactly equivalent*
to the bit-by-bit spec for arbitrary-length inputs:

- `crc32c` / `crc32c_fold` ensure `result ≡ crc32c_spec data` (mathematical reference).
- `finalize` / `mask` / `unmask` ensure `ValidCrc32c result` (`result < 2^32`).
- `Crc32c::update` ensures stepwise `crc32c_fold` equivalence (compositionality).
- RFC 3720 test vectors ("123456789" → `0xE3069283`) pin conformance.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
assert_eq!(crc32c(b"123456789"), 0xE306_9283);
let mut h = Crc32c::new();
h.update(&block_a);
h.update(&block_b);
let guard = h.finalize();       // NVMe PI guard tag
```

## License

Apache-2.0. See [LICENSE](LICENSE).