> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Распределённые системы]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Distributed Systems — CS Core

> [!important]
> A distributed system is just **many computers pretending to be one**. The whole subject is about one uncomfortable fact: over a network, things fail *halfway*. This note keeps it intuitive — the patterns below are what everyone reinvents to cope. Builds on [[_Справочник/backend/architecture|architecture]] (which covers CAP, Saga, Outbox); here we go one layer down.

> **Related:** [[_Справочник/backend/architecture|architecture]] | [[networking]] | [[operating-systems]] | [[concurrency-parallelism]] | [[_Справочник/backend/rest-api|REST API]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Why distributed systems are hard]] | 🔴 High |
| 2 | [[#Consistency models (strong vs eventual)]] | 🔴 High |
| 3 | [[#CAP theorem — the one-line version]] | 🔴 High |
| 4 | [[#Replication — copies of your data]] | 🔴 High |
| 5 | [[#Partitioning and consistent hashing]] | 🔴 High |
| 6 | [[#Consensus made simple (Raft)]] | 🟡 Medium |
| 7 | [[#Quorums — the majority trick]] | 🟡 Medium |
| 8 | [[#Time is a lie (logical clocks)]] | 🟢 Easy |

---

## Why distributed systems are hard
🔴 High

In a single program, a function call either runs or it doesn't. Across a network, there's a nasty third outcome: **it worked on the other machine, but the reply got lost.** Now you don't know if it happened. That uncertainty is the entire difficulty in one sentence.

The classic **fallacies of distributed computing** — things beginners *assume* but that are false:
- The network is reliable → it isn't; packets drop.
- Latency is zero → an in-datacenter round trip (~0.5 ms) is thousands of times slower than a main-memory read (~100 ns) ([[computer-architecture#The memory hierarchy|memory hierarchy]]).
- Bandwidth is infinite, topology never changes, there's one admin → nope.

> [!tip]
> The mindset shift: stop thinking "did it succeed or fail?" and start thinking **"it might have half-succeeded — how do I make that safe?"** The answer is almost always: retries + [[_Справочник/backend/rest-api#Idempotency|idempotency]] (so a retried request doesn't double-charge someone).

---

## Consistency models (strong vs eventual)
🔴 High

When data is copied across machines, **how fresh is the copy you read?** That's a consistency model. Think of a bank balance:

- **Strong consistency** — everyone always sees the true, latest value, immediately. Like one bank teller everyone queues for. Simple to reason about, but slow and hard to scale (every read waits for the truth).
- **Eventual consistency** — copies may briefly disagree, but if writes stop, they all *converge* to the same value. Like ATMs that might show a slightly stale balance for a few seconds. Fast and available, but you can read old data.
- **Causal consistency** — a middle ground that preserves *cause and effect*. If you post a photo *then* comment on it, no one sees the comment before the photo — even if other unrelated things arrive out of order.

> [!tip]
> There's no "best" — it's a trade-off. Use **strong** for money and inventory ("don't sell the same seat twice"); **eventual** for likes, view counts, feeds (a stale like count hurts nobody). Picking the weakest model you can get away with is a senior-level instinct.

---

## CAP theorem — the one-line version
🔴 High

When the network between your machines breaks (a **partition**), you can keep only **one** of two things:
- **Consistency** — refuse to answer with possibly-stale data (stay correct, become unavailable), or
- **Availability** — keep answering, accepting some answers may be stale.

That's it. **You don't choose CA** — partitions *will* happen, so the real choice is **CP or AP** *during* a partition. (Full treatment, including the practical **PACELC** extension, lives in [[_Справочник/backend/architecture#CAP Theorem|architecture]].)

> [!example] Everyday version
> A bank ATM that can't reach the server: **CP** = "sorry, can't withdraw right now" (correct). **AP** = "here's $100, we'll reconcile later" (available). Different businesses pick differently.

---

## Replication — copies of your data
🔴 High

**Replication** = keeping copies of the same data on multiple machines, for two reasons: survive a machine dying, and serve reads from many places.

The common shape is **leader–follower** (aka primary–replica):
- All **writes** go to the **leader**.
- The leader streams changes to **followers**, which serve **reads**.

The key knob is *when* the leader confirms a write:
- **Synchronous** — wait until a follower has the copy. Safe (no data loss if the leader dies), but slower.
- **Asynchronous** — confirm immediately, copy in the background. Fast, but a crash can lose the last few writes.

> [!tip]
> This is also how you **scale reads**: add followers. It does **not** scale writes — every write still goes through one leader. When writes become the bottleneck, you need partitioning (next).

---

## Partitioning and consistent hashing
🔴 High

**Partitioning (sharding)** = splitting data across machines so each holds only a slice. This is how you scale *writes* and storage beyond one machine. Split by some key — user ID, region, etc.

The naive way — `server = hash(key) % N` — has a fatal flaw: **add or remove one server and `N` changes, so almost every key remaps** and the whole cache/DB reshuffles. Catastrophic.

**Consistent hashing** fixes this. Picture a **circular table (a ring)**. Hash both servers *and* keys onto positions on the ring; each key belongs to the next server clockwise. Now adding/removing a server only **reseats the slice next to it** — everyone else stays put.

> [!tip]
> Consistent hashing is *the* answer to "how do distributed caches / databases (Cassandra, DynamoDB) add nodes without reshuffling everything?" Add **virtual nodes** (each server occupies many ring positions) to keep the load even. (Redis Cluster solves the same problem differently: **16384 fixed hash slots**, `slot = CRC16(key) mod 16384`; adding a node just moves some slots to it.)

---

## Consensus made simple (Raft)
🟡 Medium

Sometimes a cluster must **all agree** on one thing — who's the leader, what order writes happened in. Getting flaky machines to agree is the **consensus** problem. **Raft** is the algorithm designed to be *understandable* (unlike its famous, brain-melting predecessor Paxos).

The whole idea, in plain terms:
1. **Elect a leader.** Nodes vote; whoever gets a **majority** wins. (A majority can't elect two leaders — that's the trick.)
2. **The leader owns the logbook.** All changes go through it; it copies each entry to followers.
3. **A change is "committed" once a majority has it** — so it survives even if the leader then dies.
4. **Leader disappears?** Followers notice the silence, hold a new election. Life goes on.

> [!tip]
> You rarely implement Raft — you *use* systems built on it: **etcd** (Kubernetes' brain), **Consul**, CockroachDB. Knowing "they use Raft to elect a leader and agree on a replicated log" is enough for most interviews.

---

## Quorums — the majority trick
🟡 Medium

How do you read fresh data from an eventually-consistent, replicated store *without* a single leader? **Quorums.** With `N` copies, require:
- **W** = how many copies a write must reach, and
- **R** = how many copies a read must consult.

If **W + R > N**, the write set and read set are guaranteed to **overlap** by at least one copy — so any read is guaranteed to see the latest write. Magic from simple counting.

> [!example]
> `N=3, W=2, R=2` → `2+2 > 3`, so reads always catch the newest write, and the system survives one dead node. This is exactly how Dynamo-style databases (Cassandra) let you *tune* the consistency/speed trade-off per query.

---

## Time is a lie (logical clocks)
🟢 Easy

Every machine's wall clock drifts slightly, so you **cannot** trust timestamps to decide what happened first across machines. Two events a millisecond apart on two servers might have their clocks disagree about the order.

The fix: **logical clocks** — count events instead of reading the wall. A **Lamport clock** is just a counter bumped on every event and piggybacked on messages, giving a consistent "happened-before" order. **Vector clocks** go further and can *detect* when two events were truly concurrent (neither caused the other) — which is how systems spot conflicting writes to merge.

> [!tip]
> Practical takeaway: never order distributed events by `Date.now()`. If you need a global order, you need logical clocks or a consensus log — not timestamps.

---

## Sources & further reading
- [Designing Data-Intensive Applications — Martin Kleppmann (the definitive book)](https://dataintensive.net/)
- [Raft — the understandable consensus algorithm (with visualization)](https://raft.github.io/)
- [Jepsen — consistency models map, explained](https://jepsen.io/consistency)
- [Approaching Distributed Systems — Better Programming](https://betterprogramming.pub/approaching-distributed-systems-958d9926d77b)
- [Google SRE Book — Managing Critical State (consensus)](https://sre.google/sre-book/managing-critical-state/)
