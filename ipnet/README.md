# `ipnet`

Formally verified, zero-allocation IPv4 & IPv6 address, CIDR subnet parser, formatter, netmask, and containment library for Rattle.

## Highlights

- **15/15 `full_spec ★` — Fully Spec-Verified** (`0` axioms, `0` proof holes, **`100.0%` proof-mutation kill rate** via `maraca shake --mutate`).
- **Complete mathematical IPv4 & IPv6 CIDR specs in `specs/Lib.antt`:**
  - `parse_ipv4` / `parse_ipv4_net`: exact strict dotted-quad & CIDR parsers rejecting leading zeros, over-range octets, missing separators, trailing junk, and prefixes `> 32` — proving exact `Ok` values AND every `IpError` variant.
  - `ipv4_to_u32` / `ipv4_from_u32`: exact big-endian 32-bit packing & unpacking.
  - `ipv4_netmask` / `ipv4_net_new` / `ipv4_net_contains` / `ipv4_network_addr` / `ipv4_broadcast_addr`: exact 32-bit bitmask, containment, network base, and broadcast formulas.
  - `ipv4_is_private` / `ipv4_is_loopback`: exact RFC 1918 (`10/8`, `172.16/12`, `192.168/16`) & RFC 1122 (`127/8`) classification.
  - `parse_ipv6_full` / `ipv6_net_new` / `ipv6_net_contains`: exact 39-byte uncompressed 8-group IPv6 parser & 128-bit CIDR containment across all 8 16-bit segments.
  - `format_ipv4`: exact decimal ASCII dotted-quad serializer.

## Quick Start

```toml
# maraca.toml
[dependencies]
ipnet = "0.2.0"
```

```rust
use ipnet::{format_ipv4, ipv4_net_contains, parse_ipv4, parse_ipv4_net};

let net = parse_ipv4_net(b"192.168.1.0/24").unwrap();
let ip = parse_ipv4(b"192.168.1.42").unwrap();
assert!(ipv4_net_contains(net, ip));
assert_eq!(format_ipv4(ip).as_slice(), b"192.168.1.42");
```
