# base32

**100% mathematically spec-verified** RFC 4648 Section 6 (**Standard Base32**) and Section 7 (**Base32Hex**) encoder and strict canonical decoder for Rattle.

- **9/9 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the RFC 4648 mathematical specification in `specs/Lib.antt`
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`), 0 axioms, 0 proof holes, zero `unsafe`
- Pairs directly with [`totp`](https://maraca.dev/#/seeds/totp) for decoding Google Authenticator / `otpauth://` Base32 secrets
- Strict RFC 4648 §3.5 canonical decoding: rejects invalid characters, malformed padding, invalid lengths (`% 8 ∈ {1, 3, 6}`), and non-zero trailing pad bits

## Usage

```toml
[dependencies]
base32 = "0.1.0"
```

```rust
use base32::{encode, decode, encode_hex, decode_hex};

let enc = encode(b"foobar", true);   // b"MZXW6YTBOI======"
let dec = decode(enc.as_slice()).unwrap(); // b"foobar"

let hex = encode_hex(b"foobar", false); // b"CPNMUOJ1E8"
let orig = decode_hex(hex.as_slice()).unwrap(); // b"foobar"
```
