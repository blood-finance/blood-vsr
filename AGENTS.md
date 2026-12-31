# `blood-vsr` — Agent & Contributor Guide

Pure deterministic Viewstamped Replication (VSR) consensus state machine & VOPR fault simulator (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_vsr.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `types.blood` — VSR message types (`Prepare`, `PrepareOk`, `Commit`, `StartViewChange`, `DoViewChange`, `StartView`), statuses, and config
- `replica.blood` — Pure deterministic VSR replica state machine (`needs {}`)
- `sim.blood` — Deterministic multi-replica fault-injection simulator
- `vsr_tests.blood / bench_tests.blood` — Safety/liveness, view-change, partition, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []`; all networking, clocks, and storage are modeled via pure message passing.
- Committed log prefixes must never diverge across partitions, drops, duplicates, or primary crashes.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
