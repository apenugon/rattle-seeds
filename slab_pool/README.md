# slab_pool

Formally verified O(1) generation-counted slab/freelist pool allocator with ABA-safe handles.

```
maraca add slab_pool
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- Kernel handle tables: file descriptors, PIDs, inodes, device instances.
- `kmem_cache`-style fixed-size object pools in OS kernels.
- Hypervisor VMMs: tracking guests, vCPUs, and virtual devices by generational handle.
- Anywhere stale references must be rejected instead of aliasing a reused slot.

## Public API

| Item | Description |
| --- | --- |
| `Handle { pub index: u32, pub generation: u32 }` | generational slot reference |
| `SlabPool { … }` | fixed-capacity intrusive freelist pool |
| `SlabPool::new(capacity) -> SlabPool` | create pool (`capacity < 2^32 - 1`) |
| `capacity()` / `live_count()` / `free_count()` | accounting queries |
| `alloc() -> Option<Handle>` | O(1) slot allocation returning a fresh `Handle` |
| `is_live(handle) -> bool` | O(1) liveness with generation match |
| `free(handle) -> bool` | O(1) free; `false` on stale/double-free, bumps generation |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`ValidSlot`); every public function is verified:

- `new` ensures `result.cap ≡ capacity ∧ result.live ≡ 0` (empty pool invariant).
- `alloc` ensures any returned `Some h` has `ValidSlot cap h.index` (`h.index < cap`).
- `is_live` / `free` ensure `true` results carry `ValidSlot` on the handle index.
- Accounting: `free_count + live_count ≤ cap`; freed slots get a bumped generation so
  stale handles can never alias a reused slot (machine-checked ABA safety).

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let mut pool = SlabPool::new(4);
let h = pool.alloc().unwrap();
assert!(pool.is_live(h));
assert!(pool.free(h));
assert!(!pool.free(h));        // double free rejected
let h2 = pool.alloc().unwrap();
assert!(!pool.is_live(h));     // stale handle: generation bumped
assert!(pool.is_live(h2));
```

## License

Apache-2.0. See [LICENSE](LICENSE).