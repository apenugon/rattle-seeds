# murmur3

100% mathematically spec-verified MurmurHash3 (x86_32 and x64_128) non-cryptographic hash functions (Austin Appleby / SMHasher). Zero-allocation, zero dependencies, bit-for-bit proved against official reference vectors in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (6/6)** — every public function proved equal to its exact spec |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 2 tests passed) |
| Proof mutation kill rate | **100%** (6/6 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`, zero allocation, `#[total]` |

## Install

```sh
maraca add murmur3
```

```toml
[dependencies]
murmur3 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `fmix32(h: u32) -> u32` | ≡ exact 32-bit finalization (`h ^= h>>16; h *= 0x85ebca6b; h ^= h>>13; h *= 0xc2b2ae35; h ^= h>>16`) |
| `fmix64(k: u64) -> u64` | ≡ exact 64-bit finalization (`k ^= k>>33; k *= 0xff51afd7ed558ccd; k ^= k>>33; k *= 0xc4ceb9fe1a85ec53; k ^= k>>33`) |
| `load_le32(b: &[u8], off: usize) -> u32` | ≡ exact little-endian 4-byte load from byte offset |
| `load_le64(b: &[u8], off: usize) -> u64` | ≡ exact little-endian 8-byte load from byte offset |
| `murmur3_32(data: &[u8], seed: u32) -> u32` | ≡ `murmur3_32_spec`: exact x86_32 (seed + 4-byte body blocks + tail + finalization) |
| `murmur3_128(data: &[u8], seed: u64) -> [u64; 2]` | ≡ `murmur3_128_spec`: exact x64_128 (two parallel lanes, 16-byte blocks, no tail zero-padding, 128-bit finalization) |

## Usage

```rust
use murmur3::{murmur3_32, murmur3_128};

// Official SMHasher vectors
assert_eq!(murmur3_32(b"", 0), 0x0000_0000);
assert_eq!(murmur3_32(b"hello", 0), 0x248b_fa47);
assert_eq!(murmur3_32(b"The quick brown fox jumps over the lazy dog", 0), 0x2e4f_f723);

let h = murmur3_128(b"hello", 0);
assert_eq!(h[0], 0xcbd8_a7b3_41bd_9b02);
assert_eq!(h[1], 0x5b1e_906a_48ae_1d19);
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (6/6), 0 axioms, 0 holes, 6/6 mutants killed
maraca verify           # VERIFIED ✔ — 2 tests passed, 0 proof holes
```