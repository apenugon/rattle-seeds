# url

Fast, formally verified, single-pass RFC 3986 URL parser, validator,
normalizer, resolver, and query-string codec. Every public function is
`#[total]` (memory-safe, panic-free) and carries a machine-checked AnTT
contract. The parser is one left-to-right byte scan; path normalization is a
segment walk with a dot-segment stack.

```toml
# maraca.toml
[dependencies]
url = "0.1.0"
```

Zero dependencies. Part of
[rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead,
`#[total]` Rattle seeds with every public function machine-checked in AnTT
(`0` axioms, `0` proof holes).

## Public API

| Item | Description |
| --- | --- |
| `Url` | parsed URL: `scheme`, `host`, `port: Option<u16>`, `path`, `query`, `fragment` |
| `Error` | `Empty`, `MissingScheme`, `InvalidSchemeChar`, `MissingAuthority`, `EmptyHost`, `InvalidHostChar`, `InvalidPort`, `ControlChar` |
| `parse_url(&str) -> Result<Url, Error>` | single-pass RFC 3986 parse; rejects CR/LF/NUL anywhere, port overflow, forbidden host bytes |
| `format_url(&Url) -> String` | deterministic serialization `scheme://host[:port]path[?q][#f]` |
| `normalize_path(&str) -> String` | RFC 3986 §5.2.4 dot-segment removal (`.` skipped, `..` pops) |
| `resolve_relative(&Url, &str) -> Result<Url, Error>` | RFC 3986 §5 reference resolution (simplified) against a base |
| `default_port(&str) -> Option<u16>` | well-known ports: http=80, https=443, ws=80, wss=443, postgres=5432, redis=6379, ftp=21, ssh=22 |
| `effective_port(&Url) -> Option<u16>` | explicit port, else scheme default |
| `parse_query_pairs(&str) -> Vec<(String, String)>` | split query on `&`, then on the first `=` (`key` with no `=` ⇒ empty value) |
| `get_query_param(&str, &str) -> Option<String>` | first value for a key |

## What Is Formally Proved vs. Tested

`maraca shake` status: **VERIFIED ✔** — `proved: true`, `0` axioms,
`0` unproved modules, `0` proof holes, bazel build/test ok, 12/12 tests passed.

**Spec compliance: 0/8 `full_spec` — Partial (Bounds & Shape Contracts).**
The spec file `specs/Lib.antt` defines rich predicates (`NormalPath`,
`ValidPort`, `NoNul`, …), but the public-function contracts currently pin
empty-input guards, one-sided result elimination, and length/shape bounds —
not the full predicates. Parse-and-normalize *correctness* (e.g. dot-segment
removal equivalence) is regression-tested, not yet proved.

| Property | Formally proved (AnTT contract) | Test-covered only |
| --- | --- | --- |
| Totality | ✔ All fns `#[total]`: memory-safe, panic-free, zero unchecked casts | — |
| `parse_url` | `Err Empty` on empty input; `Ok ⇒ host` and `scheme` both non-empty | full component split (scheme/host/port/path/query/fragment); all 8 error variants; CR/LF/NUL rejection; port overflow & non-digit port |
| `normalize_path` | `normalize_path("") == ""` | `.`/`..` dot-segment removal; `//` collapse; `/../..` clamps to `/`; relative `..` preserved |
| `format_url` | result length ≥ 2 | exact serialization layout; round-trip `parse ∘ format` stability |
| `resolve_relative` | `requires` non-empty base host/scheme; `Err Empty` on empty relative; `Ok ⇒` non-empty host/scheme | RFC 3986 §5 merge: `../d` pop, absolute-reference replacement, root-relative replacement |
| `default_port` | `None` on empty scheme; `Some p ⇒ p < 65536` | all 8 well-known schemes; unknown scheme ⇒ `None` |
| `effective_port` | `Some p ⇒` explicit port is returned unchanged | default fallback for scheme-only URLs |
| `parse_query_pairs` | empty query ⇒ 0 pairs; pairs ≤ query length + 1 | `&` splitting; `key` with no `=`; `k=v=w` keeps `v=w` as value |
| `get_query_param` | empty query ⇒ `None` | first-match lookup; absent key ⇒ `None` |

## Usage

```rust
let u = parse_url("https://example.com:8080/a/b?x=1#f")?;
assert_eq!(u.scheme, "https");
assert_eq!(u.port, Some(8080));
assert_eq!(effective_port(&u), Some(8080));

// Normalize and resolve references.
assert_eq!(normalize_path("/a/b/../c"), "/a/c");
let base = parse_url("http://example.com/a/b/c")?;
let r = resolve_relative(&base, "../d")?;
assert_eq!(r.path, "/a/d");

// Query strings.
assert_eq!(get_query_param("a=1&b=2", "b"), Some(String::from("2")));

// Deterministic serialization.
assert_eq!(format_url(&u), "https://example.com:8080/a/b?x=1#f");
```

## Verification

```console
$ maraca shake --brief
...
  Status:          VERIFIED ✔
  proved           : true
  axioms           : 0
  proof holes      : 0
  tests passed     : 12
  spec compliance  : 0/8 full_spec — Partial (Bounds & Shape Contracts)
```

## License

Apache-2.0. See [LICENSE](../LICENSE).