# lz4

Formally verified (`5/5 full_spec`) wire-compatible LZ4 block compressor and zip-bomb-proof decompressor — with a **machine-checked lossless roundtrip theorem (`lz4_decode_spec (compress_block src) (length src) ≡ Some src`)**, 4096-entry L1d-resident hash table, and 64-bit `u8x8` XOR + `TZCNT` SIMD match scanning.

| | |
|---|---|
| Verification | **5/5 `full_spec`** (`[policy] level = "full_spec"`) — 100% exact value-level & roundtrip specs |
| Mutation testing | **5/5 mutants killed (100.0%)** via `maraca audit --mutate` |
| Axioms / proof holes | **0 / 0** (1/1 test suite passed) |
| Runtime | zero `unsafe`, zero dependencies; 4096-entry hash table + `u8x4`/`u8x8` SIMD + `TZCNT` |

## Install

```sh
maraca add lz4
```

```toml
[dependencies]
lz4 = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Every public function is `#[total]` and proved against the complete wire-compatible LZ4 block specification (`lz4_decode_spec`, `copy_match_spec`, `read_ext_len`, `Lz4MaxCompressed`):

| Function | Proven property |
|---|---|
| `max_compressed_size(input_len: usize) -> usize` | `result ≡ Lz4MaxCompressed input_len` (`input_len + input_len / 255 + 16`) |
| `compress_block_into(src: &[u8], dst: &mut [u8]) -> Option<usize>` | `Some n → (n ≤ dst.len()) × (lz4_decode_spec (take n dst.new) src.len() ≡ Some src)`; `None → dst.len() < Lz4MaxCompressed src.len()` |
| `decompress_block_into(src: &[u8], dst: &mut [u8]) -> Option<usize>` | `Some n → (n ≤ dst.len()) × (lz4_decode_spec src dst.len() ≡ Some (take n dst.new))`; `None → lz4_decode_spec src dst.len() ≡ None` |
| `compress_block(src: &[u8]) -> Vec<u8>` | `length result ≤ Lz4MaxCompressed src.len()` and `lz4_decode_spec result src.len() ≡ Some src` (lossless roundtrip for all inputs) |
| `decompress_block(src: &[u8], max_out: usize) -> Option<Vec<u8>>` | `result ≡ lz4_decode_spec src max_out` and `Some v → length v ≤ max_out` (zip-bomb-proof) |

## Usage

```rust
use lz4::{compress_block, decompress_block, max_compressed_size};

let src = b"hello world hello world hello world hello world!";
let compressed = compress_block(src);
assert!(compressed.len() <= max_compressed_size(src.len()));

let restored = decompress_block(compressed.as_slice(), src.len()).unwrap();
assert_eq!(restored.as_slice(), src);

// Zip-bomb protection: cleanly returns None instead of OOM/panicking
assert!(decompress_block(compressed.as_slice(), 4).is_none());
```

## Verify

```sh
maraca verify                      # 5/5 full_spec, 0 axioms, 0 holes, lossless roundtrip
maraca audit --mutate              # 5/5 mutants killed (100.0%)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
