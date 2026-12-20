# adler32

Formally verified RFC 1950 Adler-32 checksum, incremental hasher, O(1) parallel `adler32_combine`, and O(1) rsync-style rolling-window `adler32_roll` for Rattle. Zero heap allocations, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to the exact RFC 1950 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add adler32
```

```toml
[dependencies]
adler32 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

RFC 1950 Section 9 exact math: `MOD_ADLER = 65521`, `s1 = (s1 + b) % 65521`, `s2 = (s2 + s1) % 65521`; incremental state and O(1) combine/roll pinned exactly.

| Function | Proven property |
|---|---|
| `Adler32::new() -> Adler32` | exact initial state `s1 = 1, s2 = 0` |
| `Adler32::update(data)` | equals `adler_fold_s1/s2`: RFC 1950 byte-by-byte fold |
| `Adler32::finalize() -> u32` | equals `pack_adler_spec`: `s2 * 65536 + s1` |
| `adler32_update(prev, data) -> u32` | equals `adler32_update_spec`: incremental update from prior checksum |
| `adler32(data) -> u32` | equals `adler32_spec`: complete one-shot RFC 1950 checksum |
| `adler32_bytes_be(data) -> [u8; 4]` | equals `adler32_bytes_be_spec`: RFC 1950 big-endian 4-byte wire encoding |
| `adler32_combine(a1, a2, len2) -> u32` | equals `adler32_combine_spec`: O(1) parallel `adler32(A ++ B)` |
| `adler32_roll(adler, win_len, out_byte, in_byte) -> u32` | equals `adler32_roll_spec`: O(1) rsync-style rolling window |

## Usage

```rust
use adler32::{Adler32, adler32, adler32_combine, adler32_roll, adler32_update, adler32_bytes_be};

// RFC 1950 vectors
assert_eq!(adler32(b""), 0x0000_0001);
assert_eq!(adler32(b"a"), 0x0062_0062);
assert_eq!(adler32(b"abc"), 0x024d_0127);
assert_eq!(adler32(b"123456789"), 0x091e_01de);

// Big-endian wire encoding
let be = adler32_bytes_be(b"Wikipedia");
assert_eq!(be, [0x11, 0xe6, 0x03, 0x98]);

// Incremental hasher
let mut h = Adler32::new();
h.update(b"Wiki");
h.update(b"pedia");
assert_eq!(h.finalize(), 0x11e6_0398);

// O(1) parallel combine: adler32(A ++ B) from adler32(A), adler32(B), len(B)
let a1 = adler32(b"Hello, ");
let a2 = adler32(b"World!");
assert_eq!(adler32_combine(a1, a2, 6), adler32(b"Hello, World!"));

// O(1) rolling window: drop 'a' from front, append 'e'
let w1 = adler32(b"abcd");
assert_eq!(adler32_roll(w1, 4, b'a', b'e'), adler32(b"bcde"));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```