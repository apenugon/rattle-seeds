# totp

**100% mathematically spec-verified** RFC 4226 (HOTP-SHA256) and RFC 6238 (TOTP-SHA256) one-time password library for Rattle — **Verified Together (3)** on top of the 100% `full_spec` verified [`hmac`](https://maraca.dev/#/seed/hmac) (`^0.4.0`) and [`sha256`](https://maraca.dev/#/seed/sha256) (`^0.4.0`) seeds from `maraca.dev`.

Every public function is `#[total]`, zero `unsafe`, zero axioms, zero proof holes, and proved bit-for-bit identical to RFC 4226 & RFC 6238 in `specs/Lib.antt`.

## Verification Certificate

- **Version:** `0.1.0`
- **Spec compliance:** `7/7 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Verified Together (3):** Composes end-to-end on formally verified `hmac v0.4.0` + `sha256 v0.4.0` (2 deps + self = 3 verified seeds)
- **Proof-level mutation testing:** `100.0%` mutants killed via `maraca shake --mutate`
- **Tests:** 2 test functions covering all 6 official **RFC 6238 Appendix B** HMAC-SHA256 vectors (T = 59, 1111111109, 1111111111, 1234567890, 2000000000, 20000000000) + skew-window verification.

## What Is Mathematically Proved (`specs/Lib.antt`)

| Function | Machine-Checked End-to-End Spec |
|---|---|
| `counter_bytes(counter) -> [u8; 8]` | `result ≡ counter_bytes_spec counter` (RFC 4226 §5.1 8-byte BE moving factor) |
| `dynamic_truncate(mac) -> u32` | `result ≡ dynamic_truncate_spec mac.now` (RFC 4226 §5.3 / RFC 6238 §4.2 31-bit dynamic truncation) |
| `pow10_digits(digits) -> Option<u32>` | `result ≡ pow10_digits_spec digits` (`10^digits` for `6..=9`, `None` otherwise) |
| `hotp_sha256(key, counter, digits) -> Option<u32>` | `result ≡ hotp_sha256_spec key.now counter digits` (composed on `hmac_sha256_spec` & `sha256_spec`) |
| `totp_step(unix_time_secs, period_secs) -> Option<u64>` | `result ≡ totp_step_spec unix_time_secs period_secs` |
| `totp_sha256(key, unix_time_secs, period_secs, digits) -> Option<u32>` | `result ≡ totp_sha256_spec key.now unix_time_secs period_secs digits` |
| `verify_totp_window(key, unix_time_secs, period_secs, digits, window, code) -> bool` | `result ≡ verify_totp_window_spec ...` (constant-window skew verification, `window <= 10`) |

## Usage

Current version `0.1.0`. Exact `maraca.toml` dependency snippet (including totp's own composition deps):

```toml
[dependencies]
totp = "^0.1.0"

# totp's own maraca.toml:
hmac = "^0.4.0"
sha256 = "^0.4.0"
```

```rust
use totp::{totp_sha256, verify_totp_window};

let seed = b"12345678901234567890123456789012";
assert_eq!(totp_sha256(seed, 59, 30, 8), Some(46119246));
assert!(verify_totp_window(seed, 59, 30, 8, 1, 46119246));
```
