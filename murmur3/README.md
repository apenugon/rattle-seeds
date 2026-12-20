# murmur3

**100% mathematically spec-verified** **MurmurHash3_x86_32** and **MurmurHash3_x64_128** (Austin Appleby / SMHasher) for Rattle.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact 32/64-bit modular-arithmetic spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero heap allocations |

## Install

```sh
maraca add murmur3
```

```toml
[dependencies]
murmur3 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

All modular arithmetic (`add32`/`mul32`/`rotl32`, `add64`/`mul64`/`rotl64`) is modeled exactly, including little-endian block loads.

| Function | Proven property |
|---|---|
| `fmix32(h) -> u32` | equals `fmix32_spec`: exact 32-bit finalization mix (`h ^= h >> 16; h *= 0x85eb_ca63; h ^= h >> 13; h *= 0xc4ce_b9fe; h ^= h >> 16`) |
| `fmix64(k) -> u64` | equals `fmix64_spec`: exact 64-bit finalization mix |
| `load_le32(b, off) -> u32` | exact little-endian 4-byte load `load_le32_spec` |
| `load_le64(b, off) -> u64` | exact little-endian 8-byte load `load_le64_spec` |
| `murmur3_32(data, seed) -> u32` | equals `murmur3_32_spec`: exact 4-byte block mixing (`m32_block_step`), tail handling, and `fmix32` finalization |
| `murmur3_128(data, seed) -> [u64; 2]` | equals `murmur3_128_spec`: exact 16-byte block mixing with constants `C1`/`C2` for both halves, tail handling, and `fmix64` finalization of both `h1`/`h2` |

## Usage

```rust
use murmur3::{murmur3_32, murmur3_128};

// Official SMHasher check vectors
assert_eq!(murmur3_32(b"", 0), 0x0000_0000);
assert_eq!(murmur3_32(b"", 1), 0x514e_28b7);
assert_eq!(murmur3_32(b"hello", 42), 0xe2db_d2e1);

let h = murmur3_128(b"hello", 0);
assert_eq!(h[0], 0xcbd8_a7b3_41bd_9b02);
assert_eq!(h[1], 0x5b1e_906a_48ae_1d19);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```