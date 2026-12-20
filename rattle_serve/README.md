# `rattle_serve`

Whole-program formally verified async HTTP/1.1 static file and `/healthz` server for Linux x86-64.

Showcases cross-author **`Verified Together ✓`** composition across 8 crates (`rattle_serve` + `http_server` + `rattle_async_core` + `rattle_async_executor` + `rattle_async_net` + `rattle_async_reactor` + transitive async deps) compiled and verified by the same Rattle/AnTT kernel with **0 axioms** and **0 proof holes**.

## Install

```sh
maraca install rattle_serve
rattle_serve --port 8080 --root ./public
```

## Features & Proved Guarantees

- **100% `full_functional` pure core** (`parse_port`, `mime_type_for_path`, `strip_query`, `route_request`, `join_root_rel`, `build_http_response`, `parse_cli_args`).
- **Path-traversal proof** — static file paths are sanitized by `http_server::sanitize_static_path` (blocks `..`, NUL bytes, backslashes with `403 Forbidden`).
- **Anti-smuggling framing check** — rejects ambiguous `Content-Length` + `Transfer-Encoding` headers with `400 Bad Request`.
- **Built-in `/healthz` JSON endpoint** + deterministic `Content-Length` + `X-Verified-By: rattle-antt` response headers.
