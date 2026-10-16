> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 System Design]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# System Design — Fundamentals

> [!important]
> System design = **arranging known building blocks to meet a scale requirement**. There's no single right answer; interviewers watch *how you reason about trade-offs*. This note is the toolbox (each block explained plainly) + a worked example that snaps them together. Patterns like microservices, CQRS, and CAP live in [[_Справочник/backend/architecture|architecture]] — here we assemble them.

> **Related:** [[_Справочник/backend/architecture|architecture]] | [[distributed-systems]] | [[_Справочник/backend/redis|Redis / caching]] | [[_Справочник/backend/sql|SQL]] | [[_Справочник/backend/rabbitmq|RabbitMQ]] | [[networking]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#The interview framework]] | 🔴 High |
| 2 | [[#Back-of-the-envelope estimation]] | 🔴 High |
| 3 | [[#Scaling — vertical vs horizontal]] | 🔴 High |
| 4 | [[#Load balancing]] | 🔴 High |
| 5 | [[#Caching]] | 🔴 High |
| 6 | [[#Scaling the database]] | 🔴 High |
| 7 | [[#CDN, queues, and rate limiting]] | 🟡 Medium |
| 8 | [[#Worked example — a URL shortener]] | 🔴 High |

---

## The interview framework
🔴 High

The #1 mistake is jumping to a solution. Follow a script instead — it works for *every* design question:

1. **Clarify (don't assume).** What exactly are we building? Which features are in scope? Read-heavy or write-heavy? How many users?
2. **Estimate.** Rough numbers — requests/sec, storage/year (see next section). This tells you *whether one machine is even enough*.
3. **High-level design.** Draw the boxes: client → load balancer → app servers → cache → database. Get an end-to-end happy path first.
4. **Deep dive.** Pick the 1–2 hardest pieces (the data model, the hot path) and go deep.
5. **Find bottlenecks.** "What breaks at 10×?" Address single points of failure, hot shards, cache misses.

> [!tip]
> Say your assumptions out loud and keep it a conversation. Interviewers are grading *reasoning and trade-offs*, not whether you memorized Netflix's architecture.

---

## Back-of-the-envelope estimation
🔴 High

You don't need exact numbers — you need the right **order of magnitude** to decide "one server or a thousand?" Round aggressively.

**Worked example — a Twitter-like feed:**
- 300M users, half active daily → ~150M active.
- Each posts twice a day → 300M writes/day. Divide by ~100k sec/day → **~3,000 writes/sec** (average), so plan for ~10× peak → ~30k/sec.
- Reads dominate (people scroll far more than post): assume 100× reads → **~300k reads/sec.** → *This is read-heavy → cache hard.*
- Storage: 300M tweets/day × 300 bytes ≈ 90 GB/day ≈ **32 TB/year.** → *One disk won't hold it → partition.*

> [!tip]
> Handy constants to memorize: ~**100k seconds/day**, 1 char ≈ 1 byte, and the [[computer-architecture#The memory hierarchy|latency ladder]] (memory ns, SSD µs, network ms). The estimate's job is to justify *what you build next*.

---

## Scaling — vertical vs horizontal
🔴 High

- **Vertical (scale up)** — buy a bigger machine (more CPU/RAM). Easy, no code changes… until you hit the biggest machine money can buy, and it's still one single point of failure.
- **Horizontal (scale out)** — add more machines behind a load balancer. Scales almost without limit and survives machine death — but forces you to solve hard problems: statelessness, load balancing, data partitioning ([[distributed-systems|distributed systems]]).

> [!tip]
> The enabling rule for horizontal scaling: **keep app servers stateless.** Push session/state into a shared store (Redis, DB) so *any* server can handle *any* request. A stateless server is a cattle, not a pet — kill it and spin up another.

---

## Load balancing
🔴 High

A **load balancer (LB)** sits in front of your servers and spreads traffic so no single one drowns. It also does health checks (stop sending to a dead server) and enables zero-downtime deploys.

- **Algorithms:** round-robin (simple rotation), least-connections (send to the least-busy — better for uneven requests), hash-based (same user → same server).
- **L4 vs L7:** Layer 4 balances on IP/port (fast, dumb). Layer 7 reads the HTTP request, so it can route by URL/header (e.g. `/api` → one pool, `/images` → another). See [[networking#The layered model (OSI vs TCP/IP)|OSI layers]].

---

## Caching
🔴 High

**Caching** = keep a copy of expensive-to-fetch data somewhere fast (memory), so you don't hit the slow thing (DB, API) every time. It's the highest-leverage tool for read-heavy systems — one Redis hit is ~100× faster than a disk query.

**Where:** browser → CDN → a shared cache layer (Redis/Memcached) → the DB's own cache. Cache at every layer you can.

**Write patterns** (how cache and DB stay in sync):
- **Cache-aside** (most common) — app checks cache; on a miss, reads DB and fills the cache. Simple, but first request is always a miss.
- **Write-through** — write to cache and DB together. Cache always fresh, writes a bit slower.
- **Write-behind** — write to cache now, flush to DB later. Fast, but risky if the cache dies before flushing.

> [!tip]
> The hard parts of caching are **eviction** (what to drop when full — usually LRU) and **invalidation** (keeping it from serving stale data). Deep dive: [[_Справочник/backend/redis|Redis]] and [[_Справочник/frontend/Caching/Caching Strategies|caching strategies]].

---

## Scaling the database
🔴 High

Usually the first thing to fall over. The ladder, in order:

1. **Indexes first.** Most "slow DB" problems are a missing index, not a scale problem. ([[_Справочник/backend/sql|SQL]])
2. **Read replicas.** Copy the DB; send reads to replicas, writes to the primary. Scales reads. ([[distributed-systems#Replication — copies of your data|replication]])
3. **Sharding (partitioning).** Split data across machines by a key. Scales writes and storage — but cross-shard queries and choosing a good shard key are painful. ([[distributed-systems#Partitioning and consistent hashing|consistent hashing]])
4. **SQL vs NoSQL.** SQL for relationships + transactions ([[_Справочник/backend/sql|SQL]]); NoSQL for massive scale + flexible schema ([[_Справочник/backend/mongodb|MongoDB]]). Pick by access pattern, not hype.

> [!tip]
> Order matters: reach for the cheap fix (index, cache) before the expensive one (sharding). Sharding is a one-way door — hard to undo.

---

## CDN, queues, and rate limiting
🟡 Medium

Three more blocks you'll reach for constantly:

- **CDN** — servers near users that cache static files (images, JS, video). Cuts latency (content is physically closer) and offloads your origin. See [[_Справочник/frontend/Caching/HTTP Cache|HTTP cache]].
- **Message queues** — decouple slow work from the request. Instead of resizing an image while the user waits, drop a job on a queue and return instantly; a worker handles it. Absorbs traffic spikes too. ([[_Справочник/backend/rabbitmq|RabbitMQ]])
- **Rate limiting** — protect your system from abuse/overload by capping requests per user. The go-to algorithm is the **token bucket**: each user has a bucket that refills at a steady rate; each request spends a token; empty bucket → rejected (HTTP 429).

---

## Worked example — a URL shortener
🔴 High

*"Design TinyURL."* Watch the blocks click together:

1. **Clarify:** shorten a long URL → short code; visiting the code redirects. Read-heavy (far more clicks than creations).
2. **Estimate:** say 100M new URLs/month, 100:1 read:write → ~40 writes/sec (100M ÷ ~2.6M sec/month) and ~4,000 redirects/sec on average (plan ~10× for peaks). Small data (~a few hundred bytes each), but billions of rows over time.
3. **The core trick — generating the short code:**
   - Give each URL a unique number (an auto-increment ID or a distributed ID generator), then **Base62-encode** it (`0-9a-zA-Z`). 62⁷ ≈ 3.5 trillion codes in just 7 characters.
   - Store `code → long URL` in a key-value DB.
4. **The redirect (the hot path):** look up `code`, return `301`/`302`. This read is everything, so **cache it** — most traffic hits a small set of popular links, so a cache soaks up ~all reads.
5. **Scale:** stateless app servers behind a load balancer; **shard** the DB by code; put popular codes in **Redis**; a **CDN** isn't needed (redirects are tiny) but caching is.

> [!tip]
> Notice the pattern: *estimate → spot it's read-heavy → cache the hot path → shard the storage.* Most designs (pastebin, image host, feed) are variations on this same move.

---

## Sources & further reading
- [System Design Primer — donnemartin (the canonical free repo)](https://github.com/donnemartin/system-design-primer)
- [System Design course — Karan Pratap Singh (clear, structured, free)](https://github.com/karanpratapsingh/system-design)
- [System Design for Beginners — one-article overview (Shivam Bhadani)](https://medium.com/@shivambhadani_/system-design-for-beginners-everything-you-need-in-one-article-c74eb702540b)
- [ByteByteGo — newsletter & diagrams (Alex Xu)](https://blog.bytebytego.com/)
- [Designing Data-Intensive Applications — Martin Kleppmann (book)](https://dataintensive.net/)
