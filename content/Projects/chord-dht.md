+++
title = "Chord Distributed Hash Table"
date = "2025-06-01"
weight = 4
tags = ["Distributed Systems", "Python", "Networking"]
summary = "Peer-to-peer DHT with consistent hashing, finger-table routing and O(log N) lookups, kept consistent under node churn."
+++

**Code:** [github.com/KarinaNi/distributed-hash-table](https://github.com/KarinaNi/distributed-hash-table)

An implementation of the Chord protocol, a peer-to-peer distributed hash table.

- Consistent hashing (SHA-1) to partition keys across nodes.
- Finger-table routing for O(log N) lookups.
- Stabilization protocol that keeps the ring consistent as nodes join and leave.
- Multi-node simulation over TCP sockets.

**Stack:** Python, TCP sockets, SHA-1
