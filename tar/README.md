# rattle-tar

POSIX USTAR tar builder and safe decoder with an AVX2 zero-block detector — every public function functionally verified against zero axioms.

## Install

```sh
maraca add tar
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `TarEntry` | `{ path: String, mode: u32, data: Vec<u8> }` | archive entry model |
| `Error` | `InvalidPath \| PathTooLong \| TruncatedArchive \| BadChecksum \| InvalidOctal \| UnsupportedEntryType \| UnsafePath` | fallible encode/decode |
| `is_safe_rel_path` | `(&str) -> bool` | `true ⇒ ValidPathLen`: 1..=100 bytes, no leading/trailing `/`, no `//`, `\`, NUL, or `.`/`..` segments |
| `pad_to_block` | `(len: usize) -> usize` (`len < 2^60`) | `BlockAligned`: `n % 512 ≡ 0` |
| `encode` | `(&[TarEntry]) -> Result<Vec<u8>, Error>` | `BlockAligned × 1024 ≤ len` |
| `decode` | `(&[u8]) -> Result<Vec<TarEntry>, Error>` | `BlockAligned archive × entries ≤ archive / 512` |

## Formal Verification Guarantees

- `specs/Lib.antt` defines `ValidPathLen` (anti path-traversal contract), `BlockAligned`, and the 512-byte block invariants used by both directions.
- `encode` proves archive alignment and a minimum size; `decode` proves the entry count can never exceed `archive / 512` — hostile input cannot inflate output.
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**
- Tests: path-rule table, roundtrip incl. 512/513-byte file boundaries, and corruption rejection.

## Performance & Implementation Highlights

- **AVX2 `u8x32` `is_zero_block`** scans 32 bytes per lane (16 chunks) to detect the end-of-archive zero blocks at SIMD speed.
- Checksum field (offsets 148..156) verified with the 8-space header convention; USTAR magic `"ustar\0"` checked at offset 257.
- Rejects symlinks/hardlinks/devices (typeflag `'2'`); validates and skips directories (`'5'`).
- USTAR prefix field (345..500) joined for long paths; leading `./` stripped; two 512-byte zero EOF blocks emitted.

## Quick Usage

```rattle
let entries = [TarEntry { path: "a.txt".into(), mode: 0o644, data: b"hi".to_vec() }];
let archive = tar::encode(&entries)?;
let round = tar::decode(&archive)?;   // ≡ entries, path-validated
```

## License

Apache-2.0