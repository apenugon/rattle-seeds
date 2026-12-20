# xxhash

**100% mathematically spec-verified** high-speed non-cryptographic hashes: 4-lane parallel 32-byte stripe XXH64 (exact Cyan4973 reference), FxHash64 (`rustc-hash` style), and FNV-1a (32/64-bit). Zero heap allocations, zero `unsafe`.

| | |
|---|---|
| Version | `0.2.0` |
| Verification | **6/6 `full_spec`** — every public function proved equal to the exact 64-bit modular-arithmetic spec in `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (6/6, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` |
| Test vectors | official Cyan4973 XXH64 + IETF FNV-1a reference vectors (in-crate `#[test]`) |

## Install

```sh
maraca add xxhash
```

```toml
[dependencies]
xxhash = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `xxh64_round(acc, input) -> u64` | equals `xxh64_round_spec`: exact `rotl64(acc + input * P2, 31) * P1` round |
| `xxh64_avalanche(h) -> u64` | equals `xxh64_avalanche_spec`: exact bijective final bit-mix (`>>33`/`>>29`/`>>32` xor-shift-multiply cascade) |
| `xxh64(input, seed) -> u64` | equals `xxh64_spec`: full Cyan4973 XXH64 — 4-lane stripe accumulation + lane merge, 8-byte chunks, 4-byte tail, byte tail, avalanche |
| `fxhash64(input) -> u64` | equals `fxhash64_spec`: rustc-hash style word-at-a-time FxHash with rotate-5/xor/multiply folding |
| `fnv1a_32(input) -> u32` | equals `fnv1a_32_spec`: exact FNV-1a 32-bit prime/offset-basis fold |
| `fnv1a_64(input) -> u64` | equals `fnv1a_64_spec`: exact FNV-1a 64-bit prime/offset-basis fold |

## Usage

Official Cyan4973 + IETF reference test vectors (in-crate `#[test]`):

```rust
use xxhash::{xxh64, fnv1a_32, fnv1a_64, fxhash64};

assert_eq!(xxh64(b"", 0), 0xEF46_DB37_51D8_E999);
assert_eq!(xxh64(b"Nobody inspects the spammish repetition", 0),
           0xFBCE_A83C_8A37_8BF1);

assert_eq!(fnv1a_32(b"foobar"), 0xbf9c_f968);
assert_eq!(fnv1a_64(b"foobar"), 0x8594_4171_f739_67e8);

assert_eq!(fxhash64(b""), 0);
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (6/6)
maraca audit                       # 6/6 full_spec, PASSED ✓
```