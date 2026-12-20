# proptest_rt

Formally verified Property-Based Testing and Fault Injection library for Rattle programs and distributed/async simulations.

## Overview

This library provides:

1. **Deterministic Seeded PRNG** (`RngState`): SplitMix64 algorithm with verified contracts for generation and range constraints
2. **Monotone Shrinkers**: Verified shrinkage sequences guaranteeing termination and monotone decrease
3. **Property Test Runner**: Deterministic test harness with configurable trials and shrink limits
4. **Fault Injection Engine**: Deterministic fault policy evaluation with verified budget bounds
5. **Network Partition Matrix**: Symmetric partition tracking with isolate/heal operations

## What is Formally Proved

### PRNG (`RngState`)

- `new(seed)`: State initialized via SplitMix64 XOR
- `next_u64()`: SplitMix64 mixing function
- `gen_bool()`: Returns true or false
- `gen_range_u64(lo, hi)`: Result in range [lo, hi) with `lo ≤ result < hi`
- `gen_range_i64(lo, hi)`: Result in range [lo, hi) with `(lo ≤ result) × (result < hi)`
- `gen_bytes(len)`: Output vector has exact length `len`
- `gen_ascii_string(len)`: String has length `len` with all bytes in [0x20, 0x7E]

### Shrinkers

- `shrink_u64(val, target)`: 64-element candidate sequence; when target ≤ val, all candidates are strictly less than val
- `shrink_i64(val)`: Candidates with decreasing absolute value toward 0, at most 64 elements
- `shrink_vec_u64(xs)`: Candidate vectors with length strictly less than original
- `shrink_step_u64(val, target)`: Binary search shrink; returns None if val = target, else a step strictly between target and val

### Property Test Runner

- `run_u64_prop(config, seed, prop)`: Trial count ≤ config.num_trials; shrink steps ≤ config.max_shrink_steps
- `run_pair_u64_prop(config, seed, prop)`: Same contracts as unary variant

### Fault Injection

- `FaultInjector::new(policy)`: Initial injected_count = 0
- `decide_fault(rng, step)`: 
  - When rate_ppm = 0, always returns Pass
  - Injected count never exceeds max_faults
- `corrupt_byte_at(data, offset, xor_mask)`: Output length equals input length; byte at offset flipped with XOR

### Partition Matrix

- `PartitionTable::new(n)`: Internal state size n²
- `is_partitioned(a, b)`: Returns true or false
- `isolate_node(a, b)`: Creates symmetric partition (both directions set)
- `heal_node(a, b)`: Removes symmetric partition
- `heal_all()`: Resets all partitions

## Public API

### Types

```rattle
pub struct RngState { pub state: u64 }
pub struct PropConfig { pub num_trials: usize, pub max_shrink_steps: usize }
pub struct PropResult { pub seed: u64, pub trial_count: usize, pub shrink_steps_used: usize, pub failed: bool }
pub enum FaultKind { Pass, Drop, Delay, Duplicate, CorruptByte, Partition, DiskFail }
pub struct FaultPolicy { pub rate_ppm: u64, pub max_faults: u64, pub fault_kind: FaultKind }
pub enum FaultDecision { Pass, Inject(FaultKind) }
pub struct FaultInjector { pub policy: FaultPolicy, pub injected_count: u64 }
pub struct PartitionTable { pub partitioned: Vec<bool> }
```

### Functions

```rattle
// PRNG generation
pub fn shrink_u64(val: u64, target: u64) -> Vec<u64>
pub fn shrink_i64(val: i64) -> Vec<i64>
pub fn shrink_vec_u64(xs: &[u64]) -> Vec<Vec<u64>>
pub fn shrink_step_u64(val: u64, target: u64) -> Option<u64>

// Property test runner
pub fn run_u64_prop(config: PropConfig, seed: u64, prop: impl Fn(u64) -> bool + Drop) -> PropResult
pub fn run_pair_u64_prop(config: PropConfig, seed: u64, prop: impl Fn(u64, u64) -> bool + Drop) -> PropResult

// Fault injection (on FaultInjector and PartitionTable)
pub fn FaultInjector::new(policy: FaultPolicy) -> FaultInjector
pub fn FaultInjector::decide_fault(&mut self, rng: &mut RngState, step: u64) -> FaultDecision
pub fn FaultInjector::corrupt_byte_at(data: &[u8], offset: usize, xor_mask: u8) -> Vec<u8>
pub fn PartitionTable::new(n: usize) -> PartitionTable
pub fn PartitionTable::is_partitioned(&self, a: usize, b: usize) -> bool
pub fn PartitionTable::isolate_node(&mut self, a: usize, b: usize)
pub fn PartitionTable::heal_node(&mut self, a: usize, b: usize)
pub fn PartitionTable::heal_all(&mut self)
```

## Usage Example

```rattle
use proptest_rt::*;

// Create a deterministic PRNG
let mut rng = RngState::new(42);

// Generate test inputs
let test_val = rng.gen_range_u64(0, 1000);
let bytes = rng.gen_bytes(16);
let ascii_str = rng.gen_ascii_string(10);

// Run property tests
let config = PropConfig {
    num_trials: 100,
    max_shrink_steps: 10,
};
let result = run_u64_prop(config, 42, |x| x < 500);

// Inject faults deterministically
let policy = FaultPolicy {
    rate_ppm: 100_000,  // 10% fault rate
    max_faults: 5,
    fault_kind: FaultKind::Drop,
};
let mut injector = FaultInjector::new(policy);
let decision = injector.decide_fault(&mut rng, 0);

// Corrupt data
let data = [0x41, 0x42, 0x43];
let corrupted = FaultInjector::corrupt_byte_at(&data, 1, 0xFF);

// Simulate network partitions
let mut table = PartitionTable::new(4);
table.isolate_node(0, 1);
assert!(table.is_partitioned(0, 1));
table.heal_all();
```

## Verification

All public functions carry machine-checked AnTT contracts in `specs/Lib.antt`. The library is fully verified with:

- **Zero axioms**
- **Zero proof holes**
- **Zero unproved modules**
- **Comprehensive test suite** covering happy paths, edge cases, and adversarial inputs

Build and test:

```bash
cd /home/akul/DevProjects/rattle-seeds/proptest_rt
bazel run //:proptest_rt.dev
bazel test //:proptest_rt.tests.dev
```

Or with maraca:

```bash
maraca shake
```

## License

Apache-2.0

## Repository

https://github.com/apenugon/rattle-seeds