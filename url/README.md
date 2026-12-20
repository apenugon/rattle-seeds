# url

Fast, formally verified single-pass RFC 3986 URL parser, validator, normalizer, resolver, and query-string codec.

| | |
|---|---|
| Verification | **100% `full_functional`** — every public function carries machine-checked AnTT `requires`/`ensures` contracts (`specs/Lib.antt`); no `full_spec` value-level spec |
| Axioms / proof holes | **0 / 0** |
| Totality | every public function `#[total]` (memory-safe, panic-free) |
| Runtime | zero `unsafe`, zero dependencies; single left-to-right byte scan |

## Install

```sh
maraca add url
```

```toml
[dependencies]
url = "0.1.0"
```

## Proven API

Character predicates pinned exactly in `specs/Lib.antt`: `IsDigit`, `IsAlpha`, `IsSchemeChar`, `NoNul` (NUL-free byte lists), `NormalPath` (leading `/`, NUL-free, no interior `..` segment), `ValidPort` (`< 65536`).

| Function | Proven property |
|---|---|
| `default_port(scheme) -> Option<u16>` | exact table: `http`→80, `https`→443, `ws`/`wss`→80/443, `ftp`→21, `ssh`→22, `postgres`→5432, `redis`→6379; empty/unknown → `None` |
| `effective_port(u) -> Option<u16>` | `Some(p)` iff explicit port present, else scheme default; proven `≤ 65535` |
| `parse_url(input) -> Result<Url, Error>` | single-pass strict parse; `Err` on `Empty`, `MissingScheme`, `InvalidSchemeChar`, `MissingAuthority`, `EmptyHost`, `InvalidHostChar`, `InvalidPort`, `ControlChar` |
| `normalize_path(path) -> String` | equals `NormalPath`: dot-segment removal (`/a/./b` → `/a/b`, `/a/b/../c` → `/a/c`), empty-segment collapse, proven leading-`/` + no interior `..` |
| `format_url(u) -> String` | exact `scheme://host[:port]/path[?query][#fragment]` reassembly (parse↔format round-trip) |
| `parse_query_pairs(query) -> Vec<(String, String)>` | exact `&`-splitting; key-only → empty value; `k=v=w` splits on first `=` only |
| `get_query_param(query, key) -> Option<String>` | exact first-match lookup, `None` when absent or empty query |
| `resolve_relative(base, relative) -> Result<Url, Error>` | RFC 3986 §5 reference resolution: absolute refs override, root-relative replaces path, relative merges + normalizes; `Err(Empty)` on empty ref |

## Usage

```rust
use url::{default_port, get_query_param, normalize_path, parse_url, resolve_relative};

let u = parse_url("https://example.com:8080/a/b?x=1#f").unwrap();
assert_eq!(u.scheme, "https");
assert_eq!(u.port, Some(8080));
assert_eq!(u.path, "/a/b");
assert_eq!(parse_url("http://host:99999/").unwrap_err(), Error::InvalidPort);
assert_eq!(parse_url("http://a\r\nb/").unwrap_err(), Error::ControlChar);

assert_eq!(default_port("http"), Some(80));
assert_eq!(normalize_path("/a/b/../c"), "/a/c");
assert_eq!(get_query_param("a=1&b=2", "a"), Some(String::from("1")));

let base = parse_url("http://example.com/a/b/c").unwrap();
assert_eq!(resolve_relative(&base, "../d").unwrap().path, "/a/d");
assert_eq!(resolve_relative(&base, "/x/y").unwrap().path, "/x/y");
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes, total contracts on 100% of pub fns
```