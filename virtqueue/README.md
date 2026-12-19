# virtqueue

Formally verified VirtIO 1.2 Split Virtqueue descriptor allocator, ring engine, and cycle-safe chain walker.

```
maraca add virtqueue
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- VirtIO drivers: virtio-net, virtio-blk, virtio-console scatter-gather ring setup.
- VMM/hypervisor device backends: consuming guest descriptor chains safely.
- paravirtualized block/network stacks in microkernels.
- Untrusted-guest hardening: adversarial rings can't cause OOB indexing or infinite chains.

## Public API

| Item | Description |
| --- | --- |
| `VRING_DESC_F_NEXT`, `VRING_DESC_F_WRITE`, `VRING_DESC_F_INDIRECT` | descriptor flag constants (VirtIO 1.2 §2.7.5) |
| `VirtqDesc { pub addr, pub len, pub flags, pub next }` | 16-byte split-ring descriptor |
| `Error` | `InvalidQueueSize`, `QueueFull`, `EmptyChain`, `InvalidDescIndex`, `CycleDetected`, `DoubleFree` |
| `SplitVirtqueue::new(qsize)` | queue with power-of-two `qsize` in `2..=4096` |
| `queue_size` / `free_count` / `avail_idx` / `used_idx` | ring state queries |
| `alloc_desc` / `free_desc` | O(1) single-descriptor free-list management |
| `add_chain(&[(addr, len, writable)])` | build S-G chain, publish head into avail ring |
| `walk_chain(head)` | cycle-safe walk, bounded by `qsize` steps |
| `push_used(head_id, bytes_written)` / `pop_used()` | device/driver used-ring endpoints |
| `free_chain(head)` | cycle-safe bulk chain release |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`ValidQueueSize`, `ValidDescIdx`); every public
function is verified:

- `new` ensures `ValidQueueSize qsize` (power of two, `2 ≤ n ≤ 4096`) and `num_free ≡ qsize`.
- `alloc_desc` / `free_desc` / `add_chain` / `push_used` ensure `ValidDescIdx qsize` on every index.
- `walk_chain` ensures any `Ok` chain has `1 ≤ length ≤ qsize` — termination proven even on
  adversarial guest rings (strict cycle detection).
- `free_chain` ensures the freed count is in `1..=qsize`.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let mut vq = SplitVirtqueue::new(16).unwrap();
let head = vq.add_chain(&[(0x1000, 512, false), (0x2000, 4096, true)]).unwrap();
assert_eq!(vq.walk_chain(head).unwrap().len(), 2);
vq.push_used(head, 512).unwrap();
assert_eq!(vq.pop_used(), Some((head, 512)));
assert_eq!(vq.free_chain(head), Ok(2));
```

## License

Apache-2.0. See [LICENSE](LICENSE).