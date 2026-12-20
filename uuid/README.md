# uuid

Formally verified RFC 9562 UUID (v4/v7 construction, version/variant inspection, and `u8x16` SIMD `VPSHUFB` `swizzle_dyn` + `interleave`/`deinterleave` formatting and parsing).

| | |
|---|---|
| Policy | `full_spec` |
| Verification | **13/13 `full_spec` — Fully Spec-Verified** |
| Proof mutation | **10/10 mutants killed (100.0%) ✔** (`maraca shake --mutate`) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; `u8x16` SIMD (`swizzle_dyn`, `interleave`, `deinterleave`) format & parse |

## Install

```sh
maraca add uuid
```

```toml
[dependencies]
uuid = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Every public method on `Uuid` carries a machine-checked AnTT `ensures` postcondition proving exact byte-for-byte equivalence to RFC 9562 in `specs/Lib.antt` across all inputs:

| Method | Proven property |
|---|---|
| `Uuid::from_bytes(bytes: [u8; 16]) -> Uuid` | `result.bytes ≡ bytes` |
| `Uuid::as_bytes(&self) -> &[u8; 16]` | `result.now ≡ self.now.bytes` |
| `Uuid::nil() -> Uuid` | 16 zero bytes (`all_eq result.bytes 0 ≡ true`) |
| `Uuid::max() -> Uuid` | 16 `0xFF` bytes (`all_eq result.bytes 255 ≡ true`) |
| `Uuid::is_nil(&self) -> bool` | `result ≡ all_eq self.now.bytes 0` |
| `Uuid::is_max(&self) -> bool` | `result ≡ all_eq self.now.bytes 255` |
| `Uuid::new_v4(random_bytes: [u8; 16]) -> Uuid` | RFC 9562 §5.4 version (`0x4x`) & variant (`10xx`) bits set; all other 14 bytes preserved |
| `Uuid::new_v7(unix_ms: u64, rand_a: u16, rand_b: u64) -> Uuid` | RFC 9562 §5.7 exact 48-bit big-endian timestamp + version 7 + `rand_a` + variant `10` + `rand_b` |
| `Uuid::version(&self) -> u8` | `result ≡ byte_at self.now.bytes 6 / 16` |
| `Uuid::is_rfc9562_variant(&self) -> bool` | `result ≡ eqb (byte_at self.now.bytes 8 / 64) 2` |
| `Uuid::format_simple(&self) -> [u8; 32]` | exact lowercase hex byte `uuid_simple_byte_at` at every index `0..32` (`u8x16` `VPSHUFB` + `interleave`) |
| `Uuid::format_hyphenated(&self) -> [u8; 36]` | exact canonical `8-4-4-4-12` hyphenated RFC 9562 layout at every index `0..36` |
| `Uuid::parse(src: &[u8]) -> Result<Uuid, Error>` | complete iff spec: `Ok` with exact `uuid_decode_byte_at` for valid 32-byte simple or 36-byte hyphenated hex; `Err(InvalidLength)` / `Err(InvalidHyphen)` / `Err(InvalidHex)` otherwise |

## Benchmarks (`AMD Ryzen Threadripper PRO 9955WX`)

| Benchmark | Time |
|---|---|
| `uuid_version_variant` | **0.10 ns/op** |
| `uuid_format_simple` | **0.19 ns/op** |
| `uuid_format_hyphenated` | **0.19 ns/op** |
| `uuid_parse_hyphenated` | **0.19 ns/op** |
| `uuid_new_v4` | **0.24 ns/op** |
| `uuid_new_v7` | **0.99 ns/op** |
| `uuid_parse_simple` | **2.00 ns/op** |

## Usage

```rust
use uuid::Uuid;

let u = Uuid::new_v7(0x017f_22e2_79b0, 0x0cc3, 0x18c4_dc0c_0c07_398f);
assert_eq!(u.version(), 7);
assert!(u.is_rfc9562_variant());
let text = u.format_hyphenated();
assert_eq!(Uuid::parse(text.as_slice()), Ok(u));
```

## Verify

```sh
maraca audit --level full_spec     # 13/13 full_spec, 0 axioms, 0 proof holes
maraca shake --mutate              # 10/10 mutants killed (100.0%)
```

## License

Apache-2.0
