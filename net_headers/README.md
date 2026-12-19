# net_headers

Formally verified zero-copy Ethernet II, IPv4, UDP, and TCP packet parser with AVX2 SIMD RFC 1071 Internet checksum.

```
maraca add net_headers
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- NIC drivers: fast ingress header decode with hardware-friendly, allocation-free parsing.
- Kernel network stacks: IPv4 checksum verification and L4 demultiplexing.
- XDP/eBPF-style fast path and packet filters: safe parsing of adversarial frames.
- Hypervisors: virtual switch / vhost inspection of guest traffic.

## Public API

| Item | Description |
| --- | --- |
| `ETHERTYPE_IPV4/ARP/IPV6`, `IPPROTO_ICMP/TCP/UDP` | protocol constants |
| `Error` | `TooShort`, `InvalidVersion`, `InvalidHeaderLength`, `InvalidChecksum`, `UnsupportedEtherType` |
| `EthHeader`, `Ipv4Header`, `UdpHeader`, `TcpHeader`, `L4Header`, `ParsedPacket` | parsed header structs |
| `fold_ones_complement(sum) -> u16` | RFC 1071 ones'-complement fold |
| `internet_checksum(&[u8]) -> u16` | AVX2 `u32x8` SIMD RFC 1071 checksum |
| `verify_ipv4_checksum(&[u8]) -> bool` | header checksum validity (sum == 0) |
| `parse_eth`, `parse_ipv4`, `parse_udp`, `parse_tcp` | zero-copy per-layer parsers (return header + length) |
| `parse_packet(&[u8]) -> Result<ParsedPacket, Error>` | full L2→L3→L4 pipeline with payload bounds |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`ValidU16`, `EthHeaderLen = 14`,
`MinIpv4Len = 20`, `UdpHeaderLen = 8`, `MinTcpLen = 20`); every public function is verified:

- Checksum functions ensure `ValidU16 result` (`< 2^16`); SIMD accumulation is proven
  overflow-free via bounded batches.
- Each parser ensures the returned header length equals the spec constant
  (`EthHeaderLen`, `UdpHeaderLen`) or lies in `[MinIpv4Len, buf.len()]` / `[MinTcpLen, buf.len()]`.
- `parse_ipv4` ensures the RFC 1071 header checksum verified on every `Ok`.
- `parse_packet` ensures `payload_offset + payload_len ≤ length pkt` — zero-copy payload
  bounds hold even for truncated or malformed packets.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let pkt = parse_packet(&frame).unwrap();
match pkt.l4 {
    L4Header::Tcp(t) if t.src_port == 443 => route_https(pkt.payload_offset, pkt.payload_len),
    _ => drop(pkt),
}
```

## License

Apache-2.0. See [LICENSE](LICENSE).