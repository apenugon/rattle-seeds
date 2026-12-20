# adler32

**100% mathematically spec-verified** RFC 1950 **Adler-32** checksum, incremental `Adler32` hasher, O(1) parallel `adler32_combine`, and O(1) rsync-style rolling window `adler32_roll` for Rattle.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the RFC 1950 §9 mathematical specification in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero heap allocations |

## Install

```sh
maraca add adler32
```

```toml
[dependencies]
adler32 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Every function's `ensures` contract pins its result to the exact RFC 1950 mathematical spec function listed here.

| Function | Proven property |
|---|---|
| `adler32(data: &[u8]) -> u32` | bit-for-bit equal to `adler32_spec`: RFC 1950 byte-by-byte fold `s1' = (s1 + b) mod 65521`, `s2' = (s2 + s1') mod 65521` from `s1 = 1`, packed as `s2·2¹⁶ + s1` |
| `adler32_update(prev: u32, data: &[u8]) -> u32` | incremental fold `adler32_update_spec`: continues from a packed `(s1, s2)` state extracted from `prev` |
| `adler32_bytes_be(data: &[u8]) -> [u8; 4]` | exact RFC 1950 zlib-trailer big-endian 4-byte wire encoding `adler32_bytes_be_spec` |
| `adler32_combine(a1, a2, len2) -> u32` | equals `adler32_combine_spec`: O(1) `adler32(A ++ B)` from the two half checksums and `len(B)`, all in `mod 65521` arithmetic |
| `adler32_roll(adler, win_len, out_byte, in_byte) -> u32` | equals `adler32_roll_spec`: O(1) rsync-style slide of a fixed window removing `out_byte`, appending `in_byte` |

## Usage

```rust
use adler32::{adler32, adler32_combine, adler32_roll, Adler32};

assert_eq!(adler32(b"Wikipedia"), 0x11e6_0398);

let a1 = adler32(b"Hello, ");
let a2 = adler32(b"World!");
assert_eq!(adler32_combine(a1, a2, 6), adler32(b"Hello, World!"));

let w1 = adler32(b"abcd");
assert_eq!(adler32_roll(w1, 4, b'a', b'e'), adler32(b"bcde"));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```