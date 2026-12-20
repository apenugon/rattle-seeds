# http_server

Formally verified RFC 9112 HTTP/1.1 server core: strict request-line/header parsing, smuggling-proof framing validation, zero-traversal static path sanitizer, `:param` route matcher, and deterministic response serializer with an async TCP adapter.

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**; async deps `rattle_async_core`/`_executor`/`_reactor` allowed partial, all else contract-covered) |
| Verification | **0/27 `full_spec`** — every public function carries a real AnTT contract, but most are bounds/shape guards rather than complete RFC value specs |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Proof-level mutation kill rate | **45.8%** (11/24, `maraca audit --mutate`) — 13 survivors, all on bounds-only helper contracts (the async trust surface is contract-free by policy) |
| Tests | **12/12 passing** (`maraca verify`) |
| Runtime | zero `unsafe`; pure parser/router core is `#[total]`, async TCP adapter is partial |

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

## Proven API (`specs/Lib.antt`)

| Function | Proved property (AnTT `requires`/`ensures`) |
|---|---|
| `parse_request_head(raw) -> Result<RequestHead, ()>` | empty input and `> MAX_HEAD_BYTES` (8192) rejected; `Ok` implies HTTP/1.x version and `≤ MAX_HEADER_COUNT` (100) headers |
| `validate_framing(headers, max_body) -> Result<Framing, ()>` | `Content-Length ≤ max_body`; at most one framing mechanism; duplicate non-identical `Content-Length` rejected |
| `sanitize_static_path(path) -> Result<String, ()>` | no `..`, NUL, backslash, control bytes; `Ok` path non-empty, normalized (empty/`.` segments collapsed) |
| `match_route(pattern, path) -> Option<Vec<(String, String)>>` | exact segment count; captured params `≤ length pattern` |
| `format_response(status, headers, body) -> Result<Vec<u8>, ()>` | status must be `100..=599`; output length `≥ 9`; header names/values CR/LF-free |
| `status_reason(code) -> &'static str` | non-empty reason phrase |
| `split_target(target)` / byte helpers (`has_no_crlf`, `is_token_char`, `parse_dec_usize`, ...) | empty/boundary guards for the parser building blocks |
| `serve_accept_one(addr) -> io::Result<usize>` | bounded read size; async listener accept |

## Usage

```rust
use http_server::{parse_request_head, sanitize_static_path, validate_framing, MAX_BODY_BYTES};

let head = parse_request_head(b"GET /index.html HTTP/1.1\r\nHost: example.com\r\n\r\n").unwrap();
let _framing = validate_framing(&head.headers, MAX_BODY_BYTES).unwrap();
assert!(sanitize_static_path("/../etc/passwd").is_err());
assert_eq!(sanitize_static_path("/a//b").unwrap(), "/a/b");
```

## Verify

```sh
maraca audit            # PASSED ✓ (used_functional policy)
maraca audit --mutate   # 11/24 mutants killed (45.8%)
maraca verify           # 12/12 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).