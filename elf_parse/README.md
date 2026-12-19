# elf_parse

Formally verified zero-copy ELF64 header, program header, section header, and bounds-proved segment parser.

```
maraca add elf_parse
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- Bootloaders: load kernel images (`ET_EXEC`/`ET_REL`) by walking `PT_LOAD` segments.
- Kernels: loadable kernel modules (`.ko`) and vDSO parsing.
- Microkernels/hypervisors: validating untrusted guest or user binaries before mapping.
- Userspace loaders & debuggers: header inspection and section table access.

## Public API

| Item | Description |
| --- | --- |
| `PT_NULL`, `PT_LOAD`, `PT_DYNAMIC`, `PT_INTERP`, `PT_NOTE`, `PT_PHDR`, `PT_TLS` | segment type constants |
| `PF_X`, `PF_W`, `PF_R` | segment permission flags |
| `Error` | `TooShort`, `BadMagic`, `NotElf64`, `NotLittleEndian`, `UnsupportedVersion`, `InvalidTableBounds`, `InvalidSegment` |
| `Elf64Header` + `parse_header(&[u8])` | 64-byte ELF64 file header validation |
| `Elf64Phdr` + `parse_program_headers(&[u8], &hdr)` | program headers with segment bounds proofs |
| `Elf64Shdr` + `parse_section_headers(&[u8], &hdr)` | section headers with strict table bounds |
| `segment_bytes(&[u8], &phdr) -> Result<Vec<u8>, Error>` | copy validated segment file bytes |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`Elf64HeaderSize = 64`); every public function
is verified:

- `parse_header` ensures `Elf64HeaderSize ≤ length buf ∧ 64 ≤ h.e_ehsize` on every `Ok`.
- `parse_program_headers` / `parse_section_headers` ensure `length ps ≡ e_phnum` /
  `length ss ≡ e_shnum` — exact table counts with overflow-checked table offsets.
- Every `PT_LOAD` segment is proved to satisfy `p_filesz ≤ p_memsz` and
  `p_offset + p_filesz ≤ buf.len()` (checked arithmetic, no wrapping).
- `segment_bytes` ensures the returned slice has exactly `p_filesz` bytes.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let hdr = parse_header(&elf).unwrap();
assert_eq!(hdr.e_machine, 62);                    // EM_X86_64
let phdrs = parse_program_headers(&elf, &hdr).unwrap();
let image = segment_bytes(&elf, &phdrs[0]).unwrap();
map_kernel(image, hdr.e_entry);
```

## License

Apache-2.0. See [LICENSE](LICENSE).