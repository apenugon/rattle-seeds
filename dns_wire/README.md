# dns_wire

**100% mathematically spec-verified** RFC 1035 DNS wire-format codec: header, flags, qname labels with 14-bit compression pointers, and question records:

| | |
|---|---|
| Verification | **100% `full_spec` (9/9)** — every public function proved bit-for-bit equal to the exact RFC 1035 mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (9/9, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add dns_wire
```

```toml
[dependencies]
dns_wire = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Type constants pinned exactly: `QTYPE_A = 1`, `QTYPE_NS = 2`, `QTYPE_CNAME = 5`, `QTYPE_MX = 15`, `QTYPE_TXT = 16`, `QTYPE_AAAA = 28`, `QCLASS_IN = 1`.

| Function | Proven property |
|---|---|
| `encode_flags(f: DnsFlags) -> u16` | equals `encode_flags_spec`: `qr*2^15 + (opcode%16)*2048 + aa*2^10 + tc*2^9 + rd*2^8 + ra*2^7 + rcode%16` |
| `decode_flags(flags: u16) -> DnsFlags` | exact field extraction — round-trips `decode_flags(encode_flags(f)) == f` |
| `encode_header(h: DnsHeader) -> [u8; 12]` | equals `encode_header_bytes`: exact big-endian 12-byte header layout |
| `decode_header(buf) -> Option<DnsHeader>` | equals `decode_header_spec`: `None` iff `len < 12`, else the exact big-endian field decode |
| `encode_qname(domain) -> Option<Vec<u8>>` | equals `encode_qname_spec`: label-length framing; rejects empty labels, labels > 63 bytes, total > 253 bytes, and invalid chars (printable `0x21..=0x7E` only, `.` as separator) |
| `decode_qname(packet, offset) -> Option<(Vec<u8>, usize)>` | equals `decode_qname_spec`: decompression with 14-bit `0xC0` pointers, ≤ 128-hop cycle bound, ≤ 253 bytes output; returns the canonical name plus the next packet offset |
| `encode_question(domain, qtype, qclass) -> Option<Vec<u8>>` | qname framing followed by the two big-endian type/class shorts |
| `decode_question(packet, offset) -> Option<(Vec<u8>, u16, u16, usize)>` | exact decode of qname + QTYPE + QCLASS + end offset |
| `build_query(id, domain, qtype, rd) -> Option<Vec<u8>>` | equals `build_query_spec`: 12-byte header (`qdcount = 1`, RD flag set when requested) + one IN question |

## Usage

```rust
use dns_wire::{build_query, decode_flags, decode_header, decode_qname, decode_question, DnsFlags, QTYPE_A};

// Flags round-trip
let flags = DnsFlags { qr: true, opcode: 0, aa: true, tc: false, rd: true, ra: true, rcode: 3 };
assert_eq!(decode_flags(dns_wire::encode_flags(flags)), flags);

// Build and parse a real query
let pkt = build_query(0x1337, b"maraca.dev", QTYPE_A, true).unwrap();
let hdr = decode_header(&pkt).unwrap();
assert_eq!(hdr.id, 0x1337);
assert!(decode_flags(hdr.flags).rd);
let (name, qt, qc, end) = decode_question(&pkt, 12).unwrap();
assert_eq!(name.as_slice(), b"maraca.dev");
assert_eq!((qt, qc), (QTYPE_A, dns_wire::QCLASS_IN));
assert_eq!(end, pkt.len());

// Compression pointers decode through the referenced name; cycles are rejected
let cyclic: [u8; 2] = [0xC0, 0x00];
assert_eq!(decode_qname(&cyclic, 0), None);
```

## Verify

```sh
maraca audit                # 100% full_spec (9/9), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 1/1 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (9/9)
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).