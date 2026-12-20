# http

Pure-Rattle RFC 9110/9112 HTTP/1.1 protocol library and HTTPS (TLS 1.3) client: URL parser, percent-encoding, header validation, wire serializer, response parser, chunked decoder, and TCP/TLS transport. Every public function carries an AnTT contract; the protocol layer is `#[total]`, memory-safe and panic-free, while the live TCP/TLS transport is `#[unconfined]`.

| | |
|---|---|
| Verification | **5/31 `full_spec` (Partial — Bounds & Shape Contracts)** — every public function proved memory-safe and panic-free via bounds, guard and shape contracts in `specs/Lib.antt`; 26 functions carry length/shape-only or one-sided `elim` contracts rather than full value-level spec equality |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; protocol layer `#[total]`, transport `#[unconfined]`; depends only on `tls13 ^0.3.2` (which pulls in `base64`, `chacha20poly1305`, `ecdsa`, `hmac`, `sha256`, `sha384`, `x25519`, `x509`) |

## Install

```sh
maraca add http
```

```toml
[dependencies]
http = "0.3.1"
```

## Proven API (`specs/Lib.antt`)

The HTTP surface is split into a **pure protocol layer** (RFC 9110/9112 wire formatting, URL parsing, header validation, chunked decoding — all `#[total]`) and a **live transport layer** (`TcpStream` + `tls13::TlsStream`, `#[unconfined]`). Every public function has a `maraca shake`-verified AnTT contract: the protocol layer proves bounds, guard conditions and shape properties; the transport layer proves memory-safety and resource cleanup without value-level pinning.

| Function | Proved (AnTT contract) |
|---|---|
| `parse_url(raw: &str) -> Result<Url, Error>` | `Ok` ⇒ non-empty host, port `> 0`, input length `≥ 7`; rejects CRLF injection, malformed schemes, port `0` / `99999` |
| `percent_encode(input: &str) -> String` | `length output ≥ length input`; empty in ⇒ empty out; RFC 3986 unreserved set preserved |
| `is_valid_header_name(name) -> bool` | non-empty ⇒ length `> 0`; token charset `[A-Za-z0-9-_.]` only |
| `format_request(req: &Request) -> Result<Vec<u8>, Error>` | `Ok(wire)` ⇒ length `≥ body.len() + 2`; CRLF header-injection defense; auto-adds `Host`, `User-Agent`, `Connection: close`, `Content-Length` |
| `parse_response(raw: &[u8]) -> Result<Response, Error>` | status pinned to `[100, 599]`; `ValidStatus` / `SuccessStatus` / `RedirectStatus` ghost-specs |
| `decode_chunked(data: &[u8]) -> Result<Vec<u8>, Error>` | input `< 2` bytes ⇒ `Err(InvalidChunkedEncoding)`; chunk-extension parsing, terminator handling |
| `validate_status` / `is_success_status` / `is_redirect_status` | status constrained to 2xx / 301-308 / `[100, 599]` ranges via ghost specs |
| `Request::new` / `with_header` / `with_bearer` / `with_body` | builder laws: exact field and header-count preservation |
| `send_once` / `send` / `get` / `get_with_bearer` / `post_json` / `put_json` / `delete_with_bearer` | transport-level guards: memory-safe, no panic, `#[unconfined]` |

## Usage

```rust
use http::{parse_url, percent_encode, Request, Method, format_request};

// URL parsing with port and path
let url = parse_url("http://127.0.0.1:8787/api/v1/health").unwrap();
assert_eq!(url.port, 8787);
assert_eq!(url.path, "/api/v1/health");
assert!(parse_url("ftp://example.com").is_err());

// Request builder with bearer token
let wire = format_request(&Request::new(Method::Get, url).with_bearer("secret_tok")).unwrap();
let text = core::str::from_utf8(wire.as_slice()).unwrap();
assert!(text.starts_with("GET /api/v1/health HTTP/1.1\r\nHost: 127.0.0.1:8787\r\n"));
assert!(text.contains("Authorization: Bearer secret_tok\r\n"));

// RFC 3986 percent-encoding
assert_eq!(percent_encode("hello world/a+b").as_str(), "hello%20world%2Fa%2Bb");
```

## Verify

```sh
maraca shake --brief                        # VERIFIED ✓ — 0 axioms, 0 proof holes
maraca audit --level full_spec              # 5/31 full_spec, bounds & shape contracts for the rest
```