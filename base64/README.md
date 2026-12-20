# base64

**100% mathematically spec-verified** RFC 4648 standard Base64 encoder and decoder with typed error classes and zero dependencies:

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact RFC 4648 mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero heap allocations in the core primitives; every function `#[total]` |

## Install

```sh
maraca add base64
```

```toml
[dependencies]
base64 = "0.3.1"
```

## Proven API (`specs/Lib.antt`)

Alphabet pinned exactly: RFC 4648 §4 standard table `A–Z a–z 0–9 + /` with `=` padding; encoding is padded (unpadded input is still accepted by `decode`).

| Function | Proven property |
|---|---|
| `encode_sextet(v) -> u8` | equals `sextet_to_ascii_spec`: exact 6-bit → ASCII alphabet map (result is always a valid Base64 char) |
| `decode_sextet(b) -> Option<u8>` | equals `ascii_to_sextet_spec`: exact inverse on the standard alphabet, `None` otherwise |
| `encoded_len(n) -> usize` | equals `EncodedLen`: exactly `((n + 2) / 3) * 4` padded output bytes |
| `pack_triplet(b0, b1, b2) -> [usize; 4]` | equals `pack_triplet_spec`: exact 3 bytes → 4 sextets bit packing |
| `unpack_quad(v0..v3) -> [u8; 3]` | equals `unpack_quad_spec`: exact 4 sextets → 3 bytes unpacking (round-trips `pack_triplet`) |
| `encode(data) -> String` | exact RFC 4648 encoding; output length ≡ `EncodedLen` (proved) |
| `decode(input) -> Result<Vec<u8>, Error>` | padded or unpadded input; error taxonomy proved exact: `InvalidLength`, `InvalidCharacter`, `InvalidPadding`; `Ok` output round-trips to the same bytes |
| `decode_str(s) -> Result<Vec<u8>, Error>` | `decode` on the string's bytes |

## Usage

```rust
use base64::{decode, encode, encoded_len, Error};

// RFC 4648 §10 test vectors
assert_eq!(encode(b""), "");
assert_eq!(encode(b"f"), "Zg==");
assert_eq!(encode(b"fo"), "Zm8=");
assert_eq!(encode(b"foo"), "Zm9v");
assert_eq!(encode(b"foobar"), "Zm9vYmFy");

assert_eq!(decode(b"Zg==").unwrap(), vec![b'f']);
assert_eq!(decode(b"Zm9v").unwrap(), vec![b'f', b'o', b'o']); // unpadded OK
assert_eq!(decode(b"Z"), Err(Error::InvalidLength));
assert_eq!(decode(b"Zm9v!mFy"), Err(Error::InvalidCharacter));
assert_eq!(decode(b"Zm9==="), Err(Error::InvalidPadding));

// Padded output length is proved exactly
assert_eq!(encoded_len(1), 4);
assert_eq!(encoded_len(3), 4);
assert_eq!(encoded_len(4), 8);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```