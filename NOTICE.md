# NOTICE

`Blood-Libs/raft` (`raft` `v0.1.0`) is an independent, clean-room pure Blood (`v0.0.26`) implementation of the Raft distributed consensus algorithm (Sans-I/O state machine, log/storage engine, Joint Consensus membership changes, linearizable `ReadIndex`, deterministic wire codec, and cluster simulator) whose architecture, state-machine semantics, and test scenarios are derived from and inspired by:

## Upstream Reference

- **Project:** `tikv/raft-rs` (`raft` crate)
- **Repository:** https://github.com/tikv/raft-rs
- **Commit SHA Studied:** `b7a2521ac2fb5a68fab382eb62145f29ae1f4163`
- **License:** Apache-2.0
- **Original Copyright & Authors:** Copyright 2019 TiKV Project Authors; Copyright 2015–2016 The etcd Authors (`etcd-io/etcd/raft`)

## Algorithmic & Specification Attributions

- **Raft Consensus Algorithm:** Diego Ongaro and John Ousterhout, *"In Search of an Understandable Consensus Algorithm (Extended Version)"* (USENIX ATC 2014).
- **Pre-Vote, Leadership Transfer, Joint Consensus & Linearizable Reads:** Diego Ongaro, *"Consensus: Bridging Theory and Practice"* (PhD Dissertation, Stanford University, 2014 — Sections 3.10, 4.3, 6.4, 9.6, 10.2.1).

All Blood source code in this repository is licensed under the Apache License, Version 2.0 (see [LICENSE](LICENSE)).
