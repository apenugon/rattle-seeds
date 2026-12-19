# http — Pure-Rattle HTTP/1.1 & HTTPS (TLS 1.3) Client Seed

A zero-external-dependency RFC 9110 / RFC 9112 HTTP/1.1 and HTTPS client written in pure Rattle (`std::net::TcpStream` + `tls13`).

## Features
- **Pure, memory-safe, panic-free protocol layer**:
  - `parse_url` (`http://` and `https://`, default ports, query strings, strict host/port/CRLF validation)
  - `percent_encode` (RFC 3986 query/path encoding)
  - `format_request` (CRLF header-injection defense, `Host`, `Connection: close`, `Content-Length`)
  - `parse_response` (RFC 9110 status range `[100, 599]`, case-insensitive headers, `Content-Length`, and `Transfer-Encoding: chunked`)
  - `decode_chunked` (RFC 9112 chunked body decoding with chunk-extension support)
- **Live HTTP & HTTPS (TLS 1.3) transport**:
  - `send`, `send_once`, `get`, `get_with_bearer`, `post_json`, `put_json`, `delete_with_bearer`
  - Native `https://` over pure-Rattle `tls13` (`TLS_CHACHA20_POLY1305_SHA256` + `X25519` + `SHA-256` + X.509 DNS SAN hostname check)
  - Automatic redirect following (`301`, `302`, `303`, `307`, `308`) with cross-host `Authorization` header stripping

## Usage
```rattle
use http::get;

#[unconfined]
fn fetch_health() {
    let resp = get("https://maraca.dev/api/v1/health").unwrap();
    if resp.is_success() {
        println!("{}", resp.body_str().unwrap_or(""));
    }
}
```
