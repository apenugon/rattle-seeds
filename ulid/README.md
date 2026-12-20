# ulid

Formally verified ULID (Crockford Base32, 26-char lexicographically sortable 128-bit ID) encoder, strict decoder, timestamp extractor, and 80-bit monotonic incrementer. Every Base32 symbol — including the case-insensitive `O/o→0` and `I/i/L/l→1` folds — is exact. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (7/7)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (7/7, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]`; 3/3 unit tests passing |

## Install

```sh
maraca add ulid
```

```toml
[dependencies]
ulid = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The official 32-symbol Crockford alphabet (`0123456789ABCDEFGHJKMNPQRSTVWXYZ`) is defined exactly for encode and case-insensitive decode; the 128-bit layout is 48-bit BE timestamp + 16-bit `rand_hi` + 64-bit `rand_lo`, re-binned into 26 Base32 characters (`encode_ulid_spec`) and back with a strict `c0 < 8` overflow guard.

| Function | Proven property |
|---|---|
| `crockford_encode(v) -> Option<u8>` | equals `crockford_encode_spec`: `Some(char)` for `v < 32`, else `None` |
| `crockford_decode(b) -> Option<u8>` | equals `crockford_decode_spec`: case-insensitive symbol → value, `O→0`/`I,i,L,l→1` |
| `build_ulid(timestamp_ms, rand_hi, rand_lo) -> [u8; 16]` | equals `build_ulid_spec`: exact 48+16+64 big-endian layout |
| `timestamp_ms(u) -> u64` | equals `timestamp_ms_spec`: 48-bit BE timestamp extraction |
| `encode_ulid(u) -> [u8; 26]` | equals `encode_ulid_spec`: exact 26-char Crockford encoding |
| `decode_ulid(s) -> Option<[u8; 16]>` | equals `decode_ulid_spec`: strict 26-char decode, rejects bad length/chars/overflow |
| `increment_monotonic(u) -> Option<[u8; 16]>` | equals `inc_monotonic_spec`: 80-bit random-part bump, `None` on overflow |

## Usage

```rust
use ulid::{build_ulid, decode_ulid, encode_ulid, increment_monotonic, timestamp_ms};

// Lexicographically sortable: zero ULID and max ULID round-trip exactly
let zero = build_ulid(0, 0, 0);
assert_eq!(&encode_ulid(&zero), b"00000000000000000000000000");
assert_eq!(decode_ulid(b"00000000000000000000000000"), Some(zero));

let max = build_ulid(0x_FFFF_FFFF_FFFF, 0xFFFF, u64::MAX);
assert_eq!(&encode_ulid(&max), b"7ZZZZZZZZZZZZZZZZZZZZZZZZZ");

// Timestamp recovery and monotonic bump (timestamp preserved)
assert_eq!(timestamp_ms(&max), 0xFFFF_FFFF_FFFF);
assert!(increment_monotonic(&zero).is_some());
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (7/7)
maraca audit                       # 100% full_spec (7/7), 0 axioms, 0 proof holes
```