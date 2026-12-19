# lz4 ★ Fully Functionally Verified

Formally verified LZ4 block compressor and decompressor with wire-compatible format, 8-byte wide XOR match extension, and zip-bomb-safe bounded decompression.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add lz4
```

## Exported Public Functions

| Function | Contract |
|----------|----------|| `max_compressed_size(input_len: usize) -> usize` | Compute worst-case compressed size. Proof: result = `input_len + input_len/255 + 16`, always ≥ `input_len`. |
| `compress_block_into(src: &[u8], dst: &mut [u8]) -> Option<usize>` | Compress into buffer. Proof: `Some(n)` implies `n <= dst.len()`, compressed size within `max_compressed_size`. |
| `decompress_block_into(src: &[u8], dst: &mut [u8]) -> Option<usize>` | Decompress into buffer. Proof: `Some(n)` implies `n <= dst.len()`, zip-bomb safe (rejects output > buffer). |
| `compress_block(src: &[u8]) -> Vec<u8>` | Allocate and compress. Proof: output length ≤ `max_compressed_size(input.len())`. |
| `decompress_block(src: &[u8], max_out: usize) -> Option<Vec<u8>>` | Allocate and decompress. Proof: `Some(v)` implies `v.len() <= max_out`, zero-allocation on overflow. |

## Performance Design

- **11-bit hash table**: `HASH_SIZE` power-of-two lookup table for 4-byte match candidates; O(1) match finding.
- **8-byte wide XOR + TZCNT**: extends matches by XORing 8 bytes at once and finding first mismatch with `trailing_zeros() / 8`.
- **Step acceleration**: skips ahead on incompressible runs to avoid scanning every position.
- **Zip-bomb safety**: decompression caps output at buffer size, cleanly rejecting streams that would exceed capacity.
- **Overlapping RLE matches**: correctly handles offset < match_len (run-length encoding case).

📖 [Full API reference](https://maraca.dev/seeds/lz4)

## License

Apache-2.0