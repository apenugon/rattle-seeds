# totp

Formally verified RFC 4226 HOTP-SHA256 and RFC 6238 TOTP-SHA256 one-time password library (raw bytes & RFC 4648 Base32 secrets), composed end-to-end on verified `base32`, `hmac`, and `sha256`. Dynamic truncation and skew-window verification are exact. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (10/10)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Dependencies | `base32` (9/9), `hmac` (14/14), `sha256` (23/23) — all `full_functional`, composed into the proof |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add totp
```

```toml
[dependencies]
totp = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

RFC 4226 §5.1 8-byte big-endian moving factor, §5.3 dynamic truncation of the 32-byte HMAC-SHA256, allowed digit counts (`6..=9`), and the bounded skew-window verifier are each defined exactly and composed on `hmac_sha256_spec`.

| Function | Proven property |
|---|---|
| `counter_bytes(counter) -> [u8; 8]` | equals `counter_bytes_spec`: 8-byte big-endian counter |
| `dynamic_truncate(mac) -> u32` | equals `dynamic_truncate_spec`: RFC 4226 §5.3 DT over the 32-byte MAC |
| `pow10_digits(digits) -> Option<u32>` | equals `pow10_digits_spec`: `Some(10^d)` for `d ∈ 6..=9`, else `None` |
| `hotp_sha256(key, counter, digits) -> Option<u32>` | equals `hotp_sha256_spec`: `DT(hmac_sha256) % 10^digits` |
| `totp_step(unix_time_secs, period_secs) -> Option<u64>` | equals `totp_step_spec`: `floor(t / period)`, `None` if `period == 0` |
| `totp_sha256(key, t, period, digits) -> Option<u32>` | equals `totp_sha256_spec`: HOTP over the time-step counter |
| `verify_totp_window(...) -> bool` | equals `verify_totp_window_spec`: bounded ±window step match |
| `hotp_sha256_base32(secret, counter, digits) -> Option<u32>` | equals `hotp_sha256_base32_spec`: Base32-decoded key → HOTP |
| `totp_sha256_base32(secret, t, period, digits) -> Option<u32>` | equals `totp_sha256_base32_spec`: Base32-decoded key → TOTP |
| `verify_totp_window_base32(...) -> bool` | equals `verify_totp_window_base32_spec`: Base32-decoded key → window verify |

## Usage

```rust
use totp::{totp_sha256, verify_totp_window};

// RFC 6238 SHA-256 test vector (seed = "12345678901234567890123456789012")
let seed = b"12345678901234567890123456789012";
assert_eq!(totp_sha256(seed, 59, 30, 8), Some(46119246));
assert_eq!(totp_sha256(seed, 1111111109, 30, 8), Some(68084774));

// Zero period and out-of-range digit counts rejected
assert_eq!(totp_sha256(seed, 59, 0, 8), None);
assert_eq!(totp_sha256(seed, 59, 30, 5), None);

// Skew-window verification: ±1 step tolerance
assert!(verify_totp_window(seed, 1234567920, 30, 8, 1, 91819424));
assert!(!verify_totp_window(seed, 1234567920, 30, 8, 0, 91819424));
```

## Verify

```sh
maraca audit --level full_spec     # 100% full_spec (10/10), 0 axioms, 0 proof holes
```