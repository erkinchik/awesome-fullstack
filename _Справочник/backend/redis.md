> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Redis]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Redis — Interview Prep

> [!important]
> The essentials of Redis for backend interviews — the in-memory model, data types, persistence, eviction, caching patterns, and the distributed pieces (replication, HA, cluster, locks). For where Redis fits alongside a broker, see [[architecture]] and [[rabbitmq]]. Grounded in the [official docs](https://redis.io/docs/latest/).

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#What Is Redis & Why It's Fast]] | 🔴 High priority |
| 2 | [[#Data Types & Use Cases]] | 🔴 High priority |
| 3 | [[#Single-Threaded Model & Concurrency]] | 🔴 High priority |
| 4 | [[#Keys, TTL & Expiration]] | 🟢 Easy |
| 5 | [[#Eviction Policies (maxmemory)]] | 🔴 High priority |
| 6 | [[#Persistence — RDB vs AOF]] | 🔴 High priority |
| 7 | [[#Caching Patterns]] | 🔴 High priority |
| 8 | [[#Cache Stampede & Related Problems]] | 🟡 Medium |
| 9 | [[#Replication (Master–Replica)]] | 🟡 Medium |
| 10 | [[#High Availability — Sentinel vs Cluster]] | 🔴 High priority |
| 11 | [[#Transactions (MULTI / WATCH)]] | 🟡 Medium |
| 12 | [[#Distributed Locks]] | 🟡 Medium |
| 13 | [[#Pub/Sub & Streams]] | 🟡 Medium |
| 14 | [[#Pipelining & Lua Scripting]] | 🟡 Medium |
| 15 | [[#Redis vs Memcached]] | 🔴 High priority |
| 16 | [[#When NOT to Use Redis]] | 🟢 Easy |

---

## What Is Redis & Why It's Fast
🔴 High priority

**The question:** What is Redis and why is it so fast?

Redis is an **in-memory** data-structure store used as a cache, database, and message broker. Data lives in RAM (optionally persisted to disk), so reads/writes are sub-millisecond.

**Why it's fast:**
- **In-memory** — no disk seek on the hot path.
- **Single-threaded event loop** — no lock contention or context-switching between cores for command execution.
- **Efficient data structures** + a simple binary protocol (RESP) and **I/O multiplexing** (epoll).
- **Pipelining** lets clients batch commands and cut round-trips.

**Common uses:** caching, session store, rate limiting, leaderboards, real-time counters, queues, pub/sub.

> [!note]
> Licensing shifted in 2024–2025 (Redis moved off pure BSD; **Valkey** is the Linux-Foundation BSD fork, drop-in compatible). Rarely a deep interview topic, but be aware Valkey exists if asked.

**Resources:** [AWS — What is Redis?](https://aws.amazon.com/elasticache/what-is-redis/) | [Hello Interview — Redis Deep Dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis)

---

## Data Types & Use Cases
🔴 High priority

**The question:** What data types does Redis support, and when would you use each?

| Type | Use case |
|------|----------|
| **String** | cache values, counters (`INCR`), flags; up to 512 MB |
| **List** | queues/stacks (`LPUSH`/`RPOP`), recent-items feeds |
| **Set** | unique membership, tags, `SINTER` for intersections |
| **Sorted Set (ZSet)** | leaderboards, priority queues, rate limiting (score = time/rank) |
| **Hash** | objects with fields (a user profile in one key) |
| **Stream** | append-only log with consumer groups (event log / durable queue) |

Plus specialized types: **Bitmap** (flags/analytics), **HyperLogLog** (approx unique counts, tiny memory), **Geospatial** (radius queries), **Bitfield**.

> [!tip]
> The interview edge is matching type to problem: "leaderboard" → Sorted Set, "unique visitors cheaply" → HyperLogLog, "user object" → Hash, "durable queue" → Stream.

**Resources:** [Redis — Data types](https://redis.io/docs/latest/develop/data-types/) | [Redis — Commands](https://redis.io/docs/latest/commands/)

---

## Single-Threaded Model & Concurrency
🔴 High priority

**The question:** Redis is single-threaded — how does it handle concurrency?

Redis executes commands **one at a time on a single thread** (an event loop). That's why **every individual command is atomic** — no two commands interleave, so you rarely need locks.

- **Redis 6+ threaded I/O** — reading/writing sockets is parallelized across threads, but **command execution stays single-threaded**.
- **Background threads** handle slow work: AOF `fsync`, lazy freeing of big keys (`UNLINK` vs `DEL`).
- Implication: a single **slow command** (e.g. `KEYS *`, big `SORT`) blocks everyone. Avoid O(N) commands on large datasets in production.

> [!important]
> "Single-threaded → each command is atomic → no locks needed for individual ops" is the key insight. For multi-step atomicity, use `MULTI/EXEC`, `WATCH`, or Lua. Scale across cores/machines with **replication** and **Cluster**, not threads.

**Resources:** [Redis — FAQ](https://redis.io/docs/latest/develop/reference/faq/) | [Hello Interview — Redis Deep Dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis)

---

## Keys, TTL & Expiration
🟢 Easy

**The question:** How does key expiration work?

- Set a TTL with `EXPIRE key seconds` / `PEXPIRE` (ms), or `SET key val EX 60`. Read it with `TTL` / `PTTL`. Remove it with `PERSIST`.
- **Expiration is lazy + active:** a key is deleted when accessed after expiry (lazy), and a background job periodically samples and removes expired keys (active).
- Keys **without** a TTL never expire on their own — they only go away via `DEL`/`UNLINK` or eviction under a `maxmemory` policy.

> [!tip]
> TTL (expiration) and eviction are different: TTL is per-key time-based deletion; eviction is what happens when memory is full. Don't conflate them.

**Resources:** [Redis — EXPIRE](https://redis.io/docs/latest/commands/expire/) | [Redis — TTL](https://redis.io/docs/latest/commands/ttl/)

---

## Eviction Policies (maxmemory)
🔴 High priority

**The question:** What happens when Redis runs out of memory?

Eviction kicks in only when memory hits `maxmemory`, then removes keys per `maxmemory-policy`. The **8 policies**:

| Scope | Policies |
|-------|----------|
| No eviction | `noeviction` — writes error out (**OSS default**) |
| All keys | `allkeys-lru`, `allkeys-lfu`, `allkeys-random` |
| Keys with TTL only | `volatile-lru`, `volatile-lfu`, `volatile-random`, `volatile-ttl` |

- **LRU** evicts by **recency** (least recently used); **LFU** by **frequency** (least frequently used — better for skewed access where a few keys are hot).
- **`volatile-*`** only touch keys that have a TTL; **`allkeys-*`** consider everything. `volatile-ttl` evicts the shortest-TTL keys first.
- LRU/LFU are **approximated** (sampled), not exact — cheaper and good enough.

> [!warning]
> With `noeviction`, once full, **every write fails** while reads still work. For a pure cache use `allkeys-lru`/`allkeys-lfu`. For a mixed cache+persistent store, use `volatile-*` so only expendable (TTL'd) keys are evicted.

**Resources:** [Redis — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) | [Redis blog — LFU vs LRU](https://redis.io/blog/lfu-vs-lru-how-to-choose-the-right-cache-eviction-policy/)

---

## Persistence — RDB vs AOF
🔴 High priority

**The question:** How does Redis persist data, and what's the trade-off?

| | RDB (snapshot) | AOF (append-only file) |
|---|---|---|
| What | Point-in-time fork + dump of the dataset | Logs every write command |
| Restart speed | **Fast** (compact binary) | Slower (replays the log) |
| Durability | Can lose data since last snapshot | `fsync everysec` → lose **≤ 1s**; `always` → safest but slow |
| File size | Small | Larger (mitigated by AOF rewrite/compaction) |

- **Combine both** (default in modern Redis): AOF for durability + RDB for fast restart.
- With **no persistence**, a restart loses everything — Redis is then a pure cache.

> [!important]
> The crisp answer: **RDB = fast restore, some data loss; AOF = better durability, slower restore.** Most production setups run both. Note: persistence protects a single node; surviving a **node loss** needs replication.

**Resources:** [Redis — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) | [Redis — RDB vs AOF tutorial](https://redis.io/tutorials/operate/redis-at-scale/persistence-and-durability/)

---

## Caching Patterns
🔴 High priority

**The question:** Describe the common caching strategies.

- **Cache-aside (lazy loading)** — app checks cache; on miss, reads DB and populates cache. Most common. Cache only holds requested data; stale risk handled by TTL/invalidation.
- **Read-through** — the cache layer itself loads from DB on a miss (app talks only to the cache).
- **Write-through** — write to cache **and** DB synchronously. Cache always fresh; adds write latency.
- **Write-behind (write-back)** — write to cache, flush to DB **asynchronously**. Fast writes, but risk of loss if Redis dies before flush.

> [!tip]
> Default answer for most systems: **cache-aside + TTL**. Mention the consistency trade-off — cache invalidation is "one of the two hard problems." For write-heavy consistency, discuss write-through.

**Resources:** [AWS — Caching best practices](https://aws.amazon.com/caching/best-practices/) | [Hello Interview — Redis Deep Dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis)

---

## Cache Stampede & Related Problems
🟡 Medium

**The question:** A hot key expires and 1000 requests hit the DB at once. How do you prevent that?

**Cache stampede (thundering herd)** — a popular key expires; concurrent misses all recompute/query the DB simultaneously. Fixes:
- **Mutex/lock** — first miss takes a lock (`SET NX`) and recomputes; others wait or serve stale.
- **Request coalescing** — collapse duplicate concurrent misses into one backend call.
- **TTL jitter** — randomize expiry so keys don't expire together.
- **Probabilistic early recomputation** — refresh a key slightly before it expires.

**Related:**
- **Cache penetration** — queries for keys that don't exist bypass the cache every time → cache the null result, or use a **Bloom filter**.
- **Cache avalanche** — many keys expire at once → stagger TTLs.

**Resources:** [Redis blog — Cache eviction strategies](https://redis.io/blog/cache-eviction-strategies/) | [Hello Interview — Redis Deep Dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis)

---

## Replication (Master–Replica)
🟡 Medium

**The question:** How does Redis replication work?

One **master** accepts writes and asynchronously streams them to one or more read-only **replicas**.

- **Async** — the master doesn't wait for replicas → low latency, but a replica can lag and serve slightly **stale** reads.
- **Benefits:** read scaling (fan reads out to replicas) and redundancy.
- Replication alone is **not durability** and not automatic failover — if the master dies, something must promote a replica (that's Sentinel/Cluster).

> [!warning]
> Because replication is async, a master can ack a write and crash before it reaches any replica → that write is lost on failover. Trade-off between latency and durability (`WAIT` can force sync to N replicas).

**Resources:** [Redis — Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) | [Redis — Scaling](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)

---

## High Availability — Sentinel vs Cluster
🔴 High priority

**The question:** How do you make Redis highly available and how do you scale it horizontally?

**Redis Sentinel** — HA for a **single (non-sharded)** dataset. Sentinels monitor the master + replicas, detect failure by quorum, and **automatically promote** a replica; clients discover the current master via Sentinel.

**Redis Cluster** — **sharding + HA** together. The keyspace is split into **16384 hash slots** (`CRC16(key) mod 16384`); each master owns a slot range and has its own replicas. Scales writes/memory horizontally and fails over per-shard.

| | Sentinel | Cluster |
|---|---|---|
| Sharding | No (one dataset) | **Yes** (16384 slots) |
| Scales writes | No | Yes |
| Use when | dataset fits one node, need HA | data/throughput exceeds one node |

> [!important]
> If you use **Cluster you don't need Sentinel** — Cluster has built-in failover. Gotcha: multi-key ops must land in the **same slot** — use **hash tags** `{user123}` to co-locate related keys.

**Resources:** [Redis — Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) | [Redis — Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)

---

## Transactions (MULTI / WATCH)
🟡 Medium

**The question:** How do Redis transactions work, and do they roll back?

- `MULTI` starts a transaction; commands are **queued**; `EXEC` runs them **atomically and in isolation** (no other client interleaves). `DISCARD` cancels.
- **No rollback.** If a queued command fails at runtime, the rest still execute — Redis does not undo prior commands (unlike SQL). It only aborts on *syntax* errors before EXEC.
- `WATCH key` = **optimistic locking (CAS)**: if a watched key changes before `EXEC`, the transaction aborts and you retry.

> [!tip]
> For genuine read-modify-write atomicity, a **Lua script** is often cleaner than `WATCH`/retry — it runs server-side atomically in one shot.

**Resources:** [Redis — Transactions](https://redis.io/docs/latest/develop/interact/transactions/) | [Redis — WATCH](https://redis.io/docs/latest/commands/watch/)

---

## Distributed Locks
🟡 Medium

**The question:** How do you implement a distributed lock with Redis?

Acquire atomically with a single command:
```
SET lock:resource <unique-token> NX PX 30000
```
- `NX` = only if not exists (mutual exclusion); `PX 30000` = auto-expire in 30s so a crashed holder can't deadlock; the **unique token** identifies the owner.
- **Release safely with Lua** — check `value == my token`, then `DEL` — so you never delete someone else's lock:
```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end
```

> [!warning]
> Single-instance `SET NX` can lose a lock on failover (async replication). **Redlock** acquires on a majority of independent masters for stronger guarantees — but it's debated (see Kleppmann). For most apps, single-instance `SET NX PX` + short TTL + fencing token is enough.

**Resources:** [Redis — Distributed Locks](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/) | [Kleppmann — How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)

---

## Pub/Sub & Streams
🟡 Medium

**The question:** What's the difference between Redis Pub/Sub and Streams?

- **Pub/Sub** — fire-and-forget broadcast. Subscribers get messages **only while connected**; nothing is stored, no replay. Great for live notifications, cache-invalidation signals.
- **Streams** — a **persistent, append-only log** with IDs, **consumer groups**, acknowledgements, and replay. Use when you need durability / at-least-once processing (a lightweight queue or event log).

> [!important]
> Key gotcha: **Pub/Sub loses messages** for offline subscribers — never use it where delivery must be guaranteed. Reach for **Streams** (or a real broker like [[rabbitmq]]/Kafka) when messages must not be lost.

**Resources:** [Redis — Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/) | [Redis — Streams](https://redis.io/docs/latest/develop/data-types/streams/)

---

## Pipelining & Lua Scripting
🟡 Medium

**The question:** How do you reduce round-trips and run atomic multi-step logic?

- **Pipelining** — send many commands **without waiting** for each reply, then read them all → collapses N network round-trips into ~1. A throughput optimization; **not atomic**.
- **Transactions (`MULTI/EXEC`)** — atomic + isolated, but no logic/branching.
- **Lua scripting (`EVAL`)** — runs a script **server-side, atomically** (the whole script blocks the single thread). Best for read-modify-write logic (conditional updates, custom rate limiters). Redis 7+ adds **Functions** for managed server-side logic.

> [!tip]
> Distinguish clearly: **pipelining = fewer round-trips (perf)**, **transactions/Lua = atomicity (correctness)**. Interviewers often check that you don't conflate them.

**Resources:** [Redis — Pipelining](https://redis.io/docs/latest/develop/use/pipelining/) | [Redis — EVAL / scripting](https://redis.io/docs/latest/commands/eval/)

---

## Redis vs Memcached
🔴 High priority

**The question:** When would you choose Memcached over Redis?

| | Redis | Memcached |
|---|---|---|
| Data types | Rich (lists, sets, zsets, hashes, streams…) | Strings/blobs only |
| Threading | Single-threaded (+ threaded I/O) | Multi-threaded |
| Persistence | Yes (RDB/AOF) | No |
| Replication / HA | Yes (Sentinel/Cluster) | No (client-side sharding) |
| Extras | Pub/Sub, Lua, transactions, TTL, geo | Simple, minimal |

> [!tip]
> Default to **Redis** — it's a superset for almost every use case. Memcached only wins for **pure, simple key-value caching** at very high throughput where its multi-threaded model squeezes more out of many cores and you need nothing else.

**Resources:** [AWS — Redis vs Memcached](https://aws.amazon.com/elasticache/redis-vs-memcached/) | [Hello Interview — Redis Deep Dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis)

---

## When NOT to Use Redis
🟢 Easy

**The question:** When is Redis the wrong choice?

- **Dataset far larger than RAM** — RAM is expensive; a disk-first DB is cheaper for cold/large data.
- **Complex queries / joins / relational integrity** — use a relational DB; Redis has no rich query language.
- **Primary system of record for critical data** — Redis is usually a cache/secondary store; async replication + in-memory nature make it a poor sole source of truth without careful durability config.
- **Very large individual values** or heavy scans (`KEYS *`) — hurt the single thread.

> [!important]
> Framing that lands: Redis is a **fast cache and data-structure layer**, not a general-purpose database. Use it *alongside* a durable store, not as a drop-in replacement for one.

**Resources:** [Hello Interview — Redis Deep Dive](https://www.hellointerview.com/learn/system-design/deep-dives/redis) | [AWS — What is Redis?](https://aws.amazon.com/elasticache/what-is-redis/)
