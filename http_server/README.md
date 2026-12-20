# http_server

RFC 9112 HTTP/1.1 server core: strict request-head parsing, anti-smuggling framing validation, static-path sanitization, `:param` route matching, and deterministic response serialization.

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**) |
| Verification | **0/27 `full_spec`** — every public function has a real AnTT contract, but most are bounds/shape guards rather than complete RFC value specs |
| Axioms / holes | **0 / 0** |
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

The spec models CRLF/NUL/backslash-free byte lists, header-injection freedom, `..` traversal rejection, and safe relative path shape.

| Function | Proved property | Test-covered behavior |
|---|---|---|
| `parse_request_head(raw)` | empty/oversized guard, HTTP/1.x version, header-count bound | valid GET head, seven methods, malformed lines rejected |
| `validate_framing(headers, max_body)` | `Content-Length ≤ max_body`; one framing mechanism | `Content-Length` + `Transfer-Encoding` conflict rejected |
| `sanitize_static_path(path)` | non-empty normalized path | `/../` traversal, backslash, NUL, control bytes rejected |
| `match_route(pattern, path)` | captured params ≤ pattern length | literal segments and `:param` capture tests |
| `format_response(status, headers, body)` | status `100..=599`, output length ≥ 9 | deterministic body suffix and CR/LF header checks |
| byte helpers (`has_no_crlf`, `has_no_nul`, `is_token_char`, `parse_dec_usize`, `find_crlf`, ...) | empty/boundary guards | parser building blocks covered through higher-level tests |
| `serve_accept_one(addr)` | bounded read size | async listener bind/accept test |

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
maraca audit
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
