# dotenv

Strict `.env` configuration parser with `export` prefixes, single/double quoting, escape decoding, inline `#` comments, POSIX key validation, CRLF/LF documents, and last-wins lookup.

| | |
|---|---|
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **7/7 `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (9/9, `maraca audit --mutate`) |
| Unit Tests | **1/1** passing |
| Runtime | zero dependencies, zero `unsafe` |

## Install

```sh
maraca add dotenv
```

```toml
[dependencies]
dotenv = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

POSIX keys are pinned exactly as `[A-Za-z_][A-Za-z0-9_]*`. Double-quoted values decode `\n`, `\r`, `\t`, `\"`, `\\`, and `\$`; unknown escapes and trailing backslashes return `None`. Single-quoted values are byte-literal.

| Function | Proven property |
|---|---|
| `is_valid_env_key(key) -> bool` | equals `is_valid_env_key_spec`: non-empty POSIX identifier only |
| `bytes_eq(a, b) -> bool` | equals `bytes_eq_spec`: exact byte-slice equality |
| `unescape_double_quoted(bs) -> Option<Vec<u8>>` | equals escape spec; unknown escape rejected |
| `trim_unquoted_value(bs) -> Vec<u8>` | equals `trim_unquoted_spec`: trim spaces/tabs, strip inline `#`, trim again |
| `parse_line(line) -> Option<Option<(Vec<u8>, Vec<u8>)>>` | equals `parse_line_spec`: syntax errors, comments, blank assignments, quoted values |
| `parse_dotenv(src) -> Option<(Vec<Vec<u8>>, Vec<Vec<u8>>)>` | equals `parse_dotenv_spec`: multi-line CRLF/LF parse, `None` iff any line fails |
| `lookup_last(keys, target) -> Option<usize>` | equals `lookup_last_spec`: last matching index or `None` |

## Usage

```rust
use dotenv::{lookup_last, parse_dotenv};

let (keys, vals) = parse_dotenv(b"# app\nexport PORT=8080 # inline\nMSG=\"hi\\nthere\"\nPORT=9090\n").unwrap();
assert_eq!(vals[0].as_slice(), b"8080");
assert_eq!(vals[1].as_slice(), b"hi\nthere");
assert_eq!(vals[2].as_slice(), b"9090");
assert_eq!(lookup_last(keys.as_slice(), b"PORT"), Some(2));
```

## Verify

```sh
maraca audit                # 100% full_spec (7/7), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 1/1 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (9/9)
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
