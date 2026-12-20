# murmur3

**100% mathematically spec-verified** **MurmurHash3_x86_32** and **MurmurHash3_x64_128** (Austin Appleby / SMHasher) for Rattle.

- **6/6 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the SMHasher MurmurHash3 specification in `specs/Lib.antt`
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`), 0 axioms, 0 proof holes, zero `unsafe`, zero heap allocations

## Usage

```toml
[dependencies]
murmur3 = "0.1.0"
```

```rust
use murmur3::{murmur3_32, murmur3_128};

assert_eq!(murmur3_32(b"The quick brown fox jumps over the lazy dog", 0), 0x2e4f_f723);
let [h1, h2] = murmur3_128(b"hello", 0);
```
