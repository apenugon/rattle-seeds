# siphash

**100% mathematically spec-verified** SipHash-2-4 and SipHash-1-3 keyed pseudorandom functions (Aumasson & Bernstein, 2012) — straight-line ARX, zero allocations:

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the official SipHash-2-4 & SipHash-1-3 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero heap allocations; every function `#[total]` |

## Install

```sh
maraca add siphash
```

```toml
[dependencies]
siphash = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: the four initialization constants `0x736F_6D65_7073_6575`, `0x646F_7261_6E64_6F6D`, `0x6C79_6765_6E65_7261`, `0x7465_6462_7974_6573`; SipRound rotations (13/16/17/21/32); finalization pads the length byte with `0xFF`; SipHash-2-4 = 2 compression rounds/word + 4 finalization rounds, SipHash-1-3 = 1 + 3.

| Function | Proven property |
|---|---|
| `sipround(v: [u64; 4]) -> [u64; 4]` | equals `sipround_spec`: the exact single SipRound ARX permutation in 64-bit modular arithmetic |
| `load_le64(b, off) -> u64` | equals `load_le64_spec`: exact 8-byte little-endian word load |
| `tail_word(msg, off) -> u64` | equals `tail_word_spec`: the padded final block `((len % 256) << 56) | remaining bytes LE` |
| `siphash24(k0, k1, msg) -> u64` | equals `siphash24_spec`: full SipHash-2-4 — init state, block absorption, tail absorption, finalization |
| `siphash13(k0, k1, msg) -> u64` | equals `siphash13_spec`: full SipHash-1-3 with the same structure at 1/3 round counts |
| `siphash24_bytes(key: &[u8; 16], msg) -> u64` | equals `siphash24_bytes_spec`: `siphash24` with keys loaded via the proved LE loader |
| `siphash13_bytes(key: &[u8; 16], msg) -> u64` | equals `siphash13_bytes_spec`: `siphash13` with keys loaded via the proved LE loader |
| `siphash24_u64(k0, k1, x) -> u64` | equals `siphash24_u64_spec`: the fast 8-byte-message path — one word + the canonical `(8 << 56)` tail |

## Usage

```rust
use siphash::{siphash13_bytes, siphash24_bytes, siphash24_u64};

// Official Aumasson & Bernstein Appendix A vectors, key = 0..15
let key: [u8; 16] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15];
assert_eq!(siphash24_bytes(&key, &[]), 0x726F_DB47_DD0E_0E31);
assert_eq!(siphash24_bytes(&key, &[0]), 0x74F8_39C5_93DC_67FD);
assert_eq!(siphash24_bytes(&key, &key[..8]), 0x93F5_F579_9A93_2462);
let buf: [u8; 63] = [
    0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15,
    16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31,
    32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47,
    48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62,
];
assert_eq!(siphash24_bytes(&key, &buf[..63]), 0x958A_324C_EB06_4572);

// SipHash-1-3 variants
assert_eq!(siphash13_bytes(&key, &[]), 0xABAC_0158_050F_C4DC);

// Fast path: hashing one u64 == hashing its 8 LE bytes
let w: u64 = u64::from_le_bytes([0, 1, 2, 3, 4, 5, 6, 7]);
assert_eq!(
    siphash24_u64(0x0706_0504_0302_0100, 0x0F0E_0D0C_0B0A_0908, w),
    0x93F5_F579_9A93_2462
);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```