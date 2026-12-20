# `gzip`

Formally verified (**3/3 `full_spec`**) RFC 1952 `gzip` compressor and decompressor for Rattle, composing Anthropic's formally verified `codec` (RFC 1951 DEFLATE `deflate` / `inflate`) and our formally verified `crc32` (`12/12 full_spec`) directly from `maraca.dev`.

| Metric | Value |
|---|---|
| Version | `0.3.0` (`maraca.toml`) |
| Verification | **100% `full_spec` (3/3)** — `0` axioms, `0` proof holes |
| Policy | `used_functional` (`require_proved = true`, composing `codec` + `crc32`) |
| AnTT proof-level mutation kill rate | **100%** (2/2, `maraca shake --mutate`) |
| Tests | 2 passed, 0 failed |

## Installation

```bash
maraca add gzip
```

## Public API & Formal Contracts

Every public function carries machine-checked RFC 1952 contracts in [`specs/Lib.antt`](specs/Lib.antt):

- `pub fn compress_bound(len: usize) -> usize` — proved `≡ GzipBound len` (`18 + len + 5 * (len / 65535 + 1)`).
- `pub fn compress(data: &[u8], level: u8) -> Result<Vec<u8>, Error>` — proved exact: returns `Err(Error::InputTooLarge)` iff `len >= 2^60`; otherwise proves `GzipCompressed data out` (canonical 10-byte RFC 1952 header, verified `Deflates data` DEFLATE payload, exact 8-byte little-endian IEEE 802.3 CRC-32 + ISIZE trailer, and `length out <= GzipBound(len)`).
- `pub fn decompress(gz: &[u8], max_out: usize) -> Result<Vec<u8>, Error>` — proved exact against `gzip_decompress_spec` across all RFC 1952 optional header fields (`FEXTRA`, `FNAME`, `FCOMMENT`, `FHCRC`), DEFLATE decompression, CRC-32 checksum check, ISIZE trailer check, and all 7 `Error` variants.

## Usage

```rust
use gzip::{compress, decompress, Error};

let msg = b"hello verified gzip from maraca.dev!";
let gz = compress(msg, 6).unwrap();
let restored = decompress(gz.as_slice(), 1024).unwrap();
assert_eq!(restored.as_slice(), msg);
assert_eq!(decompress(gz.as_slice(), 4), Err(Error::OutputTooLarge));
```

## Verify Locally

```bash
maraca shake --mutate  # 100% proof-level mutation kill rate (2/2)
maraca audit           # 100% full_spec (3/3), 0 axioms, 0 proof holes
maraca tree            # inspect transitive verified dependency DAG
maraca bench           # run compression/decompression benchmarks
```

## License

Apache-2.0
