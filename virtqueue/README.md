# virtqueue

**100% mathematically spec-verified** (`12/12 full_spec`, `0` axioms, `0` holes, `12/12` proof-level mutants killed = `100.0%`) VirtIO 1.2 Split Virtqueue: descriptor allocator, avail/used ring engine, and cycle-safe descriptor chain walker — every public function carries an exact value-level AnTT `ensures` contract.

## Highlights

- **Exact ring state in AnTT:** descriptor allocation, free, chain publication, and used-ring push/pop are each proved equal to value-level specs (`alloc_desc_ok`, `free_desc_tag`, `push_used_ok`, `pop_used_ok`) with full post-state of every ring array and index.
- **Cycle-safe walker:** `walk_chain` is proved via `walk_chain_spec` to return exactly the visited chain (bounded by `qsize`) or `CycleDetected`/`InvalidDescIndex` — no infinite loops on hostile descriptor graphs.
- **u16 wrap semantics:** `avail_idx`/`used_idx`/`last_used_idx` advance mod `U16_MOD = 65536`; `NO_DESC = 65535` sentinel per VirtIO 1.2.
- **Queue-size gate:** `new` accepts power-of-two `qsize` in `2..=4096` (`valid_qsize_b`), rejecting everything else with `InvalidQueueSize`.

## Install

```sh
maraca add virtqueue
```

```toml
[dependencies]
virtqueue = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `SplitVirtqueue::new(qsize) -> Result<_, Error>` | `Err(InvalidQueueSize)` iff `valid_qsize_b qsize ≡ false`; else exact zeroed rings, `num_free = qsize`, chained free list |
| `queue_size() / free_count() / avail_idx() / used_idx() -> u16` | each equals the corresponding exact ring/index value |
| `alloc_desc() -> Option<u16>` | `Some(id)` iff `alloc_desc_ok`: exact head-slot pop, flags reset, `num_free - 1`; `None` when exhausted |
| `free_desc(id) -> Result<(), Error>` | equals `free_desc_tag`: `Ok` resets slot and pushes to free list; `InvalidDescIndex` / `DoubleFree` leave state unchanged |
| `add_chain(bufs) -> Result<u16, Error>` | publishes head into `avail` ring at `avail_idx % qsize`, `avail_idx + 1 mod 65536`, consumes exactly `length bufs` descriptors; `EmptyChain`/`QueueFull` on failure |
| `walk_chain(head) -> Result<Vec<VirtqDesc>, Error>` | equals `walk_chain_spec`: exact visited list (`1 <= len <= qsize`) or `CycleDetected` / `InvalidDescIndex` |
| `push_used(head, bytes) -> Result<(), Error>` | writes `(head, bytes)` at `used_idx % qsize`, bumps `used_idx` mod 65536 |
| `pop_used() -> Option<(u16, u32)>` | equals `pop_used_ok`: exact next completed entry, `None` iff drained |
| `free_chain(head) -> Result<usize, Error>` | equals `free_chain_spec`: exact reclamation count and post-free-list state, or `CycleDetected`/`DoubleFree` |

## Usage

```rust
use virtqueue::SplitVirtqueue;

let mut vq = SplitVirtqueue::new(256).unwrap();
assert!(vq.alloc_desc().is_some());

// Scatter-gather chain: (addr, len, device_writable)
let head = vq.add_chain(&[(0x1000, 4096, true), (0x2000, 512, false)]).unwrap();
let descs = vq.walk_chain(head).unwrap();
assert_eq!(descs.len(), 2);

vq.push_used(head, 4096).unwrap();
assert_eq!(vq.pop_used(), Some((head, 4096)));
assert_eq!(vq.free_chain(head).unwrap(), 2);
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (12/12)
maraca audit                       # 100% full_spec (12/12), 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](LICENSE).