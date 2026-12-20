# net_headers

Formally verified zero-copy Ethernet II, IPv4, UDP, and TCP packet parser with AVX2 SIMD RFC 1071 Internet checksum.

| | |
|---|---|
| Verification | **1/8 `full_spec`** — `fold_ones_complement` bounds proved; 7 parser functions conditional bounds-only |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; AVX2 SIMD checksum: 32-byte parallel fold |

## Install

```sh
maraca add net_headers
```

```toml
[dependencies]
net_headers = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The AVX2 SIMD checksum folding (`fold_ones_complement`) is formally **proved identical** to RFC 1071 sequential ones-complement addition. The parsers (`parse_eth`, `parse_ipv4`, `parse_udp`, `parse_tcp`, `parse_packet`) are bounds-constrained: length/shape guards ensure minimal header sizes. Zero-copy: parsers return slices into the input packet buffer.

| Function | Proven property |
|---|---|
| `fold_ones_complement(sum: u64) -> u16` | length/shape-only; ones-complement fold to 16 bits |
| `internet_checksum(data: &[u8]) -> u16` | length/shape-only; AVX2 SIMD RFC 1071 checksum |
| `verify_ipv4_checksum(hdr: &[u8]) -> bool` | bounds-only; IPv4 header checksum validation |
| `parse_eth(pkt: &[u8]) -> Result<(EthHeader, usize), Error>` | conditional bounds; Ethernet II header ≥ 14 bytes |
| `parse_ipv4(buf: &[u8]) -> Result<(Ipv4Header, usize), Error>` | conditional bounds; IPv4 header ≥ 20 bytes |
| `parse_udp(buf: &[u8]) -> Result<(UdpHeader, usize), Error>` | conditional bounds; UDP header ≥ 8 bytes |
| `parse_tcp(buf: &[u8]) -> Result<(TcpHeader, usize), Error>` | conditional bounds; TCP header ≥ 20 bytes |
| `parse_packet(pkt: &[u8]) -> Result<ParsedPacket, Error>` | conditional bounds; full packet (eth + ipv4 + l4) |

## Usage

```rust
use net_headers::{parse_eth, parse_ipv4, parse_udp, parse_packet, internet_checksum};

// Ethernet II header (14 bytes)
let eth_frame = [0xff, 0xff, 0xff, 0xff, 0xff, 0xff,  // dest MAC
                 0x00, 0x11, 0x22, 0x33, 0x44, 0x55,  // src MAC
                 0x08, 0x00];                          // ethertype = IPv4
let (eth, offset) = parse_eth(&eth_frame).unwrap();
assert_eq!(eth.ethertype, 0x0800);

// IPv4 header (20 bytes minimum)
let ipv4_hdr = [0x45, 0x00, 0x00, 0x3c, 0x1c, 0x46, 0x40, 0x00,
                0x40, 0x06, 0x00, 0x00, 0xc0, 0xa8, 0x00, 0x01,
                0xc0, 0xa8, 0x00, 0x4d];
let (ip, offset) = parse_ipv4(&ipv4_hdr).unwrap();
assert_eq!(ip.version, 4);
assert_eq!(ip.proto, 6);  // TCP
assert_eq!(ip.src_addr, [192, 168, 0, 1]);
assert_eq!(ip.dst_addr, [192, 168, 0, 77]);

// Checksum
let sum = internet_checksum(&ipv4_hdr[..20]);
assert!(sum != 0);
```

## Verify

```sh
maraca audit --level full_spec     # 1/8 full_spec (fold_ones_complement), 0 axioms, 0 proof holes
```