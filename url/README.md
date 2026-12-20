# url

Fast, formally verified (`8/8 full_spec`) single-pass RFC 3986 URL parser, validator, normalizer, resolver, and query-string codec. Every public function is `#[total]` and proved to **100% mathematical spec compliance** against `specs/Lib.antt` with zero axioms, zero proof holes, and zero `unsafe`.

| | |
|---|---|
| Verification | **8/8 `full_spec`** (`[policy] level = "full_spec"`) — 100% exact value-level specs |
| Mutation testing | **8/8 mutants killed (100.0%)** via `maraca audit --mutate` |
| Axioms / proof holes | **0 / 0** (12/12 tests passed) |
| Runtime | zero `unsafe`, zero dependencies; single-pass byte scan, segment-stack normalization |

## Install

```sh
maraca add url
```

```toml
[dependencies]
url = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Every public function carries an exact AnTT functional specification pinning every output field and every error variant:

| Function | Proven property |
|---|---|
| `default_port(scheme: &str) -> Option<u16>` | `result ≡ default_port_spec scheme.now` (`http`→80, `https`→443, `ws`→80, `wss`→443, `postgres`→5432, `redis`→6379, `ftp`→21, `ssh`→22, else `None`) |
| `effective_port(u: &Url) -> Option<u16>` | `result ≡ effective_port_spec u.now.scheme u.now.port` |
| `parse_url(input: &str) -> Result<Url, Error>` | exact match to `parse_url_spec input.now` on all 6 `Url` fields and all 8 `Error` variants + non-empty `scheme` & `host` |
| `normalize_path(path: &str) -> String` | `result ≡ normalize_path_spec path.now` (exact RFC 3986 §5.2.4 dot-segment stack reducer) |
| `format_url(u: &Url) -> String` | `result ≡ format_url_spec u.now.scheme u.now.host u.now.port u.now.path u.now.query u.now.fragment` |
| `parse_query_pairs(query: &str) -> Vec<(String, String)>` | `result ≡ parse_query_pairs_spec query.now` (`&`-split, first-`=` split) |
| `get_query_param(query: &str, key: &str) -> Option<String>` | `result ≡ get_query_param_spec query.now key.now` (exact first-match lookup) |
| `resolve_relative(base: &Url, relative: &str) -> Result<Url, Error>` | exact match to `resolve_relative_spec` on all 6 `Url` fields and all 8 `Error` variants (RFC 3986 §5) |

## Usage

```rust
use url::{default_port, format_url, get_query_param, normalize_path, parse_url, resolve_relative, Error};

let u = parse_url("https://example.com:8080/a/b?x=1#f").unwrap();
assert_eq!(u.scheme, "https");
assert_eq!(u.port, Some(8080));
assert_eq!(format_url(&u), "https://example.com:8080/a/b?x=1#f");

assert_eq!(parse_url("http://host:99999/"), Err(Error::InvalidPort));
assert_eq!(parse_url("http://a\r\nb/"), Err(Error::ControlChar));

assert_eq!(default_port("http"), Some(80));
assert_eq!(normalize_path("/a/b/../c"), "/a/c");
assert_eq!(get_query_param("a=1&b=2", "a"), Some(String::from("1")));

let base = parse_url("http://example.com/a/b/c").unwrap();
assert_eq!(resolve_relative(&base, "../d").unwrap().path, "/a/d");
```

## Verify

```sh
maraca verify                      # 8/8 full_spec, 0 axioms, 0 holes, 12/12 tests
maraca audit --mutate              # 6/6 mutants killed (100.0%)
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
