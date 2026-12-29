# `blood-vsr`

> **Experimental / Pre-Alpha — Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). Not audited and not intended for production consensus or real-money workloads yet.

**`blood-vsr`** is a pure, deterministic, zero-capability (`caps: []`) Viewstamped Replication (VRR 2012) consensus state machine and multi-node VOPR fault simulator written in [Blood](https://github.com/anomalyco/blood).

Every protocol step is modeled as pure message values (`Envelope`) over an in-memory `Replica` state machine with **`caps: []`** in `package.blood` and zero production `needs { ... }` host services — keeping consensus logic completely isolated from `.Net`, `.Fs`, `.Clock`, `.Env`, and `.Process` host I/O.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.26 #26b18274`, Apple Silicon `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`{"lexicon": true}`) · 13/13 VM & `-O3` · `--guard=underflow` · `--asan` |
| **Seeded VOPR Sweeps** | `blood test --seeds 0:100 --release --engine native` — **100/100** 3-node & 5-node partition/crash/view-change sweeps |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**18,227 cases**, 123 corpus, 466 edges observed on `Replica.step`) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **94.30%** (248/263 killed, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_vsr_commit_50_ops`: **8.78 µs** (~176 ns/op, ~5.69M ops/sec) · `bench_vsr_sim_200_ticks`: **82.0 µs** (2.0 MiB RSS) |

## Why Blood for Consensus?

In most languages, *"this consensus state machine performs zero network or disk I/O"* is a convention enforced by code review. In Blood, ambient host capabilities are declared in the manifest:

```blood
Package {
    name: "blood_vsr"
    version: "0.1.0"
    caps: []
}
```

With `caps: []` and zero `needs { ... }` clauses across `types.blood`, `replica.blood`, and `sim.blood`, `blood check` rejects accidental host I/O or capability-bearing dependencies at compile time — making deterministic simulation testing (VOPR) a property of the type system.

## Features (`v0.1.0`)

- **Core VSR types (`types.blood`):** `ReplicaStatus` (`Normal`, `ViewChange`, `Recovering`), `LogEntry`, all 7 `VsrMessage` variants (`Prepare`, `PrepareOk`, `Commit`, `StartViewChange`, `DoViewChange`, `StartView`, `RequestPrepare`), `Envelope`, `ClusterConfig` (validated odd `replica_count >= 3`, `quorum() = replica_count / 2 + 1`, `primary_for_view(view) = view % replica_count`), and recoverable `Error` values.
- **Pure deterministic `Replica` state machine (`replica.blood`):**
  - Primary admission via `client_request(client_id, request_num, payload_hash)` with monotonic `op` assignment and idempotent duplicate `(client_id, request_num)` handling (rejecting conflicting payloads with `Error.DuplicateClientConflict`).
  - Full `step(env: Envelope) -> Vec<Envelope>` handling stale-view rejection, distinct quorum ack tracking on `PrepareOk`, cumulative `PrepareOk` commit advancement, `Commit` catch-up, gap repair via `RequestPrepare`, `StartViewChange` quorum collection, `DoViewChange` highest-`(old_normal_view, op_num)` log selection with `commit_num = max(commit_nums)`, and `StartView` log installation with uncommitted-op `PrepareOk` emission.
  - Crash/recovery lifecycle (`crash_to_recovering`, `finish_recovery`), periodic `heartbeat_commit`, and `retransmit_uncommitted`.
  - Zero-copy `committed_log() -> [LogEntry]` slice view and `verify_cluster_safety(replicas)` proving **Agreement**, **Prefix Consistency**, and **Election Safety**.
- **Deterministic multi-node VOPR simulator (`sim.blood`):** SplitMix64 `Rng`, `SimConfig`, `SimReport`, and `run_vsr_sim(config)` driving 3-node or 5-node clusters through message drops, duplicates, reorderings, asymmetric network partitions, primary crash/restart cycles, and view changes — checking `verify_cluster_safety` on **every tick** and asserting linearizable liveness once partitions heal.

## Install

```sh
blood pkg add github:blood-finance/blood-vsr@v0.1.0 --name blood_vsr
```

## Quick Example

```blood
namespace demo

pub fn run_3_node_commit() -> u64 fails { blood_vsr.Error } {
    let config: blood_vsr.ClusterConfig = blood_vsr.ClusterConfig.new(3)?
    let replicas: Vec<blood_vsr.Replica> = [
        blood_vsr.Replica.new(config, 0)?,
        blood_vsr.Replica.new(config, 1)?,
        blood_vsr.Replica.new(config, 2)?,
    ]

    let queue: Vec<blood_vsr.Envelope> = replicas[0].client_request(1, 1, 0xDEAD_BEEFu64)?
    while !queue.is_empty() {
        let wave: Vec<blood_vsr.Envelope> = std.mem.take(mut queue)
        for env in move wave {
            let dst: u64 = env.to
            let out: Vec<blood_vsr.Envelope> = replicas[dst].step(env)
            for msg in move out {
                queue.push(move msg)
            }
        }
        blood_vsr.verify_cluster_safety(replicas)?
    }
    replicas[2].commit_num()
}
```

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`, pure in-memory consensus — no socket or disk I/O; timings vary with CPU model and machine load):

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
```

| Benchmark | Sampled Median (`-O3`, 10 samples) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_vsr.bench_vsr_commit_50_ops` | **8,781.9 ns/iter** | 8,883.2 ns/iter | 2.0 MiB | Fresh 3-node cluster committing 50 sequential client ops (~176 ns/op, ~5.69M ops/sec) |
| `blood_vsr.bench_vsr_sim_200_ticks` | **81,995 ns/iter** | 82,809 ns/iter | 2.0 MiB | 200 fault ticks + 60 heal ticks with drops, dups, partitions, crashes, view changes, and 260 safety checks |

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
