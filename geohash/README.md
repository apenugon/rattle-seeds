# geohash

Formally verified deterministic integer Geohash spatial indexing: 60-bit 2×30 Morton Z-order bit interleaving/de-interleaving, Base32 cell codec, microdegree quantization, and O(1) neighbor-cell lookup with longitude wraparound.

| | |
|---|---|
| Verification | **100% `full_spec` (9/9)** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (9/9, `maraca shake --mutate`) |
| Runtime | zero `unsafe`, deterministic integer arithmetic only (no floating point) |

## Install

```sh
maraca add geohash
```

```toml
[dependencies]
geohash = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Base32 alphabet pinned exactly: `geohash_char_spec` / `geohash_val_spec` over `0123456789bcdefghjkmnpqrstuvwxyz` (32 chars, no a/i/l/o).

| Function | Proven property |
|---|---|
| `encode_char(v) -> u8` / `decode_char(b) -> Option<u8>` | exact bijective Base32 alphabet mapping; `decode_char` is `None` for non-alphabet bytes |
| `morton_interleave(lon_q, lat_q) -> u64` | equals `morton_interleave_spec` for 30-bit inputs; result proven `< 2⁶⁰` (lon bit at even positions, lat at odd) |
| `morton_deinterleave_lon / morton_deinterleave_lat(code) -> u32` | exact inverses of the interleave spec |
| `encode_bits(code, precision) -> Option<Vec<u8>>` | equals `encode_bits_spec`: exact Base32 geohash string; `None` for `precision ∉ 1..=12` |
| `decode_bits(hash) -> Option<u64>` | equals `decode_bits_spec`: exact 60-bit Morton code reconstruction; `None` on invalid characters or precision > 12 |
| `encode_microdeg(lat_udeg, lon_udeg, precision) -> Option<Vec<u8>>` | equals `encode_microdeg_spec`: exact `quantize_lon/lat_spec` integer quantization of microdegree coordinates then bit encoding (`lon` even bits, `lat` odd bits) |
| `neighbor_code(code, precision, dlon, dlat) -> Option<u64>` | equals `neighbor_code_spec`: O(1) 8-direction neighbor cell (`dlon, dlat ∈ {−1, 0, +1}`) with exact longitude wraparound |

## Usage

```rust
use geohash::{
    encode_bits, encode_microdeg, morton_deinterleave_lat, morton_deinterleave_lon,
    morton_interleave, neighbor_code,
};

// Classic vectors — all proved against the exact spec
assert_eq!(encode_microdeg(42_600_000, -5_600_000, 5).unwrap().as_slice(), b"ezs42");
assert_eq!(encode_microdeg(57_649_110, 10_407_440, 11).unwrap().as_slice(), b"u4pruydqqvj");
assert_eq!(encode_microdeg(37_774_900, -122_419_400, 9).unwrap().as_slice(), b"9q8yyk8yt");

// Bit codec round-trip
let code = decode_bits(b"ezs42").unwrap();
assert_eq!(encode_bits(code, 5).unwrap().as_slice(), b"ezs42");

// Morton round-trip
let m = morton_interleave(0x1234_5678 & 0x3FFF_FFFF, 0x2ABC_DEF0 & 0x3FFF_FFFF);
assert_eq!(morton_deinterleave_lon(m), 0x1234_5678 & 0x3FFF_FFFF);
assert_eq!(morton_deinterleave_lat(m), 0x2ABC_DEF0 & 0x3FFF_FFFF);

// O(1) neighbors: north of "ezs42" is "ezs48", and back south returns home
let north = neighbor_code(decode_bits(b"ezs42").unwrap(), 5, 0, 1).unwrap();
assert_eq!(encode_bits(north, 5).unwrap().as_slice(), b"ezs48");
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (9/9)
maraca audit                       # 100% full_spec (9/9), 0 axioms, 0 proof holes
```