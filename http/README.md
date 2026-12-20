# http

Pure-Rattle RFC 9110/9112 HTTP/1.1 protocol library and HTTPS (TLS 1.3) client: URL parser, percent-encoding, header validation, wire serializer, response parser, chunked decoder, and TCP/TLS transport. Every public function carries an AnTT contract; the protocol layer is `#[total]`, while the live TCP/TLS transport functions are `#[partial] #[unconfined]`.

| | |
|---|---|
| Verification | **5/31 `full_spec` (honest: Partial — Bounds & Shape Contracts)** — the status-code predicates (`validate_status`, `is_success_status`, `is_redirect_status`), `Scheme::default_port`, and the `Request` builder laws are proved at value level; the remaining functions carry length/shape, guard, or one-sided `elim` contracts only |
| Axioms / proof holes | **0 / 0** |
| Tests | **5 passed, 0 failed** (incl. a live TCP chunked-download + redirect test) |
| Mutation kill rate | **33.3% (4/12** killed, `maraca audit --mutate --max-mutants 12`) — 8 bounds-contract functions survived single-operator sabotage |
| Runtime | zero `unsafe`; depends only on `tls13 ^0.3.2` (which pulls in `base64`, `chacha20poly1305`, `ecdsa`, `hmac`, `sha256`, `sha384`, `x25519`, `x509`) |

## Install

```sh
maraca add http
```

```toml
[dependencies]
http = "0.3.1"
```

## Proven API (`specs/Lib.antt`)

`specs/Lib.antt` pins the status-code ghost specs used in the verified contracts: `ValidStatus code = (100 ≤ code ≤ 599)`, `SuccessStatus code = (200 ≤ code < 300)`, and `RedirectStatus code = (301 ≤ code ≤ 308)`. The surface splits into a **pure protocol layer** (`#[total]`: URL parsing, percent-encoding, header validation, wire framing, chunked decoding) and a **live transport layer** (`#[partial] #[unconfined]`: TCP + `tls13`), proved memory-safe and panic-free without value-level pinning.

| Function | Proved (AnTT contract) |
|---|---|
| `parse_url(raw: &str) -> Result<Url, Error>` | `Ok u` ⇒ non-empty host, `port > 0`, `length raw ≥ 7`; one-sided `elim` on the `Err` arm |
| `percent_encode(input: &str) -> String` | `length result ≥ length input`; empty in ⇒ empty out |
| `is_valid_header_name(name: &str) -> bool` | `true` ⇒ non-empty (token charset enforced in body, covered by tests) |
| `format_request(req: &Request) -> Result<Vec<u8>, Error>` | `Ok wire` ⇒ `length wire ≥ body.len() + 2`; CRLF-injection guard |
| `parse_request_head(raw: &[u8]) -> Result<(usize, usize, usize), Error>` | `Ok` ⇒ input length `≥ 4`, offsets bounded by input length |
| `decode_chunked(data: &[u8]) -> Result<Vec<u8>, Error>` | input `< 2` bytes ⇒ `Err(InvalidChunkedEncoding)` |
| `parse_response(raw: &[u8]) -> Result<Response, Error>` | `Ok r` ⇒ `ValidStatus r.status`, input length `≥ 4` |
| `validate_status(code: u16) -> Result<u16, Error>` | **full_spec**: `Ok c` ⇒ `ValidStatus c` |
| `is_success_status(status: u16) -> bool` | **full_spec**: `true` ⇒ `SuccessStatus status` |
| `is_redirect_status(status: u16) -> bool` | **full_spec**: `true` ⇒ `RedirectStatus status` (301/302/303/307/308) |
| `Scheme::default_port(self) -> u16` | **full_spec**: `Http ↦ 80`, `Https ↦ 443` |
| `Request::new` / `with_header` / `with_bearer` / `with_body` | builder laws: exact method/url preservation + header-count and body laws |
| `resolve_redirect_url(current: &Url, location: &str)` | empty `Location` ⇒ `Err(InvalidUrl)` |
| `send_once` / `send` / `get` / `get_with_bearer` / `post_json` / `put_json` / `delete_with_bearer` | transport-level: memory-safe, no panic, `#[unconfined]` |

Error taxonomy: `InvalidUrl`, `InvalidPort`, `HeaderInjection`, `InvalidResponse`, `InvalidStatus`, `InvalidChunkedEncoding`, `TooManyRedirects`, `MissingLocation`, `HttpsUnsupported`, `TlsError`, `IoError`.

## Usage

```rust
use http::{format_request, parse_url, percent_encode, Error, Method, Request};

// URL parsing: default ports, scheme checks, injection & port guards
let url = parse_url("http://127.0.0.1:8787/api/v1/health").unwrap();
assert_eq!(url.port, 8787);
assert_eq!(parse_url("https://maraca.dev").unwrap().port, 443);
assert_eq!(parse_url("ftp://example.com"), Err(Error::InvalidUrl));
assert_eq!(parse_url("http://example.com:99999/"), Err(Error::InvalidPort));

// Request builder + wire serialization with CRLF-injection defense
let req = Request::new(Method::Get, url).with_bearer("secret_tok");
let wire = format_request(&req).unwrap();
let text = core::str::from_utf8(wire.as_slice()).unwrap();
assert!(text.starts_with("GET /api/v1/health HTTP/1.1\r\nHost: 127.0.0.1:8787\r\n"));
assert!(text.contains("Authorization: Bearer secret_tok\r\n"));

// RFC 3986 percent-encoding (unreserved set preserved)
assert_eq!(percent_encode("hello world/a+b").as_str(), "hello%20world%2Fa%2Bb");
```

## Verify

```sh
maraca verify                            # VERIFIED ✔ — 0 axioms, 0 proof holes, 5 tests
maraca audit --mutate --max-mutants 12   # 4/12 killed (33.3%) on bounds-only contracts
```

License: Apache-2.0 (see [LICENSE](LICENSE)).