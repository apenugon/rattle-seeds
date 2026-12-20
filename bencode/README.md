# bencode

Formally verified canonical BitTorrent BEP 3 Bencode codec with strict lexicographically-sorted dictionary key validation.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact BEP 3 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca audit --mutate`) |
| Tests | 1/1 passing (`maraca verify`) |
| Version | `0.1.0` |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add bencode
```

```toml
[dependencies]
bencode = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Canonicality pinned exactly: integers must be `i` + decimal digits + `e` with no leading zeros (`i03e` rejected), no `-0`, strict `u64` overflow rejection (`MAX_U64_DIV10` check); dictionaries must have strictly sorted, duplicate-free keys.

| Function | Proven property |
|---|---|
| `encode_uint(v) -> Vec<u8>` | equals `encode_uint_spec`: exact ASCII `i<digits>e` canonical encoding |
| `encode_neg_int(abs_v) -> Vec<u8>` | equals `encode_neg_int_spec`: exact `i-<digits>e` encoding |
| `decode_int(buf, off) -> Option<(bool, u64, usize)>` | equals `decode_int_spec`: `Some((neg, val, next))` iff canonical int; rejects leading zeros, `i-0e`, `ie`, `u64` overflow |
| `encode_bytes(data) -> Vec<u8>` | equals `encode_bytes_spec`: exact `<len>:<bytes>` canonical framing (incl. `0:` empty) |
| `decode_bytes(buf, off) -> Option<(usize, usize, usize)>` | equals `decode_bytes_spec`: zero-copy slice decode; rejects leading-zero lengths (`04:`) and non-digit lengths |
| `bytes_lt(a, b) -> bool` | equals `bytes_lt_spec`: exact lexicographic byte-slice ordering |
| `skip_value(buf, off, max_depth) -> Option<usize>` | equals `skip_value_spec`: bounded-depth grammar skip over int / bytes / list / dict |
| `validate_bencode(buf) -> bool` | equals `validate_bencode_spec`: whole-input BEP 3 validity — canonical ints & byte strings, well-nested containers, strictly sorted unique dict keys, no trailing garbage |

## Usage

```rust
use bencode::{decode_int, decode_bytes, encode_neg_int, encode_uint, validate_bencode};

assert_eq!(encode_uint(42).as_slice(), b"i42e");
assert_eq!(encode_neg_int(7).as_slice(), b"i-7e");
assert_eq!(decode_int(b"i-42e", 0), Some((true, 42, 5)));

// Non-canonical integers rejected
assert_eq!(decode_int(b"i-0e", 0), None);
assert_eq!(decode_int(b"i03e", 0), None);

assert_eq!(encode_bytes(b"spam").as_slice(), b"4:spam");
assert_eq!(decode_bytes(b"4:spam", 0), Some((2, 4, 6)));

// Strict dictionary ordering ("announce" < "info")
assert!(validate_bencode(b"d8:announce15:http://t.co/ann4:infod6:lengthi1024e4:name4:testee"));
assert!(!validate_bencode(b"d1:zi1e1:ai2ee"));  // unsorted keys
assert!(!validate_bencode(b"d1:ai1e1:ai2ee"));  // duplicate keys
assert!(!validate_bencode(b"i42eX"));           // trailing garbage
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (10/10)
maraca audit                        # 8/8 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 1/1 test passing
```