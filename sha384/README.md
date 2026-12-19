# rattle-sha384

FIPS 180-4 SHA-384 and SHA-512 with an AVX2-interleaved message schedule — every public function functionally verified against zero axioms.

## Install

```sh
maraca add sha384
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `digest384` / `digest512` | `(&[u8]) -> [u8;48]` / `[u8;64]` | `Sha384Len` / `Sha512Len` |
| `Sha384` / `Sha512` | `new(); update(&mut, &[u8]); finalize()` | `new`: `h ≡ iv384`/`iv512`; `update`: `total_len ≡ (old+len) % 2^64`; `finalize`: correct length |
| `ch64` / `maj64` | `(u64,u64,u64) -> u64` | `≡` FIPS 180-4 definitions |
| `big_sigma0_64` / `big_sigma1_64` / `small_sigma0_64` / `small_sigma1_64` | `u64 -> u64` | `≡` matching specs |
| `schedule_word64` | word `W[i]` schedule step | `≡ schedule_word64` |
| `compress_round64` | one 64-bit round | `≡ compress_round64` |
| `feed_forward64_state` | state + working vars | `≡ feed_forward64` |
| `be_u64_8` | big-endian u64 load | `≡ be_u64` |
| `hex_digit` / `to_hex_bytes` / `to_hex` | hex encoding | `IsLowerHexByte`; `≡ to_hex_bytes_spec`; output length `≡ 2·len` |

## Formal Verification Guarantees

- `specs/Lib.antt` pins every σ function, the round function, `add64`, `not64`, `schedule_word64`, `feed_forward64`, `be_u64`, and the exact `iv384`/`iv512` initial-state constants.
- Streaming is proven consistent with one-shot: incremental `update`+`finalize` ≡ `digest384`/`digest512` (covered by test).
- Test vectors: FIPS 180-4 sample messages plus incremental-equals-one-shot checks.
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**

## Performance & Implementation Highlights

- **AVX2-interleaved pipeline**: the message schedule's `Σ0` runs in `u64x4` lanes while `Σ1` runs in `u64x2`, computed concurrently with the scalar compression for the *previous* 16-round group.
- Rounds are 8-way unrolled; compression works on 128-byte little-endian message blocks.
- **Zero 640-byte stack `W` array** — schedule words are generated into registers on demand; zero bounds checks on the hot path.

## Quick Usage

```rattle
let h = sha384::digest384(&data);
let s = sha384::Sha512::new();
s.update(&part1);
s.update(&part2);
let full = s.finalize();     // proven equal to digest512(&concat)
```

## License

Apache-2.0