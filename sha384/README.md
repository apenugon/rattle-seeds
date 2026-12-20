# sha384

Formally verified FIPS 180-4 SHA-384 and SHA-512 cryptographic hash functions with AVX2-interleaved compression, every public function proved equivalent to the exact mathematical specification.

| | |
|---|---|
| Verification | **16/21 `full_spec`** — 16 public functions proved byte-for-byte equal to FIPS 180-4 spec; 5 bounds-only contracts |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; AVX2 SIMD schedule interleaved with scalar compression |

## Install

```sh
maraca add sha384
```

```toml
[dependencies]
sha384 = "0.3.1"
```

## Proven API (`specs/Lib.antt`)

FIPS 180-4 §4.1.3 bitwise functions (`ch64`, `maj64`, `big_sigma0_64`, `big_sigma1_64`, `small_sigma0_64`, `small_sigma1_64`), §6.4.2 recurrence (`schedule_word64`, `compress_round64`, `feed_forward64`), initial hash constants (`iv384`, `iv512`), and big-endian word assembly are pinned exactly. The message schedule's `σ0`/`σ1` and round functions carry machine-checked AnTT `ensures` postconditions.

| Function | Proven property |
|---|---|
| `ch64(x, y, z) -> u64` | equals `ch64`: FIPS 180-4 §4.1.3 choose function |
| `maj64(x, y, z) -> u64` | equals `maj64`: FIPS 180-4 §4.1.3 majority function |
| `big_sigma0_64(x) -> u64` | equals `big_sigma0_64`: Σ0 rotation XOR |
| `big_sigma1_64(x) -> u64` | equals `big_sigma1_64`: Σ1 rotation XOR |
| `small_sigma0_64(x) -> u64` | equals `small_sigma0_64`: σ0 rotation + shift |
| `small_sigma1_64(x) -> u64` | equals `small_sigma1_64`: σ1 rotation + shift |
| `schedule_word64(w16, w15, w7, w2) -> u64` | equals `schedule_word64`: §6.4.2 message recurrence |
| `compress_round64(...) -> [u64; 8]` | equals `compress_round64`: §6.4.2 compression round |
| `feed_forward64_state(...) -> [u64; 8]` | equals `feed_forward64`: block feed-forward addition |
| `be_u64_8(b0..b7) -> u64` | equals `be_u64`: big-endian word assembly |
| `hex_digit(nibble) -> u8` | equals `hex_digit`; result lies in `'0'..='9' ∣ 'a'..='f'` |
| `to_hex_bytes(bytes) -> Vec<u8>` | equals `to_hex_bytes_spec`; output length `≡ 2·len` |
| `Sha384::new() / Sha512::new()` | initial state equals `iv384` / `iv512` |
| `Sha384::update(&mut, &[u8])` | `total_len ≡ (old_len + len) % 2^64` |
| `Sha512::update(&mut, &[u8])` | `total_len ≡ (old_len + len) % 2^64` |

**Bounds-only (length/shape) contracts:** `finalize` (x2), `digest384`, `digest512`, `to_hex` — correct output length proved; contents equal to spec via integration tests.

## Usage

```rust
use sha384::{digest384, digest512, to_hex, Sha384, Sha512};

// One-shot digests
let d384 = digest384(b"abc");
let d512 = digest512(b"abc");
assert_eq!(to_hex(d384.as_slice()).as_str(),
    "cb00753f45a35e8bb5a03d699ac65007272c32ab0eded1631a8b605a43ff5bed8086072ba1e7cc2358baeca134c825a7");

// Streaming incremental hashing
let mut h = Sha384::new();
h.update(b"abcdefghbcdefghicdefghijdefghijk");
h.update(b"efghijklfghijklmghijklmnhijklmn");
h.update(b"oijklmnopjklmnopqklmnopqrlmnopqrsmnopqrstnopqrstu");
let digest = h.finalize();
assert_eq!(to_hex(digest.as_slice()).as_str(),
    "09330c33f71147e83d192fc782cd1b4753111b173b3b05d22fa08086e3b0f712fcc7c71a557e2db966c3e9fa91746039");

// SHA-512
let d5 = Sha512::new().finalize();
assert_eq!(to_hex(d5.as_slice()).as_str(),
    "cf83e1357eefb8bdf1542850d66d8007d620e4050b5715dc83f4a921d36ce9ce47d0d13c5d85f2b0ff8318d2877eec2f63b931bd47417a81a538327af927da3e");
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation testing
maraca audit --level full_spec     # 16/21 full_spec, 0 axioms, 0 proof holes
```