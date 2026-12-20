# adler32

Formally verified RFC 1950 Adler-32 checksum, incremental hasher, O(1) parallel `adler32_combine`, and O(1) rsync-style rolling-window `adler32_roll`. Zero heap allocations, zero `unsafe`.

| | |
|---|---|
| Version | `0.1.0` |
| Verification | **8/8 `full_spec`** — every public function proved equal to the exact RFC 1950 spec in `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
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

Sum halves stay strictly below `MOD_ADLER = 65521` at every step (proved by inductive `ensures`).

| Function | Proven property |
|---|---|
| `Adler32::new() -> Adler32` | exact initial state `s1 = 1, s2 = 0` |
| `Adler32::update(data)` | exact `adler_fold_s1`/`adler_fold_s2` fold of both halves; invariant `s1, s2 < 65521` preserved |
| `Adler32::finalize() -> u32` | equals `pack_adler_spec`: exact `s2 * 65536 + s1` packing |
| `adler32_update(prev, data) -> u32` | equals `adler32_update_spec`: unpack-and-continue from a packed checksum |
| `adler32(data) -> u32` | equals `adler32_spec`: full RFC 1950 checksum |
| `adler32_bytes_be(data) -> [u8; 4]` | equals `adler32_bytes_be_spec`: exact big-endian zlib-trailer encoding |
| `adler32_combine(a1, a2, len2) -> u32` | equals `adler32_combine_spec`: O(1) exact `adler32(A ++ B)` from halves and `len2` |
| `adler32_roll(adler, win_len, out_byte, in_byte) -> u32` | equals `adler32_roll_spec`: O(1) exact rsync-style sliding-window update |

## Usage

RFC 1950 reference vectors plus combine/roll identities (in-crate `#[test]`):

```rust
use adler32::{adler32, adler32_bytes_be, adler32_combine, adler32_roll, Adler32};

assert_eq!(adler32(b""), 0x0000_0001);
assert_eq!(adler32(b"abc"), 0x024d_0127);
assert_eq!(adler32(b"Wikipedia"), 0x11e6_0398);
assert_eq!(adler32_bytes_be(b"Wikipedia"), [0x11, 0xe6, 0x03, 0x98]);

let mut h = Adler32::new();
h.update(b"Wiki");
h.update(b"pedia");
assert_eq!(h.finalize(), 0x11e6_0398);

// O(1) parallel combine
let a1 = adler32(b"Hello, ");
let a2 = adler32(b"World!");
assert_eq!(adler32_combine(a1, a2, 6), adler32(b"Hello, World!"));

// O(1) rsync-style rolling window
let w1 = adler32(b"abcd");
assert_eq!(adler32_roll(w1, 4, b'a', b'e'), adler32(b"bcde"));
```

## Verify

```sh
maraca audit                    # 8/8 full_spec, PASSED ✓
```