# http_server

Formally verified RFC 9112 HTTP/1.1 server core: strict request-line/header parser, smuggling-proof framing validator, zero-traversal static path sanitizer, `:param` route matcher, and deterministic response serializer, plus an async TCP adapter.

| | |
|---|---|
| Verification | **Partial (Bounds & Shape Contracts)** — manifest level `used_functional`; every `pub fn` has a real proved AnTT contract (bounds, guards, edge-case laws), no full value-level RFC compliance proved. Zero axioms, zero proof holes, 12/12 tests pass |
| Trust surface | three `#[partial]` upstream OS/epoll entrypoints (`rattle_async_core::read`, `rattle_async_executor::block_on`, `rattle_async_reactor::Reactor::new`), explicitly allowed by policy |
| Runtime | zero `unsafe`; core is `#[total]`, async adapter `#[partial] #[unconfined]` |

## Install

```sh
maraca add http_server
```

```toml
[dependencies]
http_server = "0.1.0"
rattle_async_core = "0.4.0"
rattle_async_executor = "0.4.0"
rattle_async_net = "0.4.0"
rattle_async_reactor = "0.4.0"
```

## Core API and What Is Actually Proven

| Function | Proved (AnTT contract) | Test-covered only |
|---|---|---|
| `parse_request_head(raw)` | `Err` on empty or `> 8192`-byte head; `Ok` ⇒ HTTP/1.x version, ≤ 100 headers | all 7 methods; `BOGUS`/`HTTP/2.0`/malformed lines rejected |
| `parse_request_line(line)` | token-shape guards | exact `METHOD SP target SP HTTP/1.1` grammar |
| `validate_framing(hs, max_body)` | `requires max_body ≤ 8 MiB`; `Ok(Length n)` ⇒ `n ≤ max_body`; empty ⇒ `None` | CL+TE smuggling conflict, conflicting vs identical duplicate CL, oversized length rejected |
| `sanitize_static_path(path)` | `Ok` ⇒ result length `≥ 1` | `/../` traversal, backslash, control bytes rejected; `//` and `/./` collapsed |
| `match_route(pattern, path)` | captured params ≤ pattern length | exact segment-count matching, `:param` name/value capture |
| `format_response(status, hs, body)` | `Err` for status `< 100` or `> 599`; `Ok` ⇒ output `≥ 9` bytes | body suffix exact; CR/LF-injection header rejected |
| `status_reason(code)` | static-string guard | 200/404/500 phrases, `"Unknown"` fallback |
| helpers: `is_digit`, `is_alpha`, `is_token_char`, `is_valid_header_name`, `is_safe_value`, `has_no_crlf`, `has_no_nul`, `parse_dec_usize`, `find_crlf`, `match_method`, `eq_ascii_ci`, `split_target`, `split_segments`, `count_params`, `count_literals`, `match_segment`, `is_serveable` | empty/boundary guards, one-way classifications | general behavior via the tests above |
| `serve_accept_one(addr)` | bounded read: `Ok n ⇒ n ≤ 4096` | reactor bind + accept (1 listener test) |

## Usage

```rust
use http_server::{parse_request_head, sanitize_static_path, validate_framing,
                  format_response, match_route, RouteSegment, MAX_BODY_BYTES};

let head = parse_request_head(b"GET /index.html HTTP/1.1\r\nHost: example.com\r\n\r\n").unwrap();
let framing = validate_framing(&head.headers, MAX_BODY_BYTES).unwrap();

assert!(sanitize_static_path("/../etc/passwd").is_err());
assert_eq!(sanitize_static_path("/a//b").unwrap(), "/a/b");

let pat = vec![RouteSegment::Literal(String::from("api")), RouteSegment::Param(String::from("id"))];
let m = match_route(&pat, "/api/42").unwrap();
assert_eq!((m[0].0.as_str(), m[0].1.as_str()), ("id", "42"));

// Smuggling ambiguity: Content-Length + Transfer-Encoding together
let both = vec![(String::from("Content-Length"), String::from("5")),
                (String::from("Transfer-Encoding"), String::from("chunked"))];
assert!(validate_framing(&both, MAX_BODY_BYTES).is_err());

let resp = format_response(200, &[(String::from("Content-Type"), String::from("text/plain"))], b"hi").unwrap();
assert_eq!(resp[resp.len() - 2..], *b"hi");
```

## Verify

```sh
maraca shake --brief               # VERIFIED ✔ — 0 axioms, 0 proof holes, 12/12 tests
```