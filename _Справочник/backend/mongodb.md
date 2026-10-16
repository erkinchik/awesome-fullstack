> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 MongoDB]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# MongoDB (NoSQL / Document DB) — Interview Prep

> [!important]
> The essentials of MongoDB for backend interviews — the document model, when to choose it over SQL, data modeling (embed vs reference), indexing, aggregation, and the distributed pieces (replication, sharding, transactions). MongoDB is the **document-store** representative of NoSQL; other families are key-value ([[redis]]), wide-column (Cassandra), and graph (Neo4j). Compare with [[sql]] and [[architecture#CAP Theorem]]. Grounded in the [official docs](https://www.mongodb.com/docs/manual/).

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#NoSQL & the Document Model]] | 🔴 High priority |
| 2 | [[#SQL vs NoSQL — When to Use Which]] | 🔴 High priority |
| 3 | [[#Documents, Collections & BSON]] | 🟢 Easy |
| 4 | [[#Data Modeling — Embed vs Reference]] | 🔴 High priority |
| 5 | [[#Indexes]] | 🔴 High priority |
| 6 | [[#Aggregation Pipeline]] | 🟡 Medium |
| 7 | [[#Read/Write Concerns & Consistency]] | 🟡 Medium |
| 8 | [[#Transactions (ACID)]] | 🟡 Medium |
| 9 | [[#Replication (Replica Sets)]] | 🔴 High priority |
| 10 | [[#Sharding]] | 🔴 High priority |
| 11 | [[#Schema Design Patterns & Anti-Patterns]] | 🟡 Medium |
| 12 | [[#When NOT to Use MongoDB]] | 🟢 Easy |

---

## NoSQL & the Document Model
🔴 High priority

**The question:** What is NoSQL and what kind of database is MongoDB?

**NoSQL** = non-relational databases that trade the rigid table/row schema for flexibility and horizontal scale. Four families:

| Family | Stores | Examples |
|--------|--------|----------|
| **Document** | self-describing JSON-like docs | **MongoDB**, CouchDB |
| Key-value | hash of key → value | [[redis]], DynamoDB |
| Wide-column | rows with dynamic columns | Cassandra, HBase |
| Graph | nodes + edges | Neo4j |

MongoDB is **document-oriented**: data is stored as **BSON** (binary JSON) documents grouped into **collections**. A document can nest objects and arrays, so related data lives together and schema can vary between documents.

> [!tip]
> The one-liner: "MongoDB stores flexible, self-describing documents instead of rows across fixed tables — you model around how you *read* the data, not around normalization."

**Resources:** [MongoDB — NoSQL Explained](https://www.mongodb.com/resources/basics/databases/nosql-explained) | [MongoDB — Documents](https://www.mongodb.com/docs/manual/core/document/)

---

## SQL vs NoSQL — When to Use Which
🔴 High priority

**The question:** When would you choose MongoDB over PostgreSQL?

| | SQL (Postgres) | MongoDB |
|---|---|---|
| Schema | Fixed, enforced | Flexible per document |
| Model | Normalized tables + JOINs | Documents (embed related data) |
| Scaling | Vertical first; sharding is hard | Horizontal sharding built-in |
| Transactions | Core strength (ACID) | Supported, but single-doc-first |
| Consistency | Strong by default | Tunable (see concerns) |
| Query | Rich SQL, ad-hoc JOINs | Rich, but JOINs (`$lookup`) are limited |

**Choose MongoDB when:** evolving/varied schema, document-shaped data read together, high write throughput with horizontal scale, rapid iteration.
**Choose SQL when:** strong relational integrity, complex ad-hoc JOINs/reporting, multi-entity transactions are the norm, well-known stable schema.

> [!important]
> "NoSQL vs SQL" isn't "new vs old" — it's **access-pattern-driven vs relationship-driven**. Most systems are still best served by a relational DB; reach for MongoDB when the data is genuinely document-shaped or you need painless horizontal scale. Polyglot persistence (both, per service) is normal — see [[architecture#Database Per Service Pattern]].

**Resources:** [MongoDB — NoSQL vs SQL](https://www.mongodb.com/resources/basics/databases/nosql-explained/nosql-vs-sql) | [MongoDB — SQL comparison](https://www.mongodb.com/docs/manual/reference/sql-comparison/)

---

## Documents, Collections & BSON
🟢 Easy

**The question:** What are the core building blocks?

- **Document** — a BSON record (JSON-like: fields → values, nestable). Max **16 MB** each. Every document has a unique `_id` (auto-generated **ObjectId** if you don't supply one).
- **Collection** — a group of documents (the analogue of a table), but **schemaless by default** — documents in one collection can have different fields.
- **BSON** — Binary JSON: adds types JSON lacks (`ObjectId`, `Date`, `Decimal128`, binary, etc.) and is fast to traverse.
- **Database** — a group of collections.

> [!tip]
> Schemaless ≠ schema-free in practice. Use **schema validation** (JSON Schema rules on a collection) or an ODM like **Mongoose** to keep documents consistent — interviewers like hearing that you don't treat "flexible" as "no discipline."

**Resources:** [MongoDB — Documents](https://www.mongodb.com/docs/manual/core/document/) | [MongoDB — BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)

---

## Data Modeling — Embed vs Reference
🔴 High priority

**The question:** How do you decide between embedding and referencing?

This is *the* MongoDB design decision. You model around **access patterns**, not normal forms.

**Embed** (nest the related data inside the parent document) when:
- Data is read together ("contains" / one-to-few, e.g. a post and its address).
- The embedded data doesn't grow unbounded.
- You want a single-round-trip read and atomic single-document updates.

**Reference** (store an `_id` pointer, join with `$lookup` or a second query) when:
- The related set is large or grows unbounded (one-to-many/many-to-many).
- The data is shared or updated independently.
- Embedding would push the document toward the 16 MB limit.

```js
// Embedded: order with its line items in one document
{ _id: 1, user: "ada", items: [ { sku: "A", qty: 2 }, { sku: "B", qty: 1 } ] }

// Referenced: order points to product documents
{ _id: 1, user: "ada", productIds: [ 101, 102 ] }
```

> [!important]
> Rule of thumb: **embed for "read together / bounded", reference for "large / independent / unbounded".** Denormalization (duplicating some fields) is normal and expected in MongoDB — you trade storage and update-fan-out for fast reads.

**Resources:** [MongoDB — Data Model Design](https://www.mongodb.com/docs/manual/data-modeling/) | [MongoDB — Embedded vs References](https://www.mongodb.com/docs/manual/data-modeling/concepts/embedding-vs-references/)

---

## Indexes
🔴 High priority

**The question:** How does indexing work in MongoDB?

Without an index, a query does a **collection scan** (O(N)). Indexes (B-tree) make lookups fast — same idea as [[sql#Indexes — Types, When to Use, When Not To|SQL indexes]].

**Types:**
- **Single-field** — on one field. `_id` is always indexed.
- **Compound** — multiple fields; order matters. Follow the **ESR rule**: **E**quality fields → **S**ort fields → **R**ange fields.
- **Multikey** — automatically used on array fields (indexes each element).
- **Text**, **Geospatial (2dsphere)**, **Hashed** (for hashed sharding), **TTL** (auto-expire documents after N seconds).

**Covered query** — when a query can be answered entirely from the index (all needed fields are in it), MongoDB never touches the documents → fastest. Use `explain()` to check.

> [!warning]
> Indexes cost write throughput and RAM (they should fit in memory). Don't over-index. Confirm queries actually use them with `explain("executionStats")` — an unused index is pure overhead.

**Resources:** [MongoDB — Indexes](https://www.mongodb.com/docs/manual/indexes/) | [MongoDB — ESR Rule](https://www.mongodb.com/docs/manual/tutorial/equality-sort-range-rule/)

---

## Aggregation Pipeline
🟡 Medium

**The question:** How do you do analytics/transformations in MongoDB?

The **aggregation pipeline** processes documents through a sequence of **stages**, each transforming the stream and passing it on — the MongoDB analogue of SQL `GROUP BY` + more.

Common stages:
- `$match` — filter (put it first to use indexes and cut the working set).
- `$group` — aggregate (sum, avg, count) by a key.
- `$project` / `$addFields` — reshape documents.
- `$sort`, `$limit`, `$skip`.
- `$lookup` — left-outer JOIN to another collection.
- `$unwind` — flatten an array into multiple documents.

```js
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$user", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } },
])
```

> [!tip]
> Put `$match` (and `$sort` on an indexed field) **as early as possible** so the pipeline uses indexes and processes fewer documents downstream. Heavy `$lookup`/`$unwind` on large collections is a common performance smell.

**Resources:** [MongoDB — Aggregation Pipeline](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/) | [MongoDB — Pipeline stages](https://www.mongodb.com/docs/manual/reference/operator/aggregation-pipeline/)

---

## Read/Write Concerns & Consistency
🟡 Medium

**The question:** How is consistency tuned in MongoDB?

MongoDB lets you trade latency vs durability/consistency per operation:

- **Write concern (`w`)** — how many nodes must acknowledge a write. `w:1` = primary only (fast, can be lost on failover); `w:"majority"` = a majority of replica-set members (durable). `j:true` also waits for the on-disk journal.
- **Read concern** — what consistency a read sees: `local`, `majority` (only majority-committed data), `snapshot` (for transactions), `linearizable`.
- **Read preference** — which node serves reads: `primary` (default, freshest) vs `secondary`/`secondaryPreferred` (scale reads, but possibly **stale** due to async replication).

> [!important]
> The interview point: reads from secondaries scale throughput but can be **stale** (replication is async). For read-your-writes correctness, read from the primary or use `w:"majority"` + `readConcern:"majority"`. This is CAP/PACELC made concrete — see [[architecture#CAP Theorem]].

**Resources:** [MongoDB — Write Concern](https://www.mongodb.com/docs/manual/reference/write-concern/) | [MongoDB — Read Concern](https://www.mongodb.com/docs/manual/reference/read-concern/)

---

## Transactions (ACID)
🟡 Medium

**The question:** Does MongoDB support ACID transactions?

- **Single-document writes are always atomic** — even when they update nested objects/arrays. Good schema design (embedding related data) means you often **don't need** multi-document transactions.
- **Multi-document ACID transactions** are supported: since **4.0** across a **replica set**, and since **4.2** across a **sharded cluster** (distributed transactions). They provide snapshot isolation and all-or-nothing commit.

> [!warning]
> Multi-document transactions carry a performance cost and were a later addition — they're a **fallback, not the default tool**. If you find yourself needing them everywhere, your schema is probably too relational; reconsider embedding. This is the opposite of SQL, where transactions are the everyday primitive.

**Resources:** [MongoDB — Transactions](https://www.mongodb.com/docs/manual/core/transactions/) | [MongoDB — Multi-Document ACID Transactions (GA)](https://www.mongodb.com/company/blog/product-release-announcements/mongodb-multi-document-acid-transactions-general-availability)

---

## Replication (Replica Sets)
🔴 High priority

**The question:** How does MongoDB provide high availability?

A **replica set** is a group of `mongod` nodes holding the same data:
- **Primary** — takes all writes; records them in the **oplog** (operations log).
- **Secondaries** — asynchronously replay the oplog to stay in sync; can serve reads.
- **Automatic failover** — if the primary goes down, the remaining members hold an **election** and a secondary is promoted (needs a **majority** to elect). An **arbiter** can vote without holding data (to break ties).

Benefits: redundancy (survive a node loss) and read scaling. Use an **odd** number of voting members so a majority can always form.

> [!important]
> Replica set = **HA + durability** for one dataset; Sharding = **horizontal scale**. They compose: each shard is itself a replica set. "Odd number of members, `w:majority` writes, automatic election on primary failure" is the crisp HA answer.

**Resources:** [MongoDB — Replication](https://www.mongodb.com/docs/manual/replication/) | [MongoDB — Replica Set Elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/)

---

## Sharding
🔴 High priority

**The question:** How does MongoDB scale horizontally?

**Sharding** partitions a collection across multiple shards (each a replica set), so data and load spread across machines.

- **Shard key** — the field(s) that decide which shard a document lands on. MongoDB splits the key range into **chunks** and balances them across shards.
- **Router (`mongos`)** — routes queries; **config servers** hold the cluster metadata.
- **Ranged vs hashed** sharding — hashed spreads writes evenly; ranged keeps related keys together (better for range queries but risks hotspots).

> [!warning]
> **The shard key is the most important and hardest-to-change decision.** A poor key (low cardinality, or monotonically increasing like a timestamp/ObjectId) creates a **hot shard** — all writes hit one node and you lose the benefit of sharding. Pick a high-cardinality, evenly-distributed key aligned with your query patterns.

**Resources:** [MongoDB — Sharding](https://www.mongodb.com/docs/manual/sharding/) | [MongoDB — Shard Keys](https://www.mongodb.com/docs/manual/core/sharding-shard-key/)

---

## Schema Design Patterns & Anti-Patterns
🟡 Medium

**The question:** What are common MongoDB schema patterns and mistakes?

**Useful patterns:**
- **Bucket** — group time-series/IoT readings into per-interval documents (fewer, larger docs).
- **Computed** — precompute/store rollups (sums, counts) instead of aggregating on every read.
- **Subset** — embed a small hot slice (e.g. last 10 reviews) and reference the rest.

**Anti-patterns (red flags):**
- **Unbounded arrays** — arrays that grow forever inside a document → the document keeps growing toward 16 MB and updates get slow. Reference instead.
- **Massive documents** near the 16 MB limit.
- **Too many collections**, or using MongoDB like a relational DB with heavy `$lookup` everywhere.

> [!tip]
> Design starts from the **queries**: list your access patterns first, then shape documents so the common reads are single-document lookups. "Model for the app's read patterns" is the mindset interviewers want.

**Resources:** [MongoDB — Building With Patterns](https://www.mongodb.com/blog/post/building-with-patterns-a-summary) | [MongoDB — Schema Anti-Patterns](https://www.mongodb.com/developer/products/mongodb/schema-design-anti-pattern-massive-arrays/)

---

## When NOT to Use MongoDB
🟢 Easy

**The question:** When is MongoDB the wrong choice?

- **Highly relational data** with lots of ad-hoc JOINs and multi-entity transactions → a relational DB fits better.
- **Complex reporting / analytics** across many entities → SQL or a data warehouse.
- **Strict, well-known schema** with strong integrity constraints → Postgres gives you enforcement for free.
- Cases where you'd fight the model with constant `$lookup` and multi-document transactions — that's a signal the data is relational.

> [!important]
> Honest framing: MongoDB shines for **document-shaped, access-pattern-driven data at scale**. It's not a universal replacement for a relational DB — many teams use **both** (polyglot persistence), each where it fits.

**Resources:** [MongoDB — SQL comparison](https://www.mongodb.com/docs/manual/reference/sql-comparison/) | [MongoDB — NoSQL vs SQL](https://www.mongodb.com/resources/basics/databases/nosql-explained/nosql-vs-sql)
