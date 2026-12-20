# elf_parse

Formally verified zero-copy ELF64 executable / kernel / module parser. Validates ELF64 little-endian headers, program headers (`PT_LOAD`, `PT_DYNAMIC`, etc.), section headers, and segment file bounds (`p_offset + p_filesz <= buf.len()` and `p_filesz <= p_memsz`) with complete mathematical specs.

| | |
|---|---|
| Verification | **100% `full_spec`** — every result (including every `Err` case) proved equal to the exact ELF64 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add elf_parse
```

```toml
[dependencies]
elf_parse = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Segment-type constants: `PT_NULL/PT_LOAD/PT_DYNAMIC/PT_INTERP/PT_NOTE/PT_PHDR/PT_TLS`; flag constants `PF_X/PF_W/PF_R`.

| Function | Proven property |
|---|---|
| `parse_header(buf: &[u8]) -> Result<Elf64Header, Error>` | exact little-endian (`le16`/`le32`/`le64`) decoding of all 12 header fields; `Err` exactly when `TooShort` (`buf.len() < 64`), `BadMagic` (no `\x7FELF`), `NotElf64`, `NotLittleEndian`, `UnsupportedVersion`, or `InvalidTableBounds` |
| `parse_program_headers(buf, hdr) -> Result<Vec<Elf64Phdr>, Error>` | exact `e_phoff`/`e_phentsize`/`e_phnum` table bounds check plus per-entry `PT_LOAD` validation (`p_filesz ≤ p_memsz`, file extent inside buffer); `Err(InvalidTableBounds)` / `Err(InvalidSegment)` exactly when the spec tag says so, no other errors on the `Ok` path |
| `parse_section_headers(buf, hdr) -> Result<Vec<Elf64Shdr>, Error>` | exact 10-field decoding with `e_shoff`/`e_shentsize`/`e_shnum` bounds validation; `Err(InvalidTableBounds)` only |
| `segment_bytes(buf, phdr) -> Result<Vec<u8>, Error>` | equals `segment_bytes_spec`: exact `buf[p_offset .. p_offset + p_filesz]` slice; `Err(InvalidSegment)` iff the file extent does not fit in `buf` |

## Usage

```rust
use elf_parse::{parse_header, parse_program_headers, segment_bytes, PT_LOAD};

// buf is a full in-memory ELF64 little-endian image
let hdr = parse_header(buf).unwrap();     // magic, ELF64, LE, version all validated
let phdrs = parse_program_headers(buf, &hdr).unwrap(); // bounds + PT_LOAD checks

for ph in &phdrs {
    if ph.p_type == PT_LOAD {
        // p_offset + p_filesz <= buf.len() is validated by parse_program_headers;
        // segment_bytes returns Err(InvalidSegment) only if the extent does not fit
        let bytes = segment_bytes(buf, ph).unwrap();
    }
}
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```