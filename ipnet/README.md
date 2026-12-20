# ipnet

Formally verified zero-allocation IPv4 & IPv6 address, CIDR subnet parser, formatter, bitmask and containment library. Every public function proved equal to exact mathematical specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec`** — 15/15 functions proved against exact byte-list and big-endian integer specifications |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add ipnet
```

```toml
[dependencies]
ipnet = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Exact big-endian u32 packing, strict dotted-quad IPv4 parser with octet validation (0-255, no leading zeros), CIDR prefix parsing, exact IPv4 containment via netmask bitwise, IPv6 8-group full parser, 128-bit CIDR containment, ASCII IPv4 formatting.

| Function | Proven property |
|---|---|
| `parse_ipv4(s) -> Result<Ipv4Addr, IpError>` | equals `parse_ipv4_spec`: strict 4-octet dotted-quad (0-255, no leading zeros, exactly 15 bytes) |
| `ipv4_to_u32(ip) -> u32` | equals `ipv4_to_u32_spec`: exact big-endian octet packing (a<<24 \| b<<16 \| c<<8 \| d) |
| `ipv4_from_u32(v) -> Ipv4Addr` | equals `ipv4_from_u32_spec`: exact big-endian unpacking |
| `ipv4_netmask(prefix_len) -> Option<u32>` | equals `ipv4_netmask_spec`: Some((2³²-1)×2^(32-p)) if p≤32, None otherwise |
| `parse_ipv4_net(s) -> Result<Ipv4Net, IpError>` | equals `parse_ipv4_net_spec`: IPv4 address + CIDR prefix 0..=32 |
| `ipv4_net_contains(net, ip) -> bool` | equals `ipv4_net_contains_spec`: exact netmask bitwise containment |
| `ipv4_network_addr(net) -> Ipv4Addr` | equals `ipv4_network_addr_spec`: addr & mask (or addr if prefix > 32) |
| `ipv4_broadcast_addr(net) -> Ipv4Addr` | equals `ipv4_broadcast_addr_spec`: addr \| (0xFFFFFFFF - mask) |
| `ipv4_is_private(ip) -> bool` | equals `ipv4_is_private_spec`: exact RFC 1918 10/8, 172.16/12, 192.168/16 |
| `ipv4_is_loopback(ip) -> bool` | equals `ipv4_is_loopback_spec`: exact first octet = 127 |
| `format_ipv4(octets) -> Vec<u8>` | equals `format_ipv4_spec`: exact decimal ASCII dotted-quad |
| `parse_ipv6_full(s) -> Result<Ipv6Addr, IpError>` | equals `parse_ipv6_full_spec`: exact 39-byte 8-group full form (4 hex per group) |
| `ipv6_net_contains(net, ip) -> bool` | equals `ipv6_net_contains_spec`: exact 128-bit 8-segment CIDR containment |

## Usage

```rust
use ipnet::{parse_ipv4, ipv4_to_u32, ipv4_from_u32, ipv4_netmask, parse_ipv4_net, 
            ipv4_net_contains, format_ipv4};

// Strict IPv4 parsing
let ip = parse_ipv4(b"192.168.1.1").unwrap();
assert_eq!(ip.octets, [192, 168, 1, 1]);
assert!(parse_ipv4(b"256.1.1.1").is_err());    // octet > 255
assert!(parse_ipv4(b"01.1.1.1").is_err());     // leading zero

// Big-endian packing
let v = ipv4_to_u32(ip);
assert_eq!(v, 3232235777);
assert!(ipv4_to_u32(ipv4_from_u32(v)) == v);

// Netmask
assert_eq!(ipv4_netmask(24), Some(4294967040));
assert_eq!(ipv4_netmask(32), Some(4294967295));
assert!(ipv4_netmask(33).is_none());

// CIDR containment
let net = parse_ipv4_net(b"192.168.0.0/16").unwrap();
assert!(ipv4_net_contains(net, parse_ipv4(b"192.168.1.1").unwrap()));
assert!(!ipv4_net_contains(net, parse_ipv4(b"192.169.1.1").unwrap()));

// Formatting
assert_eq!(format_ipv4(&[10, 20, 30, 40]), b"10.20.30.40");
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```