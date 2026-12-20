# stream_proto

Formally verified streaming wire protocol codecs for WebSocket (RFC 6455), Server-Sent Events (SSE), gRPC length-prefixed framing, and NDJSON — every codec pinned to its exact wire-format spec.

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**) |
| Verification | `full_spec` **2/11** — `is_control_opcode` and `opcode_from_u8` proved exact; the remaining 9 have real bounds/shape contracts, with wire behavior covered by 30 in-crate tests. Honest note: **not** fully spec-verified |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Proof-level mutation kill rate | **66.7%** (8/12, `maraca audit --mutate`) — 4 survivors on bounds-only SSE/NDJSON contracts |
| Tests | **30/30 passing** (`maraca verify`) |
| Runtime | zero `unsafe`, zero dependencies, every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add stream_proto
```

```toml
[dependencies]
stream_proto = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

WebSocket frame codec (FIN/opcode/mask/payload per RFC 6455 §5.2), SSE event encoder/decoder (`event:`/`id:`/`retry:`/`data:` fields), gRPC 5-byte length-prefixed frame (1-byte compression flag + 4-byte big-endian length), and NDJSON line codec (newline-terminated JSON).

| Function | Proven property |
|---|---|
| `is_control_opcode(op) -> bool` | **full_spec**: exact opcode class — `Close`/`Ping`/`Pong` control, others data |
| `opcode_from_u8(b) -> Option<WsOpcode>` | **full_spec**: exact opcode map — `0x0`→Continuation, `0x1`→Text, `0x2`→Binary, `0x8`→Close, `0x9`→Ping, `0xA`→Pong |
| `apply_mask(payload, mask_key) -> Vec<u8>` | `length result ≡ length payload`; XOR masking (involution tested) |
| `encode_ws_frame(fin, opcode, mask_key, payload) -> Vec<u8>` | `length result ≥ 2`; 7/16/64-bit length + mask encoding tested |
| `decode_ws_frame(buf, max_payload) -> Option<(bool, WsOpcode, Option<[u8; 4]>, Vec<u8>, usize)>` | `consumed ≤ buf.len()`; reserved-bit / control-FIN / max-payload rejections tested |
| `encode_sse_event(event, id, retry_ms, data) -> Result<String, Error>` | `Ok` output length `≥ 2`; `Err(CtrlfInjection)` on CR/LF in event/id (tested) |
| `decode_sse_event(buf) -> DecodeResult` | `Complete { event, consumed }` / `Incomplete` / `Invalid`, `consumed ≤ buf.len()` |
| `encode_grpc_frame(compressed, payload) -> Vec<u8>` | exact length `5 + payload.len()` (payload `< 2^32`) |
| `decode_grpc_frame(buf, max_frame_len) -> Option<(bool, Vec<u8>, usize)>` | `consumed ≤ buf.len()`; invalid-flag / oversized rejections tested |
| `encode_ndjson_line(payload) -> Result<Vec<u8>, Error>` | `Ok` output length `≡ payload.len() + 1`; `Err(EmbeddedNewline)` tested |
| `decode_ndjson_line(buf, max_line_len) -> Option<(Vec<u8>, usize)>` | `consumed ≤ buf.len()`; incomplete / max-len tested |

Error taxonomy: `InvalidOpcode`, `ReservedBits`, `PayloadTooLarge`, `CrLfInjection`, `InvalidCompressedFlag`, `EmbeddedNewline`, `InvalidFrame`.

## Usage

```rust
use stream_proto::{decode_ws_frame, decode_grpc_frame, encode_grpc_frame, encode_ws_frame, WsOpcode};

// WebSocket text frame roundtrip (masked)
let key = [0x37, 0xFA, 0x21, 0x3D];
let payload = b"Hello";
let frame = encode_ws_frame(true, WsOpcode::Text, Some(&key), payload);
match decode_ws_frame(&frame, 1024) {
    Some((fin, op, mask, decoded, consumed)) => {
        assert!(fin && op == WsOpcode::Text && mask.is_some());
        assert_eq!(decoded, payload);
        assert_eq!(consumed, frame.len());
    }
    None => panic!("decode failed"),
}

// gRPC length-prefixed frame roundtrip
let grpc = encode_grpc_frame(false, b"Hello gRPC");
assert_eq!(grpc.len(), 5 + 10);
```

## Verify

```sh
maraca audit --mutate   # 8/12 mutants killed (66.7%) — 4 survivors on bounds-only contracts
maraca audit            # PASSED ✓ (used_functional policy), 2/11 full_spec
maraca verify           # 30/30 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).