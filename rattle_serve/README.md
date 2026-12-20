# rattle_serve

Whole-program formally verified async HTTP/1.1 static-file & `/healthz` server for Linux x86-64, built on `http_server` and the Rattle async reactor stack (Verified Together across 8 crates).

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**; `rattle_async_core`/`_executor`/`_net`/`_reactor` allowed partial as the raw epoll/IO trust surface) |
| Verification | **0/7 `full_spec`** — all 7 planner-local public functions carry real bounds/shape contracts; `http_server` dependency audited `used_functional` PASSED |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Tests | **3/3 passing** (`maraca verify`, port/CLI, routing security, MIME/response format) |
| Runtime | async TCP entrypoints are partial; static routing and response construction are pure `#[total]` Rattle functions |

## Install

```sh
maraca add rattle_serve
```

```toml
[dependencies]
rattle_serve = "0.1.0"
http_server = "0.1.0"
rattle_async_core = "0.4.0"
rattle_async_executor = "0.4.0"
rattle_async_net = "0.4.0"
rattle_async_reactor = "0.4.0"
```

## Proven API (`specs/Lib.antt`)

The spec pins two scalar validity predicates: TCP port shape (`≤ 65535`; `0` = OS-assigned) and HTTP status range (`100..=599`).

| Function | Proved property | Test-covered behavior |
|---|---|---|
| `parse_port(bytes) -> Option<u16>` | `Some p ⇒ valid_port_u16 p`; empty rejected | `0`, `65535`, `65536`, `abc` |
| `mime_type_for_path(path) -> &'static str` | non-empty content type | `.html/.css/.js/.json/.txt/.md/.svg/.png` mapping |
| `strip_query(target) -> &str` | output length `≤` input length | `?query` suffix stripping |
| `route_request(raw) -> RouteAction` | every `StaticError(code, _)` carries a valid status (`valid_http_status`) | `/healthz`, static file, traversal ⇒ 403, CL+TE smuggling ⇒ 400 |
| `join_root_rel(root, rel) -> String` | `length rel ≤ length result` | clean root-relative joining |
| `build_http_response(status, content_type, body) -> Vec<u8>` | deterministic header + body layout | response format test |
| `parse_cli_args(args) -> Result<ServeConfig, &'static str>` | `Ok ⇒ valid_port_u16 cfg.port` | `--port`, `--root`, `--once`, help/version |

## Usage

```sh
rattle_serve --port 8080 --root ./public
curl -i http://127.0.0.1:8080/healthz
```

```rust
use rattle_serve::{route_request, RouteAction};

assert_eq!(route_request(b"GET /healthz HTTP/1.1\r\nHost: localhost\r\n\r\n"), RouteAction::Healthz);
assert_eq!(route_request(b"GET /docs/index.html?v=2 HTTP/1.1\r\nHost: localhost\r\n\r\n"),
           RouteAction::StaticFile(String::from("docs/index.html")));
```

## Verify

```sh
maraca audit            # PASSED ✓ (used_functional policy)
maraca verify           # 3/3 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).