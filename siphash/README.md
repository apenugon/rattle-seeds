# siphash

**100% mathematically spec-verified** **SipHash-2-4** and **SipHash-1-3** keyed pseudorandom hash functions (Jean-Philippe Aumasson & Daniel J. Bernstein, 2012) for Rattle.

- **8/8 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the official SipHash-2-4 & SipHash-1-3 specification in `specs/Lib.antt`
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`), 0 axioms, 0 proof holes, zero `unsafe`, zero heap allocations
- Verified against the official Aumasson & Bernstein Appendix A reference test vectors (`len = 0, 1, 7, 8, 15, 16, 63`) for both SipHash-2-4 and SipHash-1-3

## Usage

```toml
[dependencies]
siphash = "0.1.0"
```

```rust
use siphash::{siphash24, siphash13, siphash24_bytes, siphash24_u64};

let key: [u8; 16] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15];
let h = siphash24_bytes(&key, b"hello world");
let fast_u64 = siphash24_u64(0x0706050403020100, 0x0f0e0d0c0b0a0908, 42);
```
