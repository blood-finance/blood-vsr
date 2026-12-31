<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-vsr — Deterministic Viewstamped Replication (VRR 2012) state machine & VOPR simulator" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Deterministic Viewstamped Replication (VRR 2012) state machine &amp; VOPR simulator.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-93.10%25-238636?style=flat-square" alt="Mutation kill rate 93.10%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#worked-demo-pure-3-node-commit--continuous-safety-verification">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Worked Demo: Pure 3-Node Commit + Continuous Safety Verification

Submit one client op to primary `replicas[0]`, pump every `Prepare` -> `PrepareOk` -> `Commit` envelope wave deterministically in memory, and verify **Agreement**, **Prefix Consistency**, and **Election Safety** after every wave:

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
    replicas[2].commit_num() // 1 — committed across all 3 replicas
}
```

## Install

```sh
blood pkg add github:blood-finance/blood-vsr@v0.1.0 --name blood_vsr
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_vsr"
        source: .Git {
            url: "https://github.com/blood-finance/blood-vsr"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_vsr
```

> Star `blood-vsr` if you want a pure zero-I/O Viewstamped Replication state machine and 3/5-node VOPR simulator in Blood.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple Silicon `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`{"lexicon": true}`) · 17/17 VM & `-O3` · `--guard=underflow` · `--asan` |
| **Seeded VOPR Sweeps** | `blood test --seeds 0:100 --release --engine native` — **100/100** 3-node & 5-node partition/crash/recovery/view-change sweeps |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**12,666 cases**, 124 corpus, 502 edges observed on `Replica.step` + crash/recovery monotonicity) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **93.10%** (270/290 killed, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_vsr_commit_50_ops`: **8.89 µs** (~178 ns/op, ~5.63M ops/sec) · `bench_vsr_sim_200_ticks`: **72.4 µs** (2.0 MiB RSS) |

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
  - Full `step(env: Envelope) -> Vec<Envelope>` handling stale-view rejection, distinct quorum ack tracking on `PrepareOk`, cumulative `PrepareOk` commit advancement, `Commit` catch-up, gap repair via `RequestPrepare`, `StartViewChange` quorum collection, `DoViewChange` highest-`(old_normal_view, op_num)` log selection with `commit_num = max(commit_nums)`, and strictly monotonic `StartView` installation (`view > normal_view`, committed-prefix validation, non-regressing `commit_num` watermark, and uncommitted-op `PrepareOk` emission).
  - Crash/recovery lifecycle (`crash_to_recovering`, `finish_recovery` restoring `Normal` only when `normal_view == view` and `ViewChange` otherwise), periodic `heartbeat_commit`, and `retransmit_uncommitted`.
  - Zero-copy `committed_log() -> [LogEntry]` slice view and `verify_cluster_safety(replicas)` proving **Agreement**, **Prefix Consistency**, and **Election Safety**.
- **Deterministic multi-node VOPR simulator (`sim.blood`):** SplitMix64 `Rng`, `SimConfig`, `SimReport`, and `run_vsr_sim(config)` driving 3-node or 5-node clusters through message drops, duplicates, reorderings, asymmetric network partitions, primary and backup crash/`finish_recovery` cycles, and view changes — checking `verify_cluster_safety` on **every tick** and verifying that the specific post-heal probe op commits on every replica once partitions heal.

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
| `blood_vsr.bench_vsr_commit_50_ops` | **8,885.2 ns/iter** | 8,953.8 ns/iter | 2.0 MiB | Fresh 3-node cluster committing 50 sequential client ops (~178 ns/op, ~5.63M ops/sec) |
| `blood_vsr.bench_vsr_sim_200_ticks` | **72,390 ns/iter** | 73,039 ns/iter | 2.0 MiB | 200 fault ticks + 60 heal ticks with drops, dups, partitions, primary/backup crashes & recoveries, view changes, and 260 safety checks |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
