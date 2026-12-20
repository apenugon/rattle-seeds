# siphash

100% mathematically spec-verified SipHash-2-4 and SipHash-1-3 keyed pseudorandom hash functions (Aumasson & Bernstein) — zero-allocation, straight-line ARX rounds, bit-for-bit proved.

| | |
|---|---|
| Verification | **100% `full_spec` (8/8)** — every public function proved bit-for-bit equal to the exact SipHash spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (8/8, `maraca audit --mutate`) |
| Tests passed | **2** (`maraca verify`) |
| Runtime | zero `unsafe`, zero dependencies, every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add siphash
```

```toml
[dependencies]
siphash = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Exact SipHash-2-4 (2 compression rounds + 4 finalization rounds) and SipHash-1-3 (1+3) variants over the reference Aumasson & Bernstein ARX construction: `sipround` permutations, little-endian message loading, tail-word extraction, and byte-array / `u64` key entry points — all proved bit-for-bit identical to the mathematical spec.

| Function | Proven property |
|---|---|
| `sipround(v: [u64; 4]) -> [u64; 4]` | equals `sipround_spec`: exact ARX permutation (v0+=v1, v3^=v2, v2<<v3\|v2>>v3, etc.) |
| `load_le64(b: &[u8], off: usize) -> u64` | equals `load_le64_spec`: exact little-endian 8-byte load from offset |
| `tail_word(msg: &[u8], off: usize) -> u64` | equals `tail_word_spec`: final 8-byte word with length in high byte |
| `siphash24(k0, k1, msg) -> u64` | equals `siphash24_spec`: 2 compression + 4 finalization rounds, reference test vectors |
| `siphash13(k0, k1, msg) -> u64` | equals `siphash13_spec`: 1 compression + 3 finalization rounds |
| `siphash24_bytes(key: &[u8; 16], msg: &[u8]) -> u64` | equals `siphash24_bytes_spec`: little-endian key split → SipHash-2-4 |
| `siphash13_bytes(key: &[u8; 16], msg: &[u8]) -> u64` | equals `siphash13_bytes_spec`: little-endian key split → SipHash-1-3 |
| `siphash24_u64(k0, k1, x: u64) -> u64` | equals `siphash24_u64_spec`: hash a single `u64` (hashmap fast path) |

## Usage

```rust
use siphash::{siphash24_bytes, siphash24_u64, siphash13_bytes};

// Reference SipHash-2-4 test vectors (Aumasson & Bernstein, key = 00..0f)
let key: [u8; 16] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15];
assert_eq!(siphash24_bytes(&key, b""), 0x726fdb47dd0e0e31);

// Single u64 hash (hashmap fast path) equals 8-byte LE message: buf[0..8] = [0,1,2,3,4,5,6,7]
assert_eq!(siphash24_u64(0x0706_0504_0302_0100, 0x0f0e_0d0c_0b0a_0908, 0x0706_0504_0302_0100),
           0x93f5f5799a932462);

// SipHash-1-3 (faster, slightly weaker)
assert_eq!(siphash13_bytes(&key, b""), 0xabac0158050fc4dc);
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (8/8)
maraca audit                       # 100% full_spec (8/8), 0 axioms, 0 proof holes
```