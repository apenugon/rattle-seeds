# ipnet

Formally verified zero-allocation IPv4 & IPv6 address, CIDR subnet parser, formatter, bitmask and containment library. All 15 public functions are `#[total]` and proved equal to the exact mathematical specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (15/15)** — every public function proved against exact byte-list / big-endian integer specs |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 8 tests passed) |
| Proof mutation kill rate | **100%** (14/14 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; all functions `#[total]` |

## Install

```sh
maraca add ipnet
```

```toml
[dependencies]
ipnet = "0.2.0"
```

## Types

`IpError` (`EmptyInput`, `BadOctet`, `LeadingZero`, `OverlongInput`, `MissingSeparator`, `TrailingJunk`, `BadPrefix`, `BadGroup`, `BadHexDigit`), `Ipv4Addr { octets: [u8; 4] }`, `Ipv6Addr { segments: [u16; 8] }`, `Ipv4Net { addr, prefix_len }`, `Ipv6Net { addr, prefix_len }` — all `Copy`.

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_ipv4(s) -> Result<Ipv4Addr, IpError>` | ≡ `parse_ipv4_spec`: strict 4-octet dotted-quad (0–255, no leading zeros, no trailing junk) |
| `ipv4_to_u32(ip) -> u32` / `ipv4_from_u32(v) -> Ipv4Addr` | ≡ exact big-endian pack/unpack, mutual round-trip |
| `ipv4_netmask(prefix_len) -> Option<u32>` | ≡ `ipv4_netmask_spec`: exact mask; `None` iff `prefix_len > 32` |
| `ipv4_net_new(addr, prefix_len) -> Result<Ipv4Net, IpError>` | exact CIDR construction, `Err` iff `prefix_len > 32` |
| `parse_ipv4_net(s) -> Result<Ipv4Net, IpError>` | ≡ `parse_ipv4_net_spec`: dotted-quad + `/prefix` (1–2 digits, ≤ 32) |
| `ipv4_net_contains(net, ip) -> bool` | ≡ `ipv4_net_contains_spec`: exact prefix-mask bitwise containment |
| `ipv4_network_addr(net)` / `ipv4_broadcast_addr(net)` | ≡ exact masked base / all-ones host broadcast |
| `ipv4_is_private(ip) -> bool` | ≡ RFC 1918: 10/8, 172.16/12, 192.168/16 |
| `ipv4_is_loopback(ip) -> bool` | ≡ RFC 1122: whole 127/8 block |
| `parse_ipv6_full(s) -> Result<Ipv6Addr, IpError>` | ≡ `parse_ipv6_full_spec`: 8 full uncompressed groups (no `::`) |
| `ipv6_net_new(addr, prefix_len) -> Result<Ipv6Net, IpError>` | exact CIDR construction, `Err` iff `prefix_len > 128` |
| `ipv6_net_contains(net, ip) -> bool` | ≡ `ipv6_net_contains_spec`: segment-wise prefix containment |
| `format_ipv4(ip) -> Vec<u8>` | ≡ `format_ipv4_spec`: exact ASCII dotted-quad |

## Usage

```rust
use ipnet::{ipv4_net_new, ipv4_net_contains, parse_ipv4, parse_ipv4_net, format_ipv4, Ipv4Addr};

assert_eq!(parse_ipv4(b"192.168.1.1").unwrap().octets, [192, 168, 1, 1]);
assert!(parse_ipv4(b"01.2.3.4").is_err()); // leading zero rejected

let net = parse_ipv4_net(b"192.168.1.0/24").unwrap();
assert!(ipv4_net_contains(net, Ipv4Addr { octets: [192, 168, 1, 42] }));
assert_eq!(format_ipv4(Ipv4Addr { octets: [192, 168, 1, 1] }).as_slice(), b"192.168.1.1");

let net8 = ipv4_net_new(Ipv4Addr { octets: [10, 0, 0, 0] }, 8).unwrap();
assert!(ipv4_net_contains(net8, Ipv4Addr { octets: [10, 255, 255, 255] }));
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (15/15), 0 axioms, 0 holes, 14/14 mutants killed
maraca verify           # VERIFIED ✔ — 8 tests passed, 0 proof holes
```