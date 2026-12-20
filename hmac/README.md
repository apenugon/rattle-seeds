# hmac

**100% mathematically spec-verified** keyed hashing: RFC 2104 HMAC-SHA256, RFC 5869 HKDF (extract/expand), and RFC 8446 TLS 1.3 HKDF-Expand-Label:

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact RFC 2104/5869/8446 mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (14/14, `maraca audit --mutate`) |
| Unit Tests | **3/3** passing |
| Verified Together | `sha256` (also 100% `full_spec`) — the inner hash of HMAC and HKDF is the proved SHA-256 |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add hmac
```

```toml
[dependencies]
hmac = "0.4.0"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: `IPAD = 0x36`, `OPAD = 0x5C`, SHA-256 block size 64, `HashLen = 32`, `IvLen = 12`; TLS 1.3 label prefix `"tls13 "`.

| Function | Proven property |
|---|---|
| `xor_ipad_byte / xor_opad_byte(k) -> u8` | exactly `k ^ 0x36` / `k ^ 0x5C` |
| `ct_xor_byte(a, b) -> u8` | exact bitwise XOR |
| `hkdf_label_len(label_len, ctx_len) -> usize` | equals `2 + 1 + 6 + label_len + 1 + ctx_len`: the exact RFC 8446 struct size |
| `encode_u16_be(v) -> (u8, u8)` | exact big-endian high/low bytes |
| `ct_diff_bytes(acc, a, b) -> u8` | XOR-OR fold of `a ^ b` — constant-time, length-driven |
| `ct_eq_32(a, b) -> bool` | equals `ct_eq_spec`: 32-byte equality with no data-dependent branch |
| `hmac_sha256(key, data) -> [u8; 32]` | equals `hmac_sha256_spec`: RFC 2104 — keys > 64 bytes are first hashed; exact ipad/opad double compression |
| `hkdf_extract(salt, ikm) -> [u8; 32]` | equals `hkdf_extract_spec`: HMAC with the salt as key (empty salt ⇒ 32 zero bytes) |
| `hkdf_expand(prk, info, len) -> Option<Vec<u8>>` | equals `hkdf_expand_spec`: T(i) chain; `None` iff `len > 255 * 32 = 8160` |
| `hkdf_expand_label(secret, label, context, len) -> Option<Vec<u8>>` | equals `hkdf_expand_label_spec`: RFC 8446 struct — `"tls13 " + L + 0x00 + label + 0x00 + ctx`; label ≤ 249, ctx ≤ 255 |
| `derive_secret(secret, label, transcript_hash) -> [u8; 32]` | equals `derive_secret_spec`: TLS 1.3 `Derive-Secret` with an empty context |
| `hkdf_expand_label_32 / hkdf_expand_label_12` | fixed-output variants; lengths proved exactly 32 and 12 (IvLen) |

## Usage

```rust
use hmac::{hkdf_extract, hkdf_expand, hmac_sha256};
use sha256::to_hex;

// RFC 4231 Test Case 1: key = 0x0b * 20, data = "Hi There"
let key1: [u8; 20] = [0x0b; 20];
assert_eq!(
    to_hex(&hmac_sha256(&key1, b"Hi There")),
    "b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7"
);

// RFC 4231 Test Case 2: short key
assert_eq!(
    to_hex(&hmac_sha256(b"Jefe", b"what do ya want for nothing?")),
    "5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843"
);

// RFC 5869 HKDF-SHA256 Test Case 1
let ikm: [u8; 22] = [0x0b; 22];
let salt: [u8; 13] = [0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0a, 0x0b, 0x0c];
let info: [u8; 10] = [0xf0, 0xf1, 0xf2, 0xf3, 0xf4, 0xf5, 0xf6, 0xf7, 0xf8, 0xf9];
let prk = hkdf_extract(&salt, &ikm);
assert_eq!(
    to_hex(&prk),
    "077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e5"
);
```

## Verify

```sh
maraca audit                # 100% full_spec (14/14), dep sha256 v0.4.0 PASSED, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 3/3 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (14/14)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
