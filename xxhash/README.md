# xxhash

**100% mathematically spec-verified** high-speed non-cryptographic hash functions:

- **XXH64** — 4-lane parallel 32-byte stripe accumulator, exact Cyan4973 reference spec
- **FxHash64** — `rustc-hash` 64-bit word-at-a-time hash
- **FNV-1a** — 32-bit and 64-bit

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact 64-bit modular-arithmetic spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero heap allocations |

## Install

```sh
maraca add xxhash
```

```toml
[dependencies]
xxhash = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: `PRIME64_1 = 0x9E37_79B1_85EB_CA87`, `PRIME64_2 = 0xC2B2_AE3D_27D4_EB4F`, `PRIME64_3/4/5`, `FX_K = 0x517c_c1b7_2722_0a95`, `FNV32_OFFSET/PRIME`, `FNV64_OFFSET/PRIME`.

| Function | Proven property |
|---|---|
| `xxh64_round(acc, input) -> u64` | equals `xxh64_round_spec`: `rotl(acc + input * P64_2, 31) * P64_1` in exact 64-bit modular arithmetic |
| `xxh64_avalanche(h) -> u64` | equals `xxh64_avalanche_spec`: the exact `h ^= h >> 33; h *= P64_2; h ^= h >> 29; h *= P64_3; h ^= h >> 32` finalization avalanche |
| `xxh64(input, seed) -> u64` | equals `xxh64_spec`: full Cyan4973 XXH64 — 4-lane stripe accumulation, 8/4-byte chunks, length tail, lane combining, and avalanche |
| `fxhash64(input) -> u64` | equals `fxhash64_spec`: FxHash 64 word-at-a-time fold `h = (rotl(h, 5) ^ word) * FX_K`, with the exact 4/2/1-byte tail handling |
| `fnv1a_32(input) -> u32` | equals `fnv1a_32_spec`: exact FNV-1a byte fold from offset basis `0x811c_9dc5` with prime `0x0100_0193` |
| `fnv1a_64(input) -> u64` | equals `fnv1a_64_spec`: exact FNV-1a 64 fold from `0xcbf2_9ce4_8422_2325` with prime `0x0000_0100_0000_01b3` |

## Usage

```rust
use xxhash::{fnv1a_64, xxh64};

// Official XXH64 reference vectors
assert_eq!(xxh64(b"", 0), 0xEF46_DB37_51D8_E999);
assert_eq!(xxh64(b"", 0x9E37_79B1), 0xAC75_FDA2_929B_17EF);
assert_eq!(
    xxh64(b"Nobody inspects the spammish repetition", 0),
    0xFBCE_A83C_8A37_8BF1
);

// FNV-1a 64 of the empty string is the offset basis
assert_eq!(fnv1a_64(b""), 0xcbf2_9ce4_8422_2325);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```