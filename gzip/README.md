# rattle-gzip

RFC 1952 gzip wrapper over the verified DEFLATE codec — header/footer parsing, CRC-32 and ISIZE checks — every public function functionally verified against zero axioms.

## Install

```sh
maraca add gzip
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `Error` | `InvalidHeader \| UnsupportedMethod \| InvalidStream \| OutputTooLarge \| ChecksumMismatch \| LengthMismatch \| InputTooLarge` | fallible compress/decompress |
| `compress_bound` | `(len: usize) -> usize` (`2*len < 2^usize_bits`) | `≡ GzipBound` |
| `compress` | `(&[u8], level: u8) -> Result<Vec<u8>, Error>` | `HasGzipHeader out × length ≤ GzipBound` |
| `decompress` | `(&[u8], max_out: usize) -> Result<Vec<u8>, Error>` | `HasGzipHeader gz × length ≤ max_out` |

## Formal Verification Guarantees

- `specs/Lib.antt` defines `MinGzipBytes` (`18 ≤ n`), `HasGzipHeader` (ID1 = `0x1F`, ID2 = `0x8B`, CM = `0x08`), and `GzipBound` (`n + 18 + 5*(n/65535 + 1)`).
- `compress` proves the output starts with a valid gzip header and never exceeds `GzipBound`; `decompress` proves header acceptance and the `max_out` cap.
- Depends on verified building blocks: `codec::deflate/inflate` (DEFLATE) and `crc32` for the trailer.
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**

## Performance & Implementation Highlights

- Encoder emits a compact 10-byte header (OS = 255, unknown) and appends the verified CRC-32 + ISIZE trailers.
- Decoder accepts FEXTRA, FNAME, FCOMMENT, and FHCRC optional header fields.
- ISIZE is used as a zeroed-allocation size hint, with a safe fallback when it is wrong.
- `decompress` bounds all output against `max_out` — no unbounded allocation from a hostile archive.

## Quick Usage

```rattle
let gz = gzip::compress(&data, 6)?;
let round = gzip::decompress(&gz, 1 << 20)?;   // ≡ data, checksum-verified
```

## License

Apache-2.0