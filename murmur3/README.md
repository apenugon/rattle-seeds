# murmur3

100% mathematically spec-verified MurmurHash3 (x86_32 and x64_128) non-cryptographic hash functions (Austin Appleby / SMHasher). Zero-allocation, bit-for-bit proved against official Appleby/Cassandra/Kafka reference vectors.

| | |
|---|---|
| Verification | **100% `full_spec`** — 6/6 functions proved against exact integer-arithmetic specs |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add murmur3
```

```toml
[dependencies]
murmur3 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Exact Little-Endian 32/64-bit loads from byte offsets, exact 32-bit and 64-bit Murmur3 mixing, exact x86_32 (seed + body blocks + finalization), exact x64_128 (two parallel lanes, 128-bit finalization, no tail zero-padding).

| Function | Proven property |
|---|---|
| `fmix32(h) -> u32` | equals exact 32-bit finalization (h ^= h>>16; h *= 0x85ebca6b; h ^= h>>13; h *= 0xc2b2ae35; h ^= h>>16) |
| `fmix64(k) -> u64` | equals exact 64-bit finalization (k ^= k>>33; k *= 0xff51afd7ed558ccd; k ^= k>>33; k *= 0xc4ceb9fe1a85ec53; k ^= k>>33) |
| `load_le32(b, off) -> u32` | equals exact Little-Endian 4-byte load from byte offset |
| `load_le64(b, off) -> u64` | equals exact Little-Endian 8-byte load from byte offset |
| `murmur3_32(data, seed) -> u32` | equals exact x86_32 variant: 4-byte blocks, 0x1b873593 multiply, 0xe6546b64 rotate, 3-byte tail zero-extend, finalization |
| `murmur3_128(data, seed) -> [u64;2]` | equals exact x64_128 variant: 16-byte blocks, two 64-bit lanes, 0xff51af... + 0xc4ce... multiplies, tail zero-extend |

## Usage

```rust
use murmur3::{murmur3_32, murmur3_128, fmix32};

// 32-bit hash (Kafka, Cassandra, SMHasher official)
let h = murmur3_32(b"", 0);
assert_eq!(h, 0); // empty with seed 0

let h2 = murmur3_32(b"hello", 42);
// 32-bit hash of "hello" with seed 42

// 128-bit hash (two lanes)
let [h1, h2] = murmur3_128(b"", 0);
assert_eq!(h1, 0);
assert_eq!(h2, 0);

// 128-bit with seed
let [h1, h2] = murmur3_128(b"test", 123);
// two 64-bit lanes

// Finalization mixing
let f = fmix32(0x12345678);
// h ^= h>>16; h *= 0x85ebca6b; h ^= h>>13; h *= 0xc2b2ae35; h ^= h>>16
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```