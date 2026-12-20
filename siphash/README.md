# siphash

Formally verified SipHash-2-4 and SipHash-1-3 keyed pseudorandom hash functions (Aumasson & Bernstein, 2012). Straight-line ARX rounds and every padded-block word are proved bit-for-bit against the reference. Zero-allocation, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (8/8)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add siphash
```

```toml
[dependencies]
siphash = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The ARX `sipround` permutation, little-endian block loads, the final padded tail word (`(len % 256) << 56 | remaining bytes LE`), state init, and finalization are each defined exactly (`sipround_spec`, `tail_word_spec`, `init_state_spec`, `finalize_state_spec`), then composed into the 2-4 and 1-3 variants.

| Function | Proven property |
|---|---|
| `sipround(v) -> [u64; 4]` | equals `sipround_spec`: one ARX permutation over the 4×64-bit state |
| `load_le64(b, off) -> u64` | equals `load_le64_spec`: exact 8-byte little-endian word load |
| `tail_word(msg, off) -> u64` | equals `tail_word_spec`: padded final block word with length byte |
| `siphash24(k0, k1, msg) -> u64` | equals `siphash24_spec`: SipHash-2-4 (c=2, d=4) |
| `siphash13(k0, k1, msg) -> u64` | equals `siphash13_spec`: SipHash-1-3 (c=1, d=3) |
| `siphash24_bytes(key, msg) -> u64` | equals `siphash24_bytes_spec`: 16-byte key → SipHash-2-4 |
| `siphash13_bytes(key, msg) -> u64` | equals `siphash13_bytes_spec`: 16-byte key → SipHash-1-3 |
| `siphash24_u64(k0, k1, x) -> u64` | equals `siphash24_u64_spec`: fast path for a single 64-bit LE integer |

## Usage

```rust
use siphash::{load_le64, siphash24_bytes, siphash24_u64};

// Reference test vector: key = 0x0706050403020100..0f
let key: [u8; 16] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15];
let buf = [0x00u8; 8];
assert_eq!(siphash24_bytes(&key, &buf), 0x726fdb47dd0e0e31);

// Single-integer fast path ≡ hashing its 8 little-endian bytes
let k0 = load_le64(&key, 0);
let k1 = load_le64(&key, 8);
assert_eq!(siphash24_u64(k0, k1, 0), 0x726fdb47dd0e0e31);
```

## Verify

```sh
maraca audit --level full_spec     # 100% full_spec (8/8), 0 axioms, 0 proof holes
```