# slab_pool

Formally verified O(1) generation-counted slab/freelist pool allocator (`kmem_cache` / kernel handle table). Guarantees O(1) `alloc`, `free`, and `is_live` with zero heap allocation after creation, exact freelist initialization, zero double-free, and generational ABA protection against stale handle reuse.

| | |
|---|---|
| Verification | **100% `full_spec`** — every operation proved against the exact state-transition spec in `specs/Lib.antt` (`alloc_ok_spec`, `free_ok_spec`, `is_live_spec`, `next_gen_spec`) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`; O(1) per operation; no allocation after `new` |

## Install

```sh
maraca add slab_pool
```

```toml
[dependencies]
slab_pool = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `SlabPool::new(capacity) -> SlabPool` | requires `capacity < 2³² − 1`; exact intrusive freelist `init_next_free_spec` / `init_free_head_spec`, all generations initialized to 1, `live = 0`, all slots unoccupied |
| `capacity() -> usize` | exactly the requested capacity |
| `live_count() -> usize` | exactly the live-slot count |
| `free_count() -> usize` | equals `sat_sub_spec cap live`: exact saturating `capacity − live` |
| `alloc() -> Option<Handle>` | equals `alloc_ok_spec`: `None` iff freelist empty (pool unchanged); otherwise hands out exactly `free_head` with its current generation, pops the freelist, marks occupied, `live + 1` |
| `is_live(handle) -> bool` | equals `is_live_spec`: true iff slot index is in range, marked occupied, **and** generation matches — stale handles never pass |
| `free(handle) -> bool` | equals `free_ok_spec`: `false` (state untouched) on stale/double-free/out-of-range handles; on success marks free, pushes onto freelist head, `live − 1`, and bumps the slot generation via `next_gen_spec` (ABA protection) |

`Handle { index: u32, generation: u32 }` is a generational reference; a freed-then-reused slot has a different generation, so stale handles fail `is_live` and `free` forever.

## Usage

```rust
use slab_pool::SlabPool;

let mut pool = SlabPool::new(4);
assert_eq!(pool.free_count(), 4);

let h = pool.alloc().unwrap();
assert!(pool.is_live(h));
assert_eq!(pool.live_count(), 1);

// O(1) free with generation bump
assert!(pool.free(h));
assert!(!pool.is_live(h));      // stale handle is rejected

// Double-free / stale-handle safety: second free changes nothing
assert!(!pool.free(h));
assert_eq!(pool.live_count(), 0);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```