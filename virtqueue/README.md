# virtqueue

Formally verified VirtIO 1.2 Split Virtqueue descriptor allocator, avail/used ring engine, and cycle-safe descriptor chain walker for kernel drivers and VMM backends.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function (12/12) proved equal to the exact VirtIO 1.2 ring semantics in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`, zero panics (`#[total]`) |

## Install

```sh
maraca add virtqueue
```

```toml
[dependencies]
virtqueue = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Rings pinned exactly: `qsize` must be a power of two in `2..=4096`; every descriptor index satisfies `ValidDescIdx qsize`; indices advance mod `U16_MOD = 2¹⁶`.

| Function | Proven property |
|---|---|
| `new(qsize)` | `Err(InvalidQueueSize)` iff not power-of-two in `2..=4096`; `Ok` ⇒ `num_free ≡ qsize`, all rings sized exactly `qsize` |
| `queue_size` / `free_count` / `avail_idx` / `used_idx` | exact reads of the corresponding ring fields |
| `alloc_desc()` | `Some(id)` iff free-list predicate `alloc_desc_ok` holds, `id ≡ free_head`, `ValidDescIdx qsize id`; `None` ⇒ state unchanged |
| `free_desc(id)` | `Err` tags exactly per `free_desc_tag`: `InvalidDescIndex` vs `DoubleFree`; `Ok` ⇒ id back on the free-list, `num_free` incremented |
| `add_chain(bufs)` | `Err(EmptyChain)` iff `bufs` empty; `Ok(head)` ⇒ `ValidDescIdx head`, `avail_idx ≡ (old + 1) mod 2¹⁶`, chain wired with `VRING_NEXT` |
| `walk_chain(head)` | equals `walk_idx_spec` result: `Ok(out)` ⇒ `1 ≤ length out ≤ qsize` (termination proven on adversarial rings); exact `InvalidDescIndex` / `CycleDetected` error tags |
| `push_used(head, len)` | `Ok` ⇒ used ring slot written at `used_idx % qsize` with exactly `(head, len)`, `used_idx ≡ (old + 1) mod 2¹⁶` |
| `pop_used()` | `Some((id, len))` exactly per `pop_used_ok`: reads slot at `last_used_idx % qsize`, advances `last_used_idx` |
| `free_chain(head)` | equals `free_chain_spec`: exact `Ok(freed)` count `1..=qsize` or `InvalidDescIndex` / `CycleDetected` / `DoubleFree` tags |

## Usage

```rust
use virtqueue::SplitVirtqueue;

let mut vq = SplitVirtqueue::new(16).unwrap();
assert_eq!(vq.free_count(), 16);

let head = vq.add_chain(&[(0x1000, 512, false), (0x2000, 4096, true), (0x3000, 16, true)]).unwrap();
assert_eq!(vq.free_count(), 13);
assert_eq!(vq.walk_chain(head).unwrap().len(), 3);

vq.push_used(head, 4096).unwrap();
assert_eq!(vq.pop_used(), Some((head, 4096)));
assert_eq!(vq.free_chain(head), Ok(3));
assert_eq!(vq.free_count(), 16);
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```