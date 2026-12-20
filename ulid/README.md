# ulid

**100% mathematically spec-verified** ULID (Crockford Base32 26-character lexicographically sortable 128-bit ID) encoder, strict decoder, timestamp extractor, and 80-bit monotonic incrementer for Rattle — zero heap allocations, zero `unsafe`, zero axioms, zero proof holes, and **100.0%** AnTT proof-level mutants killed.

## Verification Certificate

- **Version:** `0.1.0` (zero dependencies)
- **Spec compliance:** `7/7 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Proof-level mutation testing:** `100.0%` mutants killed via `maraca shake --mutate`
- **Strictness:** Official Crockford Base32 (`O/o -> 0`, `I/i/L/l -> 1`, rejects `U/u`), rejects strings above 128-bit max (`7ZZZZZZZZZZZZZZZZZZZZZZZZZ`), and detects 80-bit monotonic overflow without corrupting the 48-bit timestamp.

## What Is Mathematically Proved (`specs/Lib.antt`)

| Function | Machine-Checked Spec |
|---|---|
| `crockford_encode(v) -> Option<u8>` | `result ≡ crockford_encode_spec v` (exact 32-char Crockford Base32 alphabet) |
| `crockford_decode(b) -> Option<u8>` | `result ≡ crockford_decode_spec b` (case-insensitive + `O/I/L` aliases) |
| `build_ulid(ts_ms, rand_hi, rand_lo) -> [u8; 16]` | `result ≡ build_ulid_spec ts_ms rand_hi rand_lo` |
| `timestamp_ms(u) -> u64` | `result ≡ timestamp_ms_spec u.now` (48-bit big-endian ms extraction) |
| `encode_ulid(u) -> [u8; 26]` | `result ≡ encode_ulid_spec u.now` (exact 26-char Crockford Base32 encoding) |
| `decode_ulid(s) -> Option<[u8; 16]>` | `result ≡ decode_ulid_spec s.now` (strict 26-char decoder rejecting `> 7ZZZ...`) |
| `increment_monotonic(u) -> Option<[u8; 16]>` | `result ≡ inc_monotonic_spec u.now` (exact 80-bit carry, `None` on overflow) |

## Usage

Current version `0.1.0`. Exact `maraca.toml` dependency snippet (`[dependencies]` is empty — zero deps):

```toml
[dependencies]
ulid = "^0.1.0"
```

```rust
use ulid::{build_ulid, encode_ulid, decode_ulid, increment_monotonic};

let u = build_ulid(1_700_000_000_000, 0x1234, 0x0102_0304_0506_0708);
let text = encode_ulid(&u);
assert_eq!(decode_ulid(&text), Some(u));
let next = increment_monotonic(&u).unwrap();
```
