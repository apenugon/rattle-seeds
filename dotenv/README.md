# dotenv

Formally verified strict `.env` configuration parser with `export` prefix, single/double quoting, escape decoding, inline `#` comments, POSIX key validation, CRLF/LF lines, and last-wins key lookup.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add dotenv
```

```toml
[dependencies]
dotenv = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

POSIX keys pinned exactly: `[A-Za-z_][A-Za-z0-9_]*`, empty rejected. Double-quoted escapes accepted: `\n`, `\r`, `\t`, `\"`, `\\`, `\$`; everything else after `\` is `None`. Single-quoted values are byte-literal (no escapes). Inline `#` only stripped for unquoted values.

| Function | Proven property |
|---|---|
| `is_valid_env_key(key) -> bool` | equals `is_valid_env_key_spec`: non-empty `[A-Za-z_][A-Za-z0-9_]*` |
| `bytes_eq(a, b) -> bool` | equals `bytes_eq_spec`: exact byte-slice equality |
| `unescape_double_quoted(bs) -> Option<Vec<u8>>` | equals `unescape_double_quoted_spec`: `\n\r\t\"\\\$$` decoded, unknown escape -> `None` |
| `trim_unquoted_value(bs) -> Vec<u8>` | equals `trim_unquoted_spec`: strip leading/trailing space/tab, then drop inline `#` remainder and trailing ws |
| `parse_line(line) -> Option<Option<(Vec<u8>, Vec<u8>)>>` | equals `parse_line_spec`: `None` for blank/comment/no-`=`/bad key; `Some(None)` for `KEY=`; `Some(Some((k,v)))` with export prefix stripped and quoting/escapes applied |
| `parse_dotenv(src) -> Option<(Vec<Vec<u8>>, Vec<Vec<u8>>)>` | equals `parse_dotenv_spec`: multi-line parse over CRLF/LF, `None` iff any line fails |
| `lookup_last(keys, target) -> Option<usize>` | equals `lookup_last_spec`: last matching index, or `None` if absent |

## Usage

```rust
use dotenv::{is_valid_env_key, lookup_last, parse_dotenv, unescape_double_quoted};

assert!(is_valid_env_key(b"DATABASE_URL"));
assert!(!is_valid_env_key(b"2BAD"));

let doc = b"# app config\nexport PORT = 8080 # inline\nHOST='literal\\nvalue'\nMSG=\"hi\\nthere\"\nPORT=9090\n";
let (keys, vals) = parse_dotenv(doc).unwrap();
assert_eq!(vals[0].as_slice(), b"8080");            // export + inline comment stripped
assert_eq!(vals[1].as_slice(), b"literal\\nvalue"); // single-quoted: no escapes
assert_eq!(vals[2].as_slice(), b"hi\nthere");       // double-quoted escape decoded
assert_eq!(vals[3].as_slice(), b"9090");            // last-wins override

assert_eq!(lookup_last(keys.as_slice(), b"PORT"), Some(3));
assert_eq!(lookup_last(keys.as_slice(), b"MISSING"), None);
assert_eq!(unescape_double_quoted(b"a\\qb").is_none(), true);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```