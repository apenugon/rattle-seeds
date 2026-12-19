# buddy_alloc

Formally verified O(log N) binary buddy physical page-frame allocator with alignment and bounds proofs.

```
maraca add buddy_alloc
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- Kernel physical page managers: order-indexed PFN allocation up to 2^20 pages (4 GiB).
- Huge-page backing: order 9 (2 MiB) and order 18 (1 GiB) contiguous blocks.
- Bootloaders: early physical memory carve-outs before the main allocator exists.
- Hypervisors / VMMs: guest RAM slot allocation with alignment guarantees.

## Public API

| Item | Description |
| --- | --- |
| `MAX_ORDER: usize` | maximum order (20 → up to 1M pages) |
| `Error` | `InvalidCapacity`, `InvalidOrder`, `UnalignedBlock`, `OutOfBounds`, `DoubleFree` |
| `buddy_index(pfn, order) -> usize` | O(1) buddy lookup `pfn ^ (1 << order)` |
| `BuddyAllocator { … }` | implicit binary tree + per-order free lists |
| `BuddyAllocator::new(max_order)` | manage `2^max_order` pages |
| `total_pages` / `free_pages` / `used_pages` | accounting queries |
| `alloc(order) -> Option<usize>` | allocate aligned `2^order` block in O(log N) |
| `dealloc(pfn, order) -> Result<(), Error>` | free + coalesce free buddies in O(log N) |
| `is_allocated(pfn, order) -> bool` | live-block query |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`MaxOrder`, `ValidOrder`, `ValidBlock`,
`buddy_spec`); every public function is verified:

- `alloc` ensures `order ≤ max_order ∧ ValidBlock total_pages pfn order`, i.e. the returned PFN
  is naturally aligned (`pfn % 2^order ≡ 0`) and in bounds (`pfn + 2^order ≤ total`).
- `dealloc` ensures the same `ValidBlock` invariant on success and rejects double frees.
- `buddy_index` ensures exact `bit_xor pfn (2^order)` buddy semantics.
- Accounting: `used_pages + free_pages ≤ total_pages`.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let mut ba = BuddyAllocator::new(10).unwrap(); // 1024 pages
let pfn = ba.alloc(0).unwrap();                // one 4 KiB page
let b = ba.alloc(0).unwrap();
assert_eq!(buddy_index(pfn, 0), b);            // pfn and its buddy
ba.dealloc(pfn, 0).unwrap();
assert_eq!(ba.dealloc(pfn, 0), Err(Error::DoubleFree));
```

## License

Apache-2.0. See [LICENSE](LICENSE).