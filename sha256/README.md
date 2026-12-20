# sha256

**100% mathematically spec-verified** FIPS 180-4 SHA-256 digest: full 64-round compression, §5.1.1 padding, streaming API, and hex helpers — zero dependencies:

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact FIPS 180-4 mathematical spec in `specs/Lib.antt`, from round primitives through `digest` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add sha256
```

```toml
[dependencies]
sha256 = "0.4.0"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: the 64-entry K table of §4.2.2 and the initial hash values of §5.3.3.

| Function | Proven property |
|---|---|
| `k(i) -> u32` | equals `k_spec`: the exact 64 cube-root-fraction constants |
| `ch / maj(x, y, z) -> u32` | exact §4.1.2 bitwise functions |
| `big_sigma0 / big_sigma1 / small_sigma0 / small_sigma1` | exact §4.1.2 ROTR/SHR formula combinations |
| `schedule_word(w16, w15, w7, w2) -> u32` | equals the §6.2.2 message-schedule recurrence, mod 2^32 |
| `compress_round(...) / feed_forward_state(...)` | exact single-round compression step and 8-word feed-forward add |
| `be_u32_4(b0..b3) -> u32` / `state_to_bytes(h) -> [u8; 32]` | exact big-endian word assembly / 32-byte state serialization |
| `Sha256::new()` | internal state ≡ the §5.3.3 IV, empty buffer and length |
| `update(data)` | byte-exact buffering; length counter wraps mod 2^64 |
| `finalize() -> [u8; 32]` | equals `sha256_finalize_spec`: full §5.1.1 padding — including the two-block case — then compression |
| `digest(data) -> [u8; 32]` | equals `sha256_spec`: complete end-to-end FIPS 180-4 digest |
| `hex_digit(nibble) -> u8` | equals `hex_digit_spec`: lowercase hex digit of a nibble |
| `to_hex_bytes / to_hex` | exactly 2 lowercase hex chars per input byte, no terminator |
| `hex_value(b) -> Option<u8>` | accepts both upper- and lower-case hex; `None` otherwise |
| `from_hex_bytes / from_hex` | `None` on odd length or any non-hex char |
| `digest_hex(data) -> String` | `to_hex(sha256(data))`, both sides proved |

## Usage

```rust
use sha256::{digest_hex, from_hex, Sha256, to_hex};

// NIST FIPS 180-4 sample vectors
assert_eq!(
    digest_hex(b""),
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
);
assert_eq!(
    digest_hex(b"abc"),
    "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"
);

// Streaming: chunked updates proved equal to the one-shot digest
let mut hasher = Sha256::new();
hasher.update(b"abc");
hasher.update(b"dbcdecdefdefgefghfghighij");
hasher.update(b"hijkijkljklmklmnlmnomnopnopq");
assert_eq!(
    to_hex(hasher.finalize().as_slice()),
    "248d6a61d20638b8e5c026930c3e6039a33ce45964ff2167f6ecedd419db06c1"
);

// Hex helpers
assert_eq!(from_hex("zz"), None); // invalid char
assert_eq!(from_hex("abc"), None); // odd length
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```