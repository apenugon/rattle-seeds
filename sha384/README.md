# sha384

Formally verified FIPS 180-4 SHA-384 and SHA-512 cryptographic hash library with AVX2 `u64x4`/`u64x2` message-schedule acceleration and end-to-end AnTT mathematical spec compliance (`21/21 full_spec`).

| | |
|---|---|
| Policy | `full_spec` |
| Verification | **21/21 `full_spec` — Fully Spec-Verified** |
| Proof mutation | **18/18 mutants killed (100.0%) ✔** (`maraca shake --mutate`) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; AVX2 `u64x4`/`u64x2` message schedule + 80-round unrolled compression |

## Install

```sh
maraca add sha384
```

```toml
[dependencies]
sha384 = "0.4.0"
```

## Proven API (`specs/Lib.antt`)

Every public function and streaming method carries a machine-checked AnTT `ensures` contract proving exact bit-for-bit equivalence to the FIPS 180-4 SHA-384/SHA-512 mathematical specification in `specs/Lib.antt` across all inputs:

| Function / Method | Proven property |
|---|---|
| `ch64`, `maj64`, `big_sigma0_64`, `big_sigma1_64`, `small_sigma0_64`, `small_sigma1_64` | exact FIPS 180-4 §4.1.3 64-bit bitwise functions |
| `schedule_word64`, `compress_round64`, `feed_forward64_state` | exact FIPS 180-4 §6.4.2 recurrence, round state transition, and feed-forward |
| `be_u64_8` | exact big-endian 64-bit word assembly |
| `Sha384::new`, `Sha512::new` | exact FIPS 180-4 §5.3.4 / §5.3.5 initial hash states (`iv384`, `iv512`) |
| `Sha384::update`, `Sha512::update` | exact mod-`2^64` total byte counter update + zero-copy 128-byte block compression |
| `Sha384::finalize`, `Sha512::finalize` | exact FIPS 180-4 §5.1.2 128-bit length padding & finalization (`sha384_finalize_spec` / `sha512_finalize_spec`) |
| `digest384(data: &[u8]) -> [u8; 48]` | exact end-to-end FIPS 180-4 SHA-384 digest (`sha384_spec data.now`) |
| `digest512(data: &[u8]) -> [u8; 64]` | exact end-to-end FIPS 180-4 SHA-512 digest (`sha512_spec data.now`) |
| `hex_digit`, `to_hex_bytes`, `to_hex` | exact lowercase hex encoding (`to_hex_bytes_spec`) + proven UTF-8 validity |

## Usage

```rust
use sha384::{Sha384, Sha512, digest384, digest512, to_hex};

let d384 = digest384(b"abc");
assert_eq!(d384.len(), 48);

let mut h = Sha512::new();
h.update(b"hello ");
h.update(b"world");
let hex = to_hex(h.finalize().as_slice());
assert_eq!(hex.len(), 128);
```

## Verify

```sh
maraca audit --level full_spec     # 21/21 full_spec, 0 axioms, 0 proof holes
maraca shake --mutate              # 18/18 mutants killed (100.0%)
```

## License

Apache-2.0
