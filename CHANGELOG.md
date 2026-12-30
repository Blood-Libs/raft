# Changelog

All notable changes to `raft` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Protocol Types & Validation (`types.blood`):**
  - Complete 19-variant `MessageType` (`Hup`, `Beat`, `Propose`, `Append`, `AppendResponse`, `RequestVote`, `RequestVoteResponse`, `Snapshot`, `Heartbeat`, `HeartbeatResponse`, `Unreachable`, `SnapStatus`, `CheckQuorum`, `TransferLeader`, `TimeoutNow`, `ReadIndex`, `ReadIndexResp`, `RequestPreVote`, `RequestPreVoteResponse`).
  - `Entry` (`Normal`, `ConfChange`, `ConfChangeV2`), `HardState`, `SoftState`, `RaftState`, `SnapshotMetadata`, `Snapshot`, `ConfState`, `ConfChange`, `ConfChangeSingle`, `ConfChangeV2` (`Auto`, `Implicit`, `Explicit`), `ReadState`, `ReadOnlyOption` (`Safe`, `LeaseBased`), `Ready`, `LightReady`, `SnapshotStatus`, validated `Config` with deterministic `rng_seed`, and structured `RaftError` / `StorageError` / `CodecError`.
- **Storage & Log Engine (`storage.blood`, `raft_log.blood`):**
  - Pure `Storage` trait and in-memory `MemStorage` (`initial_state`, `entries`, `term`, `first_index`, `last_index`, `snapshot`, `append`, `apply_snapshot`, `create_snapshot`, `compact`, `set_hard_state`, `set_conf_state`).
  - `Unstable` tail buffer and `RaftLog<S>` managing `committed`, `persisted`, and `applied` boundaries, `maybe_append`, `find_conflict`, `find_conflict_by_term`, `maybe_commit`, `maybe_persist`, `maybe_persist_snap`, `next_entries_since`, `slice` with approximate byte-size limiting, `is_up_to_date`, and `restore`.
- **Progress Tracker, Quorums & Joint Consensus (`tracker.blood`):**
  - Pre-allocated O(1) circular `Inflights` ring buffer with dynamic `set_cap` and `Progress` state machine (`Probe`, `Replicate`, `Snapshot`).
  - `MajorityConfig` and `JointConfig` with zero-heap-allocation `committed_index` for clusters up to 16 voters (verified via `@budget(max_heap_allocs: 0)`) and O(N) quickselect fallback above, plus exact joint `vote_result` (`Won` / `Lost` / `Pending`).
  - Deterministic sorted `ProgressTracker` and Joint Consensus `Changer` (`changer_simple`, `changer_enter_joint`, `changer_leave_joint`, `confchange_restore`) with `learners_next` voter-demotion staging and full invariant enforcement.
- **Linearizable ReadIndex (`read_only.blood`):**
  - `ReadOnly` (`ReadOnlySafe` quorum heartbeat confirmation and `ReadOnlyLeaseBased`) and bounded deduplicated `PendingReadIndexMessages` queue for remote reads arriving before the leader commits in its current term.
- **Core State Machine & `RawNode` Driver (`raft.blood`, `raw_node.blood`):**
  - 100% Sans-I/O, 100% deterministic `Raft<S>` using logical ticks and per-node SplitMix64 PRNG (`std.rand.seeded(cfg.rng_seed)`).
  - Pre-Vote (PhD §9.6), `CheckQuorum` step-down and follower lease protection, Leadership Transfer (`TransferLeader` → `TimeoutNow` with `CampaignTransfer` lease bypass), fast-reject conflict probing (`find_conflict_by_term`), snapshot installation & `request_snapshot`, `auto_leave` joint consensus finalization, `disable_proposal_forwarding`, `max_uncommitted_size`, and election `priority`.
  - Ergonomic `RawNode<S>` API (`tick`, `campaign`, `propose`, `propose_conf_change`, `propose_conf_change_v2`, `step`, `read_index`, `has_ready`, `ready`, `advance`, `advance_append`, `advance_append_async`, `on_persist_ready`, `advance_apply`, `advance_apply_to`, `apply_conf_change`, `apply_conf_change_v2`, `report_unreachable`, `report_snapshot`, `request_snapshot`, `transfer_leader`, `status`).
- **Deterministic Binary Wire Codec (`codec.blood`):**
  - Versioned canonical LEB128 + ZigZag binary encoding/decoding for `Message`, `Entry`, `Snapshot`, `HardState`, `ConfState`, `ConfChange`, and `ConfChangeV2` with anti-DoS bounds and strict trailing-byte / overlong-varint rejection.
- **Deterministic Cluster Simulator & Invariant Checker (`sim.blood`):**
  - In-memory `SimCluster` supporting drops, delays/reordering, duplicates, asymmetric/symmetric partitions, crash/restart from persisted `MemStorage`, compaction/snapshots, and continuous verification of all 5 fundamental Raft invariants (Election Safety, Log Matching, Leader Completeness, State Machine Safety, Monotonic Commit/Apply).
- **Verification Suite:**
  - 34 test suites covering storage/log boundaries, zero-alloc quorum commit proofs, Joint Consensus transitions, adversarial codec decoding, upstream `raft-rs` protocol scenarios (including Raft Paper Figure 8, Pre-Vote under partition, split-vote recovery, CheckQuorum, Leader Transfer, Snapshots, ReadIndex, flow control, async Ready), and 4 `std.Tape` deterministic chaos/property tests.
