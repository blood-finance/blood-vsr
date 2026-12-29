# Contributing to `blood-vsr`

`blood-vsr` is a pure, deterministic, zero-capability (`caps: []`) Viewstamped Replication (VRR 2012) consensus state machine and VOPR fault simulator.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Consensus safety (Agreement & Prefix Consistency):** For every pair of replicas `(a, b)` and every `op <= min(commit_a, commit_b)`, `log_a[op] == log_b[op]`; any two `Normal` replicas in the same view agree on every op up to `min(op_a, op_b)`.
- **Deterministic view changes:** `normal_view` only advances when entering `Normal` status; new primaries select the log with highest `(old_normal_view, op_num)` across a distinct quorum of `DoViewChange` records and set `commit_num = max(commit_nums)`.
- **Bit-reproducible simulation:** `run_vsr_sim` must remain 100% deterministic from `SimConfig.seed` (SplitMix64 PRNG, zero ambient entropy or clocks).

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --seeds 0:100 --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers pass `blood check` cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
