# elf_parse

**100% mathematically spec-verified** (`4/4 full_spec`) zero-copy ELF64 executable / kernel / module parser: header, program headers, section headers, and bounds-proved segment extraction — every parser is a two-sided `elim` on a spec-computed status tag in `specs/Lib.antt`.

## Highlights

- **Tag-exact error specs:** `parse_header`, `parse_program_headers`, and `parse_section_headers` are proved to return `Err` **iff** their spec tag (`elf_header_tag_spec`, `phdrs_tag_spec`, `shdrs_tag_spec`) says so — `TooShort`, `BadMagic`, `NotElf64`, `NotLittleEndian`, `UnsupportedVersion`, `InvalidTableBounds`, `InvalidSegment` — and every `Ok` field is proved byte-exact via `le16_spec`/`le32_spec`/`le64_spec` little-endian readers.
- **Bounds-proved segments:** `parse_program_headers` validates `e_phentsize >= 56` and table extent; `segment_bytes` is proved equal to `segment_bytes_spec` — `Ok` exactly when `p_offset + p_filesz <= buf.len()`.
- **Exact list lengths:** `Ok ps` implies `length ps == e_phnum` (resp. `e_shnum`) with per-entry field equalities for all `k < length`.
- **Total & panic-free:** every public function is `#[total]`; zero `unsafe`, zero dependencies.

## Install

```sh
maraca add elf_parse
```

```toml
[dependencies]
elf_parse = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_header(buf) -> Result<Elf64Header, Error>` | tag-exact validation of `\x7FELF`, ELFCLASS64, little-endian, version 1, `e_ehsize >= 64`; all 12 header fields byte-exact |
| `parse_program_headers(buf, hdr) -> Result<Vec<Elf64Phdr>, Error>` | `length == e_phnum`; `e_phentsize >= 56` and in-bounds table, else `InvalidTableBounds`; `PT_LOAD` segments validated `p_filesz <= p_memsz`, `p_offset + p_filesz <= buf.len()`; per-entry fields byte-exact |
| `parse_section_headers(buf, hdr) -> Result<Vec<Elf64Shdr>, Error>` | `length == e_shnum`; `e_shentsize >= 64` and in-bounds table; per-entry fields byte-exact |
| `segment_bytes(buf, phdr) -> Result<Vec<u8>, Error>` | equals `segment_bytes_spec`: `Ok(bs)` iff slice in bounds, else `InvalidSegment` |

## Error taxonomy

`TooShort`, `BadMagic`, `NotElf64`, `NotLittleEndian`, `UnsupportedVersion`, `InvalidTableBounds`, `InvalidSegment`.

## Usage

```rust
use elf_parse::{parse_header, parse_program_headers, segment_bytes, Error};

let hdr = parse_header(buf).unwrap();          // magic/class/endianness checked
let phdrs = parse_program_headers(buf, &hdr).unwrap();

for ph in &phdrs {
    if ph.p_type == 1 /* PT_LOAD */ {
        let bytes = segment_bytes(buf, ph).unwrap(); // bounds-proved
        assert_eq!(bytes.len() as u64, ph.p_filesz);
    }
}
```

## Verify

```sh
maraca audit                # 100% full_spec (4/4), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 1/1 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (3/3)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).