# fastrand

**100% mathematically spec-verified** fast non-cryptographic randomness: the Wyrand PRNG, Lemire bounded sampling, Fisher–Yates shuffle, and the RFC 8439 ChaCha20 block function:

| | |
|---|---|
| Verification | **100% `full_spec` (8/8)** — every public function proved bit-for-bit equal to the exact mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (8/8, `maraca shake --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add fastrand
```

```toml
[dependencies]
fastrand = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: Wyrand multipliers `WYRAND_ADD = 0xA076_1D64_78BD_642F`, `WYRAND_XOR = 0xE703_7ED1_A0B4_28DB`; ChaCha20 rounds fixed at RFC 8439 §2.3 (10 double-rounds = 20 rounds).

| Function | Proven property |
|---|---|
| `Rng::with_seed(seed)` | internal state ≡ `seed` — deterministic, seed-reproducible streams |
| `next_u64(&mut self) -> u64` | equals `wyrand_val`: `s += ADD; t = (s * (s ^ XOR)) mod 2^128; return hi32(t) ^ lo32(t)`; state advances per `wyrand_next_state` |
| `next_u32(&mut self) -> u32` | equals `wyrand_u32`: the top 32 bits of one Wyrand word |
| `next_bool(&mut self) -> bool` | equals `wyrand_bool`: the least-significant bit of a Wyrand word |
| `next_u64_bounded(&mut self, bound) -> u64` | equals `wyrand_bounded_val`: Lemire rejection-free bounded sampling — **proved `result < bound`** (requires `bound ≥ 1`) |
| `fill_bytes(&mut self, dst)` | equals `fill_bytes_spec`: full little-endian 8-byte-word fill with an exact tail |
| `shuffle_u64(&mut self, slice)` | equals `shuffle_spec`: exact Fisher–Yates — permutation is a bijection, multiset of elements preserved |
| `chacha20_block(key, counter, nonce) -> [u32; 16]` | equals `chacha20_block_spec`: the exact RFC 8439 §2.3 ChaCha20 quarter-round network + feed-forward, verified against the official §2.3.2 vector |

## Usage

```rust
use fastrand::{chacha20_block, Rng};

// Deterministic Wyrand stream with Lemire-bounded sampling
let mut rng = Rng::with_seed(0x1234_5678_9ABC_DEF0);
let mut sum: u64 = 0;
for _ in 0..10 {
    sum += rng.next_u64_bounded(97); // proved: always < 97
}
assert!(sum < 970);

// Fisher–Yates: contents preserved, order changed
let mut arr: [u64; 10] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
rng.shuffle_u64(&mut arr);
assert_eq!(arr.iter().sum::<u64>(), 45);

// RFC 8439 §2.3.2 official ChaCha20 block test vector
let key: [u32; 8] = [0x0302_0100, 0x0706_0504, 0x0B0A_0908, 0x0F0E_0D0C,
                     0x1312_1110, 0x1716_1514, 0x1B1A_1918, 0x1F1E_1D1C];
let nonce: [u32; 3] = [0x0900_0000, 0x4A00_0000, 0x0000_0000];
let block = chacha20_block(key, 1, nonce);
assert_eq!(block[0], 0xE4E7_F110);
assert_eq!(block[1], 0x1559_3BD1);
assert_eq!(block[14], 0xE883_D0CB);
assert_eq!(block[15], 0x4E3C_50A2);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (8/8)
maraca audit                       # 100% full_spec (8/8), 0 axioms, 0 proof holes
```