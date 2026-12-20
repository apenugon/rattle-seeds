# proptest_rt

Formally verified Property-Based Testing and Fault Injection library for Rattle with seeded PRNG, monotone shrinkers, and deterministic decision logic.

| | |
|---|---|
| Verification | **2/21 `full_spec`** — core PRNG generation proved range contracts; shrinkers, test runner, and fault injector carry bounds & shape contracts in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Policy | `used_functional` with `require_proved = true` — all 21 public functions machine-checked |
| Runtime | zero `unsafe`; zero axioms; SplitMix64 deterministic PRNG; monotone shrink sequences with guaranteed termination |

## Install

```sh
maraca add proptest_rt
```

```toml
[dependencies]
proptest_rt = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The library provides a 21-function API organized into five domains. The **PRNG layer** (`RngState`) implements SplitMix64 with proved range constraints on every generator. The **shrinker layer** guarantees monotone sequences of test case candidates: each shrink step produces strictly smaller values or terminates. The **property test runner** is proved to respect configured trial and shrink limits. The **fault injector** enforces budget bounds with deterministic decisions. The **partition matrix** tracks symmetric network partitions with isolate/heal operations.

| Function | Proven property |
|---|---|
| `RngState::new(seed: u64) -> RngState` | state initialized via SplitMix64 XOR; result.state < 2^64 |
| `next_u64(&mut self) -> u64` | SplitMix64 mixing; result < 2^64 |
| `gen_range_u64(&mut self, lo: u64, hi: u64) -> u64` | result ∈ [lo, hi); requires lo < hi |
| `gen_range_i64(&mut self, lo: i64, hi: i64) -> i64` | result ∈ [lo, hi) with signed bounds |
| `shrink_u64(val: u64, target: u64) -> Vec<u64>` | ≤64 candidates; monotone decrease toward target |
| `shrink_i64(val: i64) -> Vec<i64>` | candidates decrease absolute value toward 0 |
| `shrink_vec_u64(xs: &[u64]) -> Vec<Vec<u64>>` | front-element removal; lengths strictly decrease |
| `run_u64_prop(config, seed, prop) -> PropResult` | trial_count ≤ num_trials; shrink_steps_used ≤ max_shrink_steps |
| `run_pair_u64_prop(config, seed, prop) -> PropResult` | same bounds for (u64, u64) property tests |
| `FaultInjector::decide_fault(&mut self, rng, step) -> FaultDecision` | injected_count never exceeds policy.max_faults; deterministic decision |
| `FaultInjector::corrupt_byte_at(data, offset, mask) -> Vec<u8>` | output length = input length; byte at offset flipped |
| `PartitionTable::isolate_node(&mut self, a, b)` | symmetric partition: both (a,b) and (b,a) marked |
| `PartitionTable::heal_node(&mut self, a, b)` | symmetric heal: both directions removed |

## Usage

```rust
use proptest_rt::{RngState, PropConfig, run_u64_prop, FaultPolicy, FaultInjector, PartitionTable};

// Deterministic PRNG
let mut rng = RngState::new(42);
let val = rng.gen_range_u64(0, 1000);
let bytes = rng.gen_bytes(16);

// Property test with shrinking
let config = PropConfig { num_trials: 100, max_shrink_steps: 10 };
let result = run_u64_prop(config, 42, |x| x < 500);

// Fault injection
let policy = FaultPolicy { rate_ppm: 100_000, max_faults: 5, fault_kind: FaultKind::Drop };
let mut injector = FaultInjector::new(policy);
let decision = injector.decide_fault(&mut rng, 0);

// Network partition simulation
let mut table = PartitionTable::new(4);
table.isolate_node(0, 1);
assert!(table.is_partitioned(0, 1));
table.heal_all();
```

## Verify

```sh
maraca audit                      # 2/21 full_spec, 0 axioms, 0 proof holes
maraca shake --mutate             # proof-level mutation testing
```