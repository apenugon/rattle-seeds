# slab_pool

**100% mathematically spec-verified** (`7/7 full_spec`, `0` axioms, `0` holes, `9/9` proof-level mutants killed = `100.0%`) O(1) generation-counted slab/freelist pool allocator (`kmem_cache` / kernel handle table) with ABA-safe handles: zero heap allocation after `new`, exact freelist initialization, zero double-free, and generational protection against stale-handle reuse.

## Highlights

- **Every state transition is an exact AnTT spec:** `alloc`, `free`, and `is_live` are proved equal to `alloc_ok_spec`, `free_ok_spec`, and `is_live_spec` in `specs/Lib.antt`, including full post-state of `free_head`, `next_free`, `occupied`, `generations`, and `live`.
- **ABA safety by generation:** `free` bumps the slot generation via `next_gen_spec g = (g + 1) % 2^32`; a stale handle fails the `generations[idx] == handle.generation` check in `is_live`/`free` instead of aliasing a reused slot.
- **Exact counters:** `live_count`/`free_count` are proved equal to saturating arithmetic (`sat_add_u64_spec`, `sat_sub_spec`).
- **Deterministic init:** `new` is proved to produce `free_head = init_free_head_spec cap` and a chained `next_free` list per `init_next_free_spec`; `EMPTY_HEAD = u32::MAX` sentinel.

## Install

```sh
maraca add slab_pool
```

```toml
[dependencies]
slab_pool = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `SlabPool::new(capacity) -> SlabPool` | `requires capacity < 2^32 - 1`; exact freelist init, all generations `= 1`, none occupied |
| `capacity() -> usize` | equals fixed pool capacity |
| `live_count() -> usize` | equals exact live count |
| `free_count() -> usize` | equals saturating `cap - live` (`sat_sub_spec`) |
| `alloc() -> Option<Handle>` | `Some` iff `alloc_ok_spec`; returns head slot with its current generation, `live + 1`, slot marked occupied; `None` when exhausted (state unchanged) |
| `is_live(handle) -> bool` | equals `is_live_spec`: in-bounds, occupied, and generation matches |
| `free(handle) -> bool` | equals `free_ok_spec`: on success marks free, bumps generation mod 2^32, pushes onto freelist, `live - 1`; stale/double-free returns `false` with state unchanged |

## Usage

```rust
use slab_pool::SlabPool;

let mut pool = SlabPool::new(1024);
let h = pool.alloc().unwrap();          // O(1), generation 1
assert!(pool.is_live(h));

assert!(pool.free(h));                  // bumps generation to 2
assert!(!pool.is_live(h));              // stale handle rejected
assert!(!pool.free(h));                 // double-free rejected, state unchanged

let h2 = pool.alloc().unwrap();
assert_ne!(h2.generation, h.generation); // ABA-safe: fresh generation
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (9/9)
maraca audit                       # 7/7 full_spec — Fully Spec-Verified, PASSED
```

## License

Apache-2.0 — see [LICENSE](LICENSE).