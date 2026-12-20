# tar

POSIX USTAR `.tar` archive builder and path-traversal-safe decoder in Rattle. Every public function is `#[total]` — guaranteed to terminate and never panic. `maraca audit` passes at the `used_functional` policy with **0/4 `full_spec`**: all four public functions carry honest bounds/shape contracts (block alignment, path-length bounds); functional round-trip correctness is covered by test vectors rather than spec equivalence.

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**) |
| Spec compliance | **0/4 `full_spec`** — Partial (Bounds & Shape Contracts); 4 `bounds_only`, 0 vacuous, 0 unannotated |
| Dependencies | none |
| Runtime | zero `unsafe`; every function `#[total]`; SIMD `u8x32` zero-block detector for the EOF sentinel |

## Install

```sh
maraca add tar
```

```toml
[dependencies]
tar = "0.2.1"
```

## API (`specs/Lib.antt` contracts)

The spec pins two invariants exactly: `ValidPathLen len = 0 < len <= 100` and `BlockAligned n = n % 512 == 0`. Contract strength is what `maraca audit` observes per function:

| Function | Contract (observed strength) |
|---|---|
| `is_safe_rel_path(path) -> bool` | `bounds_only`: `true → ValidPathLen (length path)`. Implementation also rejects leading/trailing `/`, `//`, `\`, NUL, and `.`/`..` segments |
| `pad_to_block(len) -> usize` | `bounds_only`: `requires len < 2^60`; `ensures BlockAligned result` |
| `encode(entries) -> Result<Vec<u8>, Error>` | `bounds_only` (conditional): `Ok(out) → BlockAligned (length out) ∧ 1024 <= length out` (two EOF zero-blocks). Rejects `PathTooLong` / `UnsafePath` |
| `decode(archive) -> Result<Vec<TarEntry>, Error>` | `bounds_only` (conditional): `Ok(entries) → BlockAligned (length archive) ∧ length entries <= length archive / 512` — hostile input cannot inflate output. Verifies USTAR checksum, rejects symlinks/hardlinks/devices |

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
    TarEntry { path: "Seed.toml".to_string(), mode: 0o644, data: b"[seed]\n".to_vec() },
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
maraca audit    # PASSED, used_functional policy; 0/4 full_spec (4 bounds_only)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).