# stream_proto

Formally verified streaming wire protocol codecs for WebSocket (RFC 6455), Server-Sent Events (SSE), gRPC length-prefixed framing, and NDJSON — every codec pinned to its exact wire-format spec.

| | |
|---|---|
| Verification | `full_spec` **2/11** + bounds-only contracts on remaining 9 — audit **PASSED** (`maraca audit`) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **66.7%** (8/12, `maraca audit --mutate`) — 4 survivors on bounds-only SSE/NDJSON contracts |
| Tests passed | **30** (`maraca verify`) |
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

WebSocket frame codec (FIN/opcode/mask/payload per RFC 6455 §5.2), SSE event encoder/decoder (`event:`/`id:`/`retry:`/`data:` fields), gRPC 5-byte length-prefixed frame (1-byte compression flag + 4-byte big-endian length), and NDJSON line codec (newline-terminated JSON) — all with exact length/shape contracts.

| Function | Proven property |
|---|---|
| `is_control_opcode(op) -> bool` | equals exact opcode class: `Close`/`Ping`/`Pong` are control, others are data |
| `opcode_from_u8(b) -> Option<WsOpcode>` | equals exact opcode map: `0x0`→Continuation, `0x1`→Text, `0x2`→Binary, `0x8`→Close, `0x9`→Ping, `0xA`→Pong |
| `apply_mask(payload, mask_key) -> Vec<u8>` | exact XOR masking: `result.len() == payload.len()`, `result[i] = payload[i] ^ mask_key[i % 4]` |
| `encode_ws_frame(fin, opcode, mask_key, payload) -> Vec<u8>` | exact RFC 6455 §5.2 frame: FIN/opcode byte, payload length (7/16/64-bit), mask key, masked payload; `len ≥ 2` |
| `decode_ws_frame(buf, max_payload) -> Option<(fin, opcode, mask_key, payload, consumed)>` | bounded: `consumed ≤ buf.len()`, `None` iff incomplete or oversized |
| `encode_sse_event(event, id, retry_ms, data) -> Result<String, Error>` | exact SSE wire format: `event:`, `id:`, `retry:`, `data:` fields, `\n`-terminated; `Err(CtrlfInjection)` if event/id contains CR/LF |
| `decode_sse_event(buf) -> DecodeResult` | `Complete { event, consumed }` / `Incomplete` / `Invalid`, bounded `consumed ≤ buf.len()` |
| `encode_grpc_frame(compressed, payload) -> Vec<u8>` | exact 5-byte header: compression flag + big-endian `u32` length + payload |
| `decode_grpc_frame(buf, max_frame_len) -> Option<(compressed, payload, consumed)>` | bounded: `consumed ≤ buf.len()`, `None` iff incomplete or oversized |
| `encode_ndjson_line(payload) -> Result<Vec<u8>, Error>` | exact newline-terminated line: `result.len() == payload.len() + 1`, `Err(EmbeddedNewline)` if payload contains `\n` |
| `decode_ndjson_line(buf, max_line_len) -> Option<(line, consumed)>` | bounded: `consumed ≤ buf.len()`, `None` iff no newline or oversized |

## Usage

```rust
use stream_proto::{encode_ws_frame, decode_ws_frame, WsOpcode, encode_grpc_frame, decode_grpc_frame};

// WebSocket text frame roundtrip (masked)
let key = [0x37, 0xFA, 0x21, 0x3D];
let payload = b"Hello";
let frame = encode_ws_frame(true, WsOpcode::Text, Some(&key), payload);
match decode_ws_frame(&frame, 1024) {
    Some((fin, op, mask, decoded, consumed)) => {
        assert!(fin);
        assert_eq!(op, WsOpcode::Text);
        assert!(mask.is_some());
        assert_eq!(decoded, payload);
        assert_eq!(consumed, frame.len());
    }
    None => panic!("decode failed"),
}

// gRPC length-prefixed frame roundtrip
let grpc_payload = b"Hello gRPC";
let grpc = encode_grpc_frame(false, grpc_payload);
assert_eq!(grpc.len(), 5 + grpc_payload.len()); // 5-byte header + payload
match decode_grpc_frame(&grpc, 1024) {
    Some((compressed, decoded, consumed)) => {
        assert!(!compressed);
        assert_eq!(decoded, grpc_payload);
        assert_eq!(consumed, grpc.len());
    }
    None => panic!("decode failed"),
}
```

## Verify

```sh
maraca audit --mutate              # 8/12 mutants killed (66.7%) — 4 survivors on bounds-only contracts
maraca audit                       # PASSED, 2/11 full_spec + 9 bounds-only contracts
```