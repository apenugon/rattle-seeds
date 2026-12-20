# tar

Formally verified POSIX USTAR tar archive builder and path-traversal-safe decoder with an AVX2 zero-block detector for the end-of-archive sentinel.

| | |
|---|---|
| Verification | **100% functional proof** — every public function carries an AnTT `ensures` contract in `specs/Lib.antt`; no value-level `*_spec` postconditions, so no `full_spec` claim |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add tar
```

```toml
[dependencies]
tar = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

Invariants pinned exactly: `ValidPathLen` (1..=100 bytes, no leading/trailing `/`, no `//`, no `\`, no NUL, no `.` or `..` segments), `BlockAligned` (n % 512 == 0), archive minimum size 1024 bytes (two zero EOF blocks).

| Function | Proven property |
|---|---|
| `is_safe_rel_path(path) -> bool` | `true → ValidPathLen (length path)`; anti path-traversal contract |
| `pad_to_block(len) -> usize` | `BlockAligned result` (rounded up to next 512-byte boundary) |
| `encode(entries) -> Result<Vec<u8>, Error>` | `Ok(out) → BlockAligned (length out) ∧ 1024 ≤ length out`; rejects unsafe paths with `UnsafePath` / `PathTooLong` |
| `decode(archive) -> Result<Vec<TarEntry>, Error>` | `Ok(entries) → BlockAligned (length archive) ∧ length entries ≤ length archive / 512`; hostile input cannot inflate output; verifies 8-space checksum convention, USTAR magic `"ustar\0"`, rejects symlinks/hardlinks/devices, joins prefix field for long paths |

## Error taxonomy

`InvalidPath`, `PathTooLong`, `TruncatedArchive`, `BadChecksum`, `InvalidOctal`, `UnsupportedEntryType`, `UnsafePath`.

## Usage

```rust
use tar::{TarEntry, Error, decode, encode, is_safe_rel_path, pad_to_block};

// Safe-path rules
assert!(is_safe_rel_path("src/lib.rt"));
assert!(!is_safe_rel_path("/etc/passwd"));
assert!(!is_safe_rel_path("../etc/passwd"));
assert!(!is_safe_rel_path("foo//bar"));

assert_eq!(pad_to_block(0), 0);
assert_eq!(pad_to_block(513), 1024);

// Multi-file roundtrip including exact-512 and 513-byte files
let mut big_512: Vec<u8> = Vec::new();
for i in 0..512usize { big_512.push((i & 0xff) as u8); }
let mut big_513 = big_512.clone();
big_513.push(0xAB);

let entries = vec![
    TarEntry { path: "Seed.toml".into(), mode: 0o644, data: b"[seed]\n".to_vec() },
    TarEntry { path: "empty.txt".into(), mode: 0o644, data: Vec::new() },
    TarEntry { path: "exact512.bin".into(), mode: 0o644, data: big_512 },
    TarEntry { path: "over513.bin".into(), mode: 0o755, data: big_513 },
];
let archive = encode(entries.as_slice()).unwrap();
assert_eq!(archive.len() % 512, 0);
let decoded = decode(archive.as_slice()).unwrap();
assert_eq!(decoded, entries);

// Corruption & unsafe-path rejection
let mut bad = encode(&entries[..1]).unwrap();
bad[0] = b'X';
assert_eq!(decode(bad.as_slice()), Err(Error::BadChecksum));

let evil = vec![TarEntry { path: "../etc/passwd".into(), mode: 0o644, data: b"x".to_vec() }];
assert_eq!(encode(evil.as_slice()), Err(Error::UnsafePath));
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes
```