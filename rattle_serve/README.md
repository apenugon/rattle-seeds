# rattle_serve

Whole-program async HTTP/1.1 static-file and `/healthz` server for Linux x86-64, built on `http_server` and the Rattle async reactor stack.

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**) |
| Verification | **0/7 `full_spec`** — planner-local public functions have real bounds/shape contracts; `http_server` dependency audits `full_functional` 27/27 |
| Axioms / holes | **0 / 0** |
| Runtime | async TCP entrypoints are partial; static routing and response construction are pure Rattle functions |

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

The spec pins only the two core scalar validity predicates: TCP port shape (`≤ 65535`) and HTTP status range (`100..=599`).

| Function | Proved property | Test-covered behavior |
|---|---|---|
| `parse_port(bytes)` | empty rejected; `Some p ⇒ valid_port_u16 p` | decimal CLI port parsing |
| `mime_type_for_path(path)` | non-empty content type | HTML/CSS/JS/JSON/text/markdown/SVG/PNG mapping |
| `strip_query(target)` | output length ≤ input length | `?query` suffix stripping |
| `route_request(raw)` | returned error status shape via `valid_http_status` | `/healthz`, static file routing, malformed/traversal requests |
| `join_root_rel(root, rel)` | output length/shape guard | clean root-relative path joining |
| `build_http_response(status, content_type, body)` | output length/shape guard | deterministic headers and body suffix |
| `parse_cli_args(args)` | `Ok`/`Err` shape | `--port`, `--root`, `--once`, help/version parsing |

## Usage

```sh
maraca install rattle_serve
rattle_serve --port 8080 --root ./public
curl -i http://127.0.0.1:8080/healthz
```

## Verify

```sh
maraca audit
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
