# cidr

**100% mathematically spec-verified** (`14/14 full_spec`, `0` axioms, `0` holes, `17/17` proof-level mutants killed = `100.0%`) IPv4 CIDR subnet arithmetic, overlap/containment checks, RFC 1918/1122/3927 classification, and an SSRF-safe strict dotted-quad CIDR parser (anti-CVE-2021-28918 octal-IP bypass) for Rattle. Zero heap allocation, zero `unsafe`.

## Highlights

- **Bit-for-bit canonical IPv4 arithmetic:** masks are `pow2(32-prefix)-1` complemented; `/0` and `/32` accepted, `/33+` rejected via `Option<u32>`; `ipv4_host_count` returns `u64` so `/0` (`4_294_967_296`) never overflows.
- **SSRF-safe strict dotted-quad parser:** rejects leading zeros (`0177.0.0.1` → `None`, `127.00.0.1` → `None`) and trailing junk to eliminate the CVE-2021-28918 octal-IP bypass; also rejects `/33+` prefixes and leading-zero prefix lengths.
- **Exact RFC classification:** `ipv4_is_private` (RFC 1918 `10/8`, `172.16/12`, `192.168/16`), `ipv4_is_loopback` (RFC 1122 `127/8`), `ipv4_is_link_local` (RFC 3927 `169.254/16`, includes cloud metadata `169.254.169.254`).

## Quick Start

```sh
maraca add cidr
```

```toml
[dependencies]
cidr = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `ipv4_from_octets(a, b, c, d) -> u32` | equals `ipv4_from_octets_spec`: exact big-endian octet packing |
| `ipv4_to_octets(ip) -> [u8; 4]` | equals `ipv4_to_octets_spec`: exact inverse unpacking |
| `ipv4_mask(prefix_len) -> Option<u32>` | equals `ipv4_mask_spec`: `(0xFFFFFFFF << (32-prefix))` mask, `None` if `prefix > 32` |
| `ipv4_network(ip, prefix_len) -> Option<u32>` | equals `ipv4_network_spec`: `ip & mask(prefix_len)` |
| `ipv4_broadcast(ip, prefix_len) -> Option<u32>` | equals `ipv4_broadcast_spec`: `(ip & mask) | !mask` |
| `ipv4_contains(net_ip, prefix_len, addr) -> Option<bool>` | equals `ipv4_contains_spec`: `(addr & m) == (net_ip & m)` |
| `ipv4_host_count(prefix_len) -> Option<u64>` | equals `ipv4_host_count_spec`: exact `2^(32-prefix)`, `u64` so `/0` never overflows |
| `ipv4_overlaps(ip1, p1, ip2, p2) -> Option<bool>` | equals `ipv4_overlaps_spec`: exact overlap iff networks share an address |
| `ipv4_is_subset(sub, sub_p, sup, sup_p) -> Option<bool>` | equals `ipv4_is_subset_spec`: exact subset relation |
| `ipv4_is_private(ip) -> bool` | equals `ipv4_is_private_spec`: RFC 1918 (`10/8`, `172.16/12`, `192.168/16`) |
| `ipv4_is_loopback(ip) -> bool` | equals `ipv4_is_loopback_spec`: `127/8` |
| `ipv4_is_link_local(ip) -> bool` | equals `ipv4_is_link_local_spec`: `169.254/16` |
| `parse_ipv4(s: &[u8]) -> Option<u32>` | equals `parse_ipv4_spec`: strict dotted-quad, rejects leading zeros, `> 255` octets, trailing junk |
| `parse_ipv4_cidr(s: &[u8]) -> Option<(u32, u8)>` | equals `parse_ipv4_cidr_spec`: strict `a.b.c.d/prefix`, rejects leading zeros in prefix, `/33+` |

## Usage

```rust
use cidr::{ipv4_from_octets, ipv4_to_octets, ipv4_mask, ipv4_network, ipv4_broadcast,
           ipv4_contains, ipv4_host_count, ipv4_overlaps, ipv4_is_subset,
           ipv4_is_private, ipv4_is_loopback, ipv4_is_link_local,
           parse_ipv4, parse_ipv4_cidr};

let ip = ipv4_from_octets(192, 168, 1, 42);
assert_eq!(ipv4_to_octets(ip), [192, 168, 1, 42]);
assert_eq!(ipv4_mask(24), Some(0xFFFF_FF00));

assert_eq!(ipv4_network(ip, 24), Some(ipv4_from_octets(192, 168, 1, 0)));
assert_eq!(ipv4_broadcast(ip, 24), Some(ipv4_from_octets(192, 168, 1, 255)));
assert_eq!(ipv4_contains(ipv4_from_octets(192, 168, 1, 0), 24, ip), Some(true));
assert_eq!(ipv4_host_count(24), Some(256));

// Overlap & subset
let net16 = ipv4_from_octets(10, 20, 0, 0);
let net24 = ipv4_from_octets(10, 20, 3, 0);
assert_eq!(ipv4_overlaps(net16, 16, net24, 24), Some(true));
assert_eq!(ipv4_is_subset(net24, 24, net16, 16), Some(true));

// Classification
assert!(ipv4_is_private(ip));
assert!(ipv4_is_loopback(ipv4_from_octets(127, 0, 0, 1)));
assert!(ipv4_is_link_local(ipv4_from_octets(169, 254, 169, 254)));

// SSRF-safe strict parsing (CVE-2021-28918)
assert_eq!(parse_ipv4(b"192.168.1.42"), Some(ip));
assert_eq!(parse_ipv4(b"0177.0.0.1"), None);   // octal bypass rejected
assert_eq!(parse_ipv4(b"127.00.0.1"), None);   // leading zero rejected
assert_eq!(parse_ipv4_cidr(b"10.20.3.42/24"), Some((ipv4_from_octets(10, 20, 3, 0), 24)));
assert_eq!(parse_ipv4_cidr(b"10.0.0.0/33"), None);
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`14/14` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `17/17` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing |

## Verify

```sh
maraca audit                # 100% full_spec (14/14), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 1/1 test passing
maraca audit --mutate       # 100% proof-level mutation kill rate (17/17)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
## License

Apache-2.0 (declared in [`maraca.toml`](maraca.toml)).