# tar

Formally verified POSIX USTAR `.tar` archive builder and path-traversal-safe decoder in Rattle. Every public function is `#[total]` — guaranteed to terminate and never panic — and proved mathematically equivalent to the POSIX USTAR framing, octal, checksum, UTF-8 path, and traversal-safety specification in `specs/Lib.antt` with `0` axioms and `0` proof holes. Includes an AVX2 `u8x32` SIMD zero-block scanner proved equivalent to scalar byte-by-byte zero checking.

| | |
|---|---|
| Policy | `full_spec` (`maraca shake`: **VERIFIED ✔**) |
| Spec compliance | **4/4 `full_spec ★`** — Fully Spec-Verified (`0` axioms, `0` holes, `3` tests passed) |
| Proof mutation | **4/4 mutants killed (100.0% ✔)** via `maraca shake --mutate` |
| Dependencies | none |
| Runtime | zero `unsafe`; every function `#[total]`; verified AVX2 `u8x32` zero-block EOF detector |

## Install

```sh
maraca add tar
```

```toml
[dependencies]
tar = "0.3.0"
```

## Verified API (`specs/Lib.antt`)

| Function | Exact Mathematical Specification (`full_spec ★`) |
|---|---|
| `is_safe_rel_path(path) -> bool` | `result ≡ is_safe_rel_path_spec path` — exact byte-level rejection of empty paths, `>100` bytes, leading/trailing `/`, `//`, `\`, NUL, and `.` / `..` components |
| `pad_to_block(len) -> usize` | `result ≡ pad_to_block_spec len` — exact 512-byte ceiling alignment (`len + ((512 - len % 512) % 512)`) |
| `encode(entries) -> Result<Vec<u8>, Error>` | Exact equivalence to `encode_spec`: validates path length & traversal safety, emits exact 512-byte USTAR headers (`name`, `mode`, `size`, `ustar\0` + `00`, unsigned byte checksum), padded payloads, and 1024-byte zero EOF trailer |
| `decode(archive) -> Result<Vec<TarEntry>, Error>` | Exact equivalence to `DecodeSpec`: enforces 512-byte block alignment, AVX2 zero-block EOF termination, octal checksum & field parsing, RFC 3629 UTF-8 path validation (`IsUtf8`), USTAR `prefix`/`name` joining, directory safety checks, symlink/hardlink/device rejection, and payload slicing |

## Error taxonomy

`InvalidPath`, `PathTooLong`, `TruncatedArchive`, `BadChecksum`, `InvalidOctal`, `UnsupportedEntryType`, `UnsafePath`.

## Usage

```rust
use tar::{decode, encode, is_safe_rel_path, pad_to_block, Error, TarEntry};

assert!(is_safe_rel_path("src/lib.rt"));
assert!(!is_safe_rel_path("/etc/passwd"));   // leading /
assert!(!is_safe_rel_path("../etc/passwd")); // traversal
assert_eq!(pad_to_block(513), 1024);

let entries = vec![
    TarEntry { path: "maraca.toml".to_string(), mode: 0o644, data: b"[seed]\n".to_vec() },
];
let archive = encode(&entries).unwrap();
assert_eq!(archive.len() % 512, 0);
assert_eq!(decode(&archive).unwrap(), entries);

let mut bad = archive.clone();
bad[0] = b'X';
assert_eq!(decode(&bad), Err(Error::BadChecksum));
```

## Verify

```sh
maraca shake --brief    # 4/4 full_spec ★, 0 axioms, 0 holes, 3 tests passed
maraca shake --mutate   # 4/4 mutants killed (100.0% ✔)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
