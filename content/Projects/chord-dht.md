+++
title = "Chord Distributed Hash Table"
draft = false
tags = ["Distributed Systems", "Python", "Networking", "Algorithms"]
description = "Peer-to-peer DHT implementation with O(log N) lookup complexity"
+++

## Overview

A complete implementation of the **Chord protocol** for distributed hash tables, supporting dynamic node join/leave operations with consistent hashing and finger table routing.

## Technical Highlights

- **Chord Protocol:** Full implementation with node join/leave, finger table maintenance, and stabilization
- **Consistent Hashing:** SHA-1 based key partitioning with O(log N) lookup complexity
- **Multi-node Simulation:** TCP socket communication supporting concurrent operations
- **Ring Consistency:** Automatic ring stabilization under dynamic membership changes

## Architecture

```
Peer-to-Peer Ring Network
┌─────────────┐
│   Node A    │
│ (Successor) │
└──────┬──────┘
       │ TCP Connection
┌──────▼──────┐
│   Node B    │
│ (Fingers)   │
└──────┬──────┘
       │
┌──────▼──────┐
│   Node C    │
└─────────────┘
```

## Key Features

✓ **Finger table** for efficient routing  
✓ **Dynamic node addition** with automatic re-partitioning  
✓ **Stabilization protocol** for consistency  
✓ **Key lookup** in O(log N) hops  
✓ **Multi-threaded** concurrent operation handling  

## Technologies Used

- **Language:** Python 3
- **Networking:** Socket programming, TCP/IP
- **Cryptography:** SHA-1 hashing
- **Testing:** Multi-node simulation with synthetic workloads

## How It Works

1. **Node joins ring** → Contacts existing node → Gets hash range assigned
2. **Finger table created** → Pointers to next nodes at exponential distances
3. **Lookup request** → Routes through finger table → O(log N) complexity
4. **Node leaves** → Successors take over → Ring stabilizes automatically

## Use Cases

- **Distributed caching** (like memcached)
- **P2P networks** (file sharing, blockchain)
- **Load balancing** across servers
- **Service discovery** in microservices

---

**Status:** Completed  
**Time to Build:** ~2 weeks  
**Lines of Code:** ~500 (core implementation)
