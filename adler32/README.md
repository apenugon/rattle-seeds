# adler32

**100% mathematically spec-verified** RFC 1950 **Adler-32** checksum, incremental `Adler32` hasher, O(1) parallel `adler32_combine`, and O(1) rsync-style rolling window `adler32_roll` for Rattle.

- **9/9 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the RFC 1950 mathematical specification in `specs/Lib.antt`
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`), 0 axioms, 0 proof holes, zero `unsafe`, zero heap allocations

## Usage

```toml
[dependencies]
adler32 = "0.1.0"
```

```rust
use adler32::{adler32, adler32_combine, adler32_roll, Adler32};

assert_eq!(adler32(b"Wikipedia"), 0x11e6_0398);

let a1 = adler32(b"Hello, ");
let a2 = adler32(b"World!");
assert_eq!(adler32_combine(a1, a2, 6), adler32(b"Hello, World!"));

let w1 = adler32(b"abcd");
assert_eq!(adler32_roll(w1, 4, b'a', b'e'), adler32(b"bcde"));
```
