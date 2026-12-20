# lz4

Formally verified wire-compatible LZ4 block compressor & zip-bomb-proof decompressor with 8-byte wide XOR match extension and 11-bit hash table match finding.

| | |
|---|---|
| Verification | **1/5 `full_spec`** — `max_compressed_size` fully proved; remaining 4 functions have bounds-only contracts (length/shape guards) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add lz4
```

```toml
[dependencies]
lz4 = "0.1.1"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `max_compressed_size(input_len) -> usize` | **`full_spec`**: equals `input_len + input_len/255 + 16`, always ≥ `input_len` |
| `compress_block_into(src, dst) -> Option<usize>` | `Some(n)` implies `n ≤ dst.len()`; compressed output within `max_compressed_size` bound |
| `decompress_block_into(src, dst) -> Option<usize>` | `Some(n)` implies `n ≤ dst.len()`; zip-bomb safe — rejects output exceeding buffer |
| `compress_block(src) -> Vec<u8>` | output length ≤ `max_compressed_size(input.len())` |
| `decompress_block(src, max_out) -> Option<Vec<u8>>` | `Some(v)` implies `v.len() ≤ max_out`; cleanly returns `None` on overflow |

## Usage

```rust
use lz4::{compress_block, decompress_block, max_compressed_size};

// Compress a repetitive payload
let src: Vec<u8> = b"2026-12-19T10:00:00Z INFO status=200\n".repeat(8);
let compressed = compress_block(&src);
assert!(compressed.len() < 100);

// Decompress round-trip
let decompressed = decompress_block(&compressed, 1024).unwrap();
assert_eq!(decompressed, src);

// Zip-bomb safety: too-small buffer cleanly returns None
assert!(decompress_block(&compressed, 10).is_none());

// Empty input
assert_eq!(compress_block(b"").len(), 0);
assert_eq!(decompress_block(b"", 16).unwrap().len(), 0);
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 1/5 full_spec, 0 axioms, 0 proof holes
```