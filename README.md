# `raft` — Sans-I/O Distributed Consensus Engine for Blood

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/raft/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/raft/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/raft@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/raft/](https://blood-libs.github.io/raft/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.065 ms | 0.090 ms | **Blood 1.39× faster** |
| WASM32 `Oz` gz | 30.4 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 244.7 KiB / 1656 KiB | 575.5 KiB / 2168 KiB | -57% ELF |
| LLVM Tests | 34/34 passed (1.47s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

[![Blood v0.0.26](https://img.shields.io/badge/blood-v0.0.26-crimson)](https://github.com/anomalyco/blood)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Pure Blood (`v0.0.26`) implementation of the **Raft** distributed consensus algorithm, modeled faithfully on the Sans-I/O architecture of [`tikv/raft-rs`](https://github.com/tikv/raft-rs) / `etcd/raft`.

- **100% Pure & Portable:** `caps: []`, **0 `unsafe`**, **0 external dependencies** (only `std`). Compiles natively via LLVM and freestanding `wasm32-unknown-unknown`.
- **100% Sans-I/O & Deterministic:** Zero OS clocks, zero OS entropy, zero threads or sockets. Time advances via explicit logical `tick()` calls and election jitter is generated per node from a deterministic SplitMix64 PRNG (`Config.rng_seed`).
- **Performance-First Core:**
  - Zero-heap-allocation majority & joint quorum `committed_index` calculation for clusters up to 16 voters (verified by `@budget(max_heap_allocs: 0)`), with O(N) quickselect fallback for larger clusters.
  - Pre-allocated O(1) circular ring buffer (`Inflights`) for pipelined replication flow control.
  - Strictly sorted peer/voter tables for deterministic message broadcast order and O(log N) lookup without hash randomization overhead.
  - Fast-reject log conflict probing (`find_conflict_by_term`) reducing divergent log reconciliation from O(entries) to O(terms) round-trips.

## Installation

Add `raft` to your Blood package:

```sh
blood pkg add github:Blood-Libs/raft@v0.1.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_cluster"
    caps: []
    deps: [
        Dep {
            name: "raft"
            source: .Git { url: "https://github.com/Blood-Libs/raft.git", tag: "v0.1.0" }
        }
    ]
}
```

## Quick Start (`RawNode`)

```blood
namespace example

pub fn run_single_node() fails { raft.RaftError } {
    // 1. Initialize storage with cluster voter membership.
    let store: raft.MemStorage = raft.MemStorage.new_with_voters([1u64])
    let cfg: raft.Config = raft.Config.new(1u64)
    cfg.election_tick = 10u64
    cfg.heartbeat_tick = 1u64
    cfg.pre_vote = true
    cfg.check_quorum = true

    let rn: raft.RawNode<raft.MemStorage> = raft.RawNode.new(cfg, move store)?

    // 2. Start an election (single-node cluster elects itself immediately).
    rn.campaign()?

    // 3. Drive the Sans-I/O Ready -> Persist -> Apply -> Advance loop.
    if rn.has_ready() {
        let rd: raft.Ready = rn.ready()
        if !rd.entries.is_empty() {
            rn.raft.raft_log.store.append(rd.entries.view_of())?
        }
        match rd.hs {
            .Some(hs) => rn.raft.raft_log.store.set_hard_state(hs),
            .None => {}
        }
        let lr: raft.LightReady = rn.advance(move rd)
        let _applied: Vec<raft.Entry> = lr.take_committed_entries()
        rn.advance_apply()
    }

    // 4. Propose commands and encode outbound RPCs with the deterministic binary codec.
    rn.propose(Vec.new<u8>(), std.bytes.of_str("put key=value"))?
    let rd2: raft.Ready = rn.ready()
    let msgs: Vec<raft.Message> = rd2.take_messages()
    for m in move msgs {
        let wire: Vec<u8> = raft.encode_message(m)
        let _decoded: raft.Message = try {
            raft.decode_message(wire.view_of())?
        } catch {
            err => fail raft.RaftError.Codec { err }
        }
    }
    let _lr2: raft.LightReady = rn.advance(move rd2)
}
```

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `types.blood` | Protocol enums (`MessageType`, `StateRole`, `EntryType`, `ConfChangeType`, `ConfChangeTransition`, `ReadOnlyOption`, `SnapshotStatus`), `Entry`, `Message`, `Snapshot`, `HardState`, `SoftState`, `ConfState`, `ConfChange`/`ConfChangeV2`, `Ready`/`LightReady`, validated `Config`, and structured errors. |
| `codec.blood` | Deterministic canonical LEB128 + ZigZag binary codec for `Message`, `Entry`, `Snapshot`, `HardState`, `ConfState`, `ConfChange`, and `ConfChangeV2` with anti-DoS bounds. |
| `storage.blood` | Pure `Storage` trait and in-memory `MemStorage` (`append`, `compact`, `create_snapshot`, `apply_snapshot`, `set_hard_state`, `set_conf_state`). |
| `raft_log.blood` | `Unstable` tail buffer and `RaftLog<S>` managing `committed`, `persisted`, and `applied` indices, `maybe_append`, `find_conflict`, `find_conflict_by_term`, `slice`, `is_up_to_date`, and `restore`. |
| `tracker.blood` | Pre-allocated circular `Inflights`, `Progress`, `MajorityConfig`, `JointConfig` (zero-alloc `committed_index` for `<= 16` voters), `ProgressTracker`, Joint Consensus `Changer`, and `confchange_restore`. |
| `read_only.blood` | `ReadOnly` (`Safe` heartbeat quorum & `LeaseBased`) and bounded deduplicated `PendingReadIndexMessages`. |
| `raft.blood` | Core Sans-I/O `Raft<S>` state machine: elections, Pre-Vote, CheckQuorum & lease protection, replication & batching, Leader Transfer, snapshots, Joint Consensus `auto_leave`, and `ReadIndex`. |
| `raw_node.blood` | Ergonomic `RawNode<S>` application driver (`ready`, `advance`, `advance_append`, `advance_append_async`, `on_persist_ready`, `advance_apply`). |
| `sim.blood` | Deterministic in-memory `SimCluster` with fault injection (drops, delays/reordering, duplicates, partitions, crash/restart) and verifier for all 5 Raft safety invariants. |

## Parity & Coverage vs. `tikv/raft-rs` (`b7a2521`)

| Capability | Status | Notes |
|---|---|---|
| Core Raft state machine (`Follower`, `PreCandidate`, `Candidate`, `Leader`) | Implemented | 100% deterministic with per-node `Config.rng_seed` |
| Pre-Vote (Raft PhD §9.6) | Implemented | Prevents partitioned nodes from bumping cluster term |
| CheckQuorum & Follower Lease Protection | Implemented | Leader step-down on quorum loss; ignores disruptive votes in lease |
| Leader Transfer (`TransferLeader` → `TimeoutNow`) | Implemented | Immediate election bypassing Pre-Vote & lease (`CampaignTransfer`); timeout abort |
| Log Replication, Pipelining (`Inflights`) & Batching (`batch_append`) | Implemented | O(1) pre-allocated circular `Inflights`, `report_unreachable`, `HeartbeatResponse` unblock |
| Fast-Reject Conflict Probing (`find_conflict_by_term`) | Implemented | Both follower-side and leader-side term-skipping backoff |
| Snapshots (`MsgSnapshot`, `report_snapshot`, `request_snapshot`, `compact`) | Implemented | Full payload + `ConfState` transfer and recovery |
| Single-Step `ConfChange` & Learners | Implemented | Add/remove voter, add non-voting learner, promote learner |
| Joint Consensus `ConfChangeV2` (`Auto`, `Implicit`, `Explicit`, `learners_next`) | Implemented | Safe arbitrary multi-voter transitions + automatic `auto_leave` |
| Linearizable `ReadIndex` (`Safe` & `LeaseBased`) + Postponed Remote Reads | Implemented | Bounded deduplicated queue until leader commits in current term |
| `RawNode` Sync & Async Ready Lifecycle (`advance`, `advance_append_async`, `on_persist_ready`) | Implemented | Includes `must_sync` and separated `messages()` vs `persisted_messages()` |
| Election Priority (`Config.priority`) | Implemented | Tie-breaker among equally up-to-date candidates |
| Deterministic Binary Wire Codec | Implemented | Canonical LEB128 + ZigZag binary format (replaces Protobuf dependency) |
| Deterministic Cluster Simulator + 5-Invariant Verifier | Implemented | Verified under `std.Tape` chaos property tests |
| Commit Groups (`commit_group_id` / multi-AZ group commit) | Deferred (Phase 2) | Standard majority & joint quorums implemented |
| Async Storage Fetch Callback (`on_entries_fetched` / `GetEntriesContext`) | Deferred (Phase 2) | `StorageError.LogTemporarilyUnavailable` handled cleanly without blocking |
| Protobuf Wire Compatibility (`eraftpb`) | Deferred (Phase 2) | Self-contained deterministic binary codec used to maintain 0 external deps |

## Verification

Run all verification gates:

```sh
blood check
blood test --engine vm
blood lint
```

The test suite includes 34 test suites covering:
- `MemStorage`, `Unstable`, and `RaftLog` boundaries & persistence invariants
- `@budget(max_heap_allocs: 0)` zero-allocation proof on `JointConfig.committed_index`
- Joint Consensus state machine (`enter_joint`, `leave_joint`, `learners_next`, `confchange_restore`)
- Adversarial binary codec decoding & `std.Tape` message roundtrip fuzzing
- Ported `tikv/raft-rs` protocol scenarios (Raft Paper Figure 8, Pre-Vote under partition, split-vote recovery, CheckQuorum, Leader Transfer, Snapshot installation, ReadIndex, flow control, async Ready)
- 3-node and 5-node `std.Tape` chaos simulations verifying all 5 Raft invariants (Election Safety, Log Matching, Leader Completeness, State Machine Safety, Monotonic Commit/Apply) on every tick under drops, delays, duplicates, partitions, and crash/restarts.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `slog` 2 using identical fixtures, identical FNV-1a 64-bit output checksums (`3883352808108189613`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 47-raft Benchmark Workload (3-Node In-Memory Raft Election & Batched Log Replication)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.065 ms/call | 0.090 ms/call | **Blood 1.39× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1656 KiB | 2168 KiB | -24% |
| **Native ELF binary** (stripped release) | 244.7 KiB | 575.5 KiB | -57% |
| **Release build time** (cold) | 3.2s | 37.0s | 11.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.137 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 105.5 KiB / **37.1 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 68.0 KiB / **30.4 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=34 executed=34 passed=34 failed=0 skipped=0 refused=0` (1.47s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.39× faster natively** (`0.065 ms` vs `0.090 ms`) and Blood runs **100% freestanding in WASM32** (`0.137 ms`, `30.4 KiB` `Oz` gz, `0` host imports), whereas `slog` 2 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -57% native ELF, and -24% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Derived from and inspired by [`tikv/raft-rs`](https://github.com/tikv/raft-rs) (commit `b7a2521ac2fb5a68fab382eb62145f29ae1f4163`) and `etcd/raft`. See [NOTICE.md](NOTICE.md) for full attributions.

Licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE).
