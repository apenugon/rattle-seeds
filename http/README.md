# http

Pure-Rattle RFC 9110/9112 HTTP/1.1 and HTTPS (TLS 1.3) client with URL parser, chunked decoder, redirect handling, and TCP/TLS transport — every public function carries an AnTT contract.

| | |
|---|---|
| Verification | **Partial** — every public function proved memory-safe and panic-free with bounds/guard/shape contracts; no full value-level spec equality. Zero axioms, zero proof holes (`maraca shake`: VERIFIED ✔) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; protocol layer is `#[total]`, live transport `#[unconfined]`; depends only on `tls13 ^0.3.2` |

## Install

```sh
maraca add http
```

```toml
[dependencies]
http = "0.3.1"
tls13 = "^0.3.2"
```

## API and What Is Actually Proven

| Function | Proved (AnTT contract) | Test-covered only |
|---|---|---|
| `parse_url(raw)` | `Ok` ⇒ host non-empty, port `> 0`, input length `≥ 7` | `http`/`https` schemes, default ports, `ftp://` / port `0` / port `99999` / CRLF-injection rejection |
| `percent_encode(input)` | `length output ≥ length input`; empty in ⇒ empty out | RFC 3986 query/path encoding (`%20`, `%2F`, `%2B`) |
| `format_request(req)` | `Ok(wire)` ⇒ length `≥ body + 2` | CRLF header-injection defense, `Host`, `Connection: close`, `Content-Length` |
| `parse_response(raw)` | status validated to `[100, 599]`, case-insensitive headers | `Content-Length` and `Transfer-Encoding: chunked` bodies; `HTTP/1.1 999` rejected |
| `decode_chunked(data)` | input `< 2` bytes ⇒ `Err(InvalidChunkedEncoding)` | chunk-extension parsing, terminator handling |
| `validate_status` / `is_success_status` / `is_redirect_status` | status pinned to `ValidStatus` / 2xx / 301-308 ranges | — |
| `send_once` / `send` / `get` / `get_with_bearer` / `post_json` / `put_json` / `delete_with_bearer` | transport-level guards | live TCP: chunked GET and 302 redirect follow with cross-host `Authorization` stripping |
| `Request::new` / `with_header` / `with_bearer` / `with_body` | builder laws: exact field/header-count preservation | — |

## Usage

```rust
use http::{parse_url, percent_encode, Request, Method, format_request};

let url = parse_url("http://127.0.0.1:8787/api/v1/health").unwrap();
assert_eq!(url.port, 8787);
assert!(parse_url("ftp://example.com").is_err());

let wire = format_request(&Request::new(Method::Get, url).with_bearer("secret_tok")).unwrap();
let text = core::str::from_utf8(wire.as_slice()).unwrap();
assert!(text.starts_with("GET /api/v1/health HTTP/1.1\r\nHost: 127.0.0.1:8787\r\n"));
assert!(text.contains("Authorization: Bearer secret_tok\r\n"));

assert_eq!(percent_encode("hello world/a+b").as_str(), "hello%20world%2Fa%2Bb");
```

## Verify

```sh
maraca shake --brief               # VERIFIED ✔ — 0 axioms, 0 proof holes
```