# http_server

Formally verified RFC 9112 HTTP/1.1 server core: a strict request-line/header
parser, anti-request-smuggling framing validator, zero-traversal static path
sanitizer, literal + `:param` route matcher, and a deterministic response
serializer — plus an async TCP adapter built on `rattle_async_net`.

Everything except the async TCP entrypoints is `#[total]` (memory-safe,
panic-free), and every `pub fn` carries a machine-checked AnTT contract.

```toml
# maraca.toml
[dependencies]
http_server = "0.1.0"
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead,
`#[total]` Rattle seeds with every public function machine-checked in AnTT
(`0` axioms, `0` proof holes).

## Public API

### Types

| Item | Description |
| --- | --- |
| `Method` | RFC 9112 request methods (Get, Post, Put, Delete, Head, Options, Patch) |
| `RequestHead` | parsed request head: method, target, version, headers |
| `RouteSegment` / `Route` | route pattern segment (`Literal` or `:param`) and captured params |
| `Header` | owned header name/value pair |
| `Framing` | framing decision: `Length(n)`, `Chunked`, or `None` |

### Protocol core (pure, `#[total]`)

| Item | Description |
| --- | --- |
| `parse_request_head(&[u8]) -> Result<RequestHead, ()>` | strict RFC 9112 request-line + header parsing with byte/count DoS caps |
| `parse_request_line(&[u8]) -> Result<(Method, String), ()>` | parse `METHOD SP target SP HTTP/1.1` |
| `validate_framing(&[(String, String)], max_body) -> Result<Framing, ()>` | reject smuggling ambiguities (CL+TE together, conflicting duplicates, oversized length) |
| `sanitize_static_path(&str) -> Result<String, ()>` | normalized static-file path with no `..`, backslash, NUL, or control bytes |
| `match_route(&[RouteSegment], &str) -> Option<Vec<(String, String)>>` | exact segment-count route matching with `:param` capture |
| `format_response(u16, &[(String, String)], &[u8]) -> Result<Vec<u8>, ()>` | deterministic serializer with CR/LF/NUL-free header validation |
| `status_reason(u16) -> &'static str` | RFC 9110 reason phrase (`"Unknown"` fallback) |
| `is_serveable(&str) -> bool` | serve-safety predicate over `sanitize_static_path` |

### Byte helpers (pure, `#[total]`)

`is_digit`, `is_alpha`, `is_token_char`, `is_valid_header_name`, `is_safe_value`,
`has_no_crlf`, `has_no_nul`, `parse_dec_usize`, `find_crlf`, `match_method`,
`eq_ascii_ci`, `split_target`, `split_segments`, `count_params`,
`count_literals`, `match_segment`.

### Async TCP adapter (`#[partial] #[unconfined]`)

| Item | Description |
| --- | --- |
| `handle_stream(AsyncTcpStream)` | read one ≤4096-byte buffer from an accepted connection |
| `serve_once(&AsyncTcpListener)` | accept one connection and read its head bytes |
| `serve_accept_one(SocketAddrV4) -> io::Result<usize>` | bind, accept one connection, read its head bytes |

DoS caps: `MAX_HEAD_BYTES = 8192`, `MAX_HEADER_COUNT = 100`,
`MAX_BODY_BYTES = 8 MiB`.

## What Is Formally Proved vs. Tested

`maraca shake` status: **VERIFIED ✔** — `proved: true`, `0` axioms,
`0` unproved modules, `0` proof holes, bazel build/test ok, 12/12 tests passed.

**Spec compliance: 0/27 `full_spec` — Partial (Bounds & Shape Contracts).**
No function's contract yet pins full RFC 9112 semantics; every contract is a
proved bound, guard, or shape property. Be honest when advertising: the
verification below is what is machine-checked, not "full RFC compliance."

| Property | Formally proved (AnTT contract) | Test-covered only |
| --- | --- | --- |
| Totality | ✔ All core fns `#[total]`: memory-safe, panic-free, zero unchecked casts | — |
| `parse_request_head` | Err on empty input, Err on head > `MAX_HEAD_BYTES`, Ok ⇒ `version == 1` and ≤ `MAX_HEADER_COUNT` headers | all 7 methods accepted; malformed lines rejected; OWS value trimming |
| `validate_framing` | `requires max_body ≤ MAX_BODY_BYTES`; Ok ⇒ `Length n` with `n ≤ max_body`; empty headers ⇒ `Framing.None` | CL+TE conflict rejected; duplicate conflicting CL rejected; identical duplicate CL accepted |
| `sanitize_static_path` | Ok ⇒ result length ≥ 1 | `/..`-traversal, backslash, control bytes rejected; `//` and `/./` collapsed |
| `match_route` | captured params ≤ pattern length | exact segment-count matching; `:param` capture names/values |
| `format_response` | Err for status < 100 or > 599; Ok ⇒ output ≥ 9 bytes | body ends with the given bytes; CR/LF-injection header rejected |
| `parse_dec_usize`, `find_crlf`, `has_no_crlf/nul`, `is_digit/alpha/...` | empty/boundary-input guards; one-way character classifications | general-input behavior exercised by the tests above |
| Async entrypoints | bounded read: `Ok n ⇒ n ≤ 4096` | reactor bind + accept loop (1 listener test) |

**Trust surface:** the three upstream OS/epoll entrypoints
(`rattle_async_core::read`, `rattle_async_executor::block_on`,
`rattle_async_reactor::Reactor::new`) are `#[partial]` by design and explicitly
allowed in the crate's `used_functional` policy; everything else is proved.

## Usage

```rust
// Parse a strict request head.
let raw = b"GET /index.html HTTP/1.1\r\nHost: example.com\r\n\r\n";
let head = parse_request_head(raw)?;

// Reject smuggling-ambiguous framing (Content-Length + Transfer-Encoding).
let framing = validate_framing(&head.headers, MAX_BODY_BYTES)?;

// Serve a static file only after sanitizing the path.
let path = sanitize_static_path(&head.target)?;
let params = match_route(
    &[RouteSegment::Literal(String::from("api")),
      RouteSegment::Param(String::from("id"))],
    "/api/42",
)?;

// Deterministic, injection-proof response.
let resp = format_response(
    200,
    &[(String::from("Content-Type"), String::from("text/plain"))],
    b"hi",
)?;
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
  spec compliance  : 0/27 full_spec — Partial (Bounds & Shape Contracts)
```

## License

Apache-2.0. See [LICENSE](../LICENSE).