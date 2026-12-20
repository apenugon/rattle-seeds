# gzip

Formally verified RFC 1952 gzip compressor and decompressor composed directly from the verified `crc32` seed and Anthropic's verified `codec` seed (RFC 1951 DEFLATE), with header/flag parsing, CRC-32 and ISIZE trailer checks proved against bounds and shape contracts.

| | |
|---|---|
| Verification | **`used_functional`** — every dependency call (DEFLATE + CRC-32) proved functionally verified; `compress`/`decompress` proved against bounds & shape contracts |
| Spec compliance | **1/3 `full_spec`** (Partial: Bounds & Shape Contracts) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; 10-byte compact header (OS = 255); ISIZE-as-allocation hint with safe fallback |

## Install

```sh
maraca add gzip
```

```toml
[dependencies]
gzip = "0.2.1"
codec = "0.1.0"
common = "0.1.0"
crc32 = "0.3.1"
```

## Proven API (`specs/Lib.antt`)

RFC 1952: `compress` emits the canonical 10-byte header (`0x1F, 0x8B, CM=8, FLG=0, MTIME=0, XFL=0, OS=255`) followed by the verified DEFLATE payload and the verified CRC-32 + ISIZE trailers. `decompress` accepts and skips FEXTRA, FNAME, FCOMMENT, and FHCRC optional header fields, inflates via the verified `codec::inflate`, and validates CRC-32 and ISIZE against the decompressed bytes. All output is bounded against `max_out` — a hostile archive cannot force unbounded allocation.

| Function | Proven property |
|---|---|
| `Error` | `InvalidHeader \| UnsupportedMethod \| InvalidStream \| OutputTooLarge \| ChecksumMismatch \| LengthMismatch \| InputTooLarge` |
| `compress_bound(len: usize) -> usize` | `requires 2*len < 2^usize_bits`; `ensures result ≡ GzipBound len` (18-byte framing overhead + DEFLATE worst case) |
| `compress(data: &[u8], level: u8) -> Result<Vec<u8>, Error>` | `HasGzipHeader out × length out ≤ GzipBound (length data)` |
| `decompress(gz: &[u8], max_out: usize) -> Result<Vec<u8>, Error>` | `HasGzipHeader gz × length out ≤ max_out`; CRC-32 and ISIZE trailers must match |

## Usage

```rust
use gzip::{compress, decompress, Error};

// Round-trip
let data = b"hello verified gzip from maraca.dev!".to_vec();
let gz = compress(&data, 6)?;
assert_eq!(gz[0], 0x1f);  // RFC 1952 magic ID1
assert_eq!(gz[1], 0x8b);  // RFC 1952 magic ID2
assert_eq!(gz[2], 0x08);  // CM = DEFLATE
let round = decompress(&gz, 1 << 20)?;
assert_eq!(round, data);

// Empty payload
let empty = compress(b"", 6)?;
assert_eq!(decompress(&empty, 64)?, Vec::<u8>::new());

// Corruption and bounds rejection
assert_eq!(decompress(&gz, 4), Err(Error::OutputTooLarge));
assert_eq!(decompress(b"not a gzip stream at all", 64), Err(Error::InvalidHeader));
```

## Verify

```sh
maraca audit                       # used_functional: all dependency calls proved; 0 axioms, 0 proof holes
maraca audit --level full_spec    # 1/3 full_spec (compress/decompress bounds & shape contracts)
```
