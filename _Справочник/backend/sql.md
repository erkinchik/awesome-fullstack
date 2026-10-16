> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 PostgreSQL]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# SQL Interview Prep — Backend Node.js Developer

> [!important]
> This file covers 30 core SQL topics commonly asked in backend Node.js developer interviews. Each answer is written for a mid-to-senior level developer. PostgreSQL is the primary dialect unless otherwise noted.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#1. JOINs — Types and Examples]] | 🔴 High priority |
| 2 | [[#2. Subqueries vs JOINs]] | 🟡 Medium |
| 3 | [[#3. Indexes — Types, When to Use, When Not To]] | 🔴 High priority |
| 4 | [[#4. EXPLAIN / EXPLAIN ANALYZE]] | 🟡 Medium |
| 5 | [[#5. Transactions and ACID Properties]] | 🔴 High priority |
| 6 | [[#6. Isolation Levels]] | 🔴 High priority |
| 7 | [[#7. Deadlocks]] | 🟡 Medium |
| 8 | [[#8. Normalization — 1NF, 2NF, 3NF, BCNF]] | 🟡 Medium |
| 9 | [[#9. Denormalization]] | 🟡 Medium |
| 10 | [[#10. Primary Key vs Unique vs Foreign Key]] | 🟢 Easy |
| 11 | [[#11. NULL Handling]] | 🟡 Medium |
| 12 | [[#12. Window Functions]] | 🔴 High priority |
| 13 | [[#13. GROUP BY vs HAVING vs WHERE]] | 🟢 Easy |
| 14 | [[#14. CTEs — WITH Clause and Recursive CTEs]] | 🟡 Medium |
| 15 | [[#15. Views vs Materialized Views]] | 🟡 Medium |
| 16 | [[#16. Stored Procedures vs Functions]] | 🟡 Medium |
| 17 | [[#17. Triggers]] | 🟡 Medium |
| 18 | [[#18. N+1 Query Problem]] | 🔴 High priority |
| 19 | [[#19. Pagination — OFFSET/LIMIT vs Keyset]] | 🔴 High priority |
| 20 | [[#20. Sharding vs Partitioning]] | 🟡 Medium |
| 21 | [[#21. Replication]] | 🟡 Medium |
| 22 | [[#22. Connection Pooling]] | 🔴 High priority |
| 23 | [[#23. ORM vs Raw SQL]] | 🟡 Medium |
| 24 | [[#24. PostgreSQL-Specific Features]] | 🟡 Medium |
| 25 | [[#25. Query Optimization Strategies]] | 🔴 High priority |
| 26 | [[#26. UNION vs UNION ALL]] | 🟢 Easy |
| 27 | [[#27. EXISTS vs IN vs JOIN]] | 🟡 Medium |
| 28 | [[#28. Aggregate Functions]] | 🟢 Easy |
| 29 | [[#29. String and Date Functions]] | 🟢 Easy |
| 30 | [[#30. Database Migrations Best Practices]] | 🔴 High priority |

---

## 1. JOINs — Types and Examples

🔴 **High priority**

A JOIN combines rows from two or more tables based on a related column. JOINs are fundamental to relational databases and appear in virtually every backend interview.

### INNER JOIN

Returns only rows where there is a match in **both** tables.

```sql
SELECT u.id, u.name, o.id AS order_id, o.total
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
-- Only users who have at least one order are returned
```

### LEFT JOIN (LEFT OUTER JOIN)

Returns **all rows from the left table** and matched rows from the right. Unmatched right-side columns are NULL.

```sql
SELECT u.id, u.name, o.id AS order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
-- All users returned; order_id is NULL for users with no orders
```

### RIGHT JOIN (RIGHT OUTER JOIN)

Returns **all rows from the right table** and matched rows from the left. Rarely used — a LEFT JOIN with swapped table order achieves the same result.

```sql
SELECT u.name, o.id AS order_id
FROM orders o
RIGHT JOIN users u ON o.user_id = u.id;
```

### FULL OUTER JOIN

Returns **all rows from both tables**. Where there is no match, NULLs fill in.

```sql
SELECT u.name, o.id AS order_id
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;
-- Users with no orders AND orders with no matching user both appear
```

### CROSS JOIN

Returns the **Cartesian product** — every row from the left table paired with every row from the right. Rarely needed; use carefully.

```sql
SELECT colors.name, sizes.label
FROM colors
CROSS JOIN sizes;
-- If colors has 3 rows and sizes has 4, result has 12 rows
```

### SELF JOIN

A table joined to **itself**. Useful for hierarchical data (employees and their managers).

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

> [!tip]
> In an interview, always clarify which JOIN type you'd use and **why**. If the question says "find users who haven't ordered," the answer is LEFT JOIN + `WHERE o.id IS NULL`, not a subquery with NOT IN (which has NULL-trap issues).

---

## 2. Subqueries vs JOINs

🟡 **Medium**

### Subqueries

A subquery is a SELECT nested inside another query. They can appear in SELECT, FROM, WHERE, or HAVING clauses.

```sql
-- Scalar subquery in SELECT
SELECT name,
       (SELECT COUNT(*) FROM orders WHERE user_id = u.id) AS order_count
FROM users u;

-- Subquery in WHERE (correlated)
SELECT name FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id AND o.total > 100
);

-- Subquery in FROM (derived table)
SELECT avg_data.user_id, avg_data.avg_total
FROM (
  SELECT user_id, AVG(total) AS avg_total
  FROM orders
  GROUP BY user_id
) AS avg_data
WHERE avg_data.avg_total > 50;
```

### JOINs

```sql
-- Same result as the scalar subquery above, but often faster
SELECT u.name, COUNT(o.id) AS order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;
```

### When to use which

| Scenario | Prefer |
|---|---|
| Filtering on aggregated result | Subquery or CTE |
| Simple relation lookup | JOIN |
| Check existence only | EXISTS subquery |
| Reusability / readability | CTE |
| Performance-critical, large dataset | JOIN (often faster — optimizer can use indexes better) |

> [!warning]
> **Correlated subqueries** (referencing the outer query) execute once **per row** of the outer query. On large tables this is catastrophically slow. Prefer JOIN or CTE.

> [!tip]
> The query planner in PostgreSQL often rewrites subqueries as JOINs internally, but it's better to express the intent clearly. Use EXPLAIN ANALYZE to verify.

---

## 3. Indexes — Types, When to Use, When Not To

🔴 **High priority**

An index is a data structure that speeds up row lookups at the cost of extra storage and slower writes (INSERT/UPDATE/DELETE must maintain the index).

### How indexes work (B-tree, the default)

PostgreSQL's default index type is a **B-tree** (balanced tree). It supports equality (`=`), range (`<`, `>`, `BETWEEN`), and sort operations.

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
```

### Index Types

| Type           | Use case                                                          | Example                                      |
| -------------- | ----------------------------------------------------------------- | -------------------------------------------- |
| **B-tree**     | Equality, range, ORDER BY                                         | Most columns                                 |
| **Hash**       | Equality only, slightly faster than B-tree for `=`                | `id = $1` with no range queries              |
| **GIN**        | Full-text search, JSONB, arrays                                   | `tsvector`, `jsonb @>`, `array && array`     |
| **GiST**       | Geometric, full-text, nearest-neighbor                            | PostGIS, `tsquery`                           |
| **BRIN**       | Very large tables with naturally ordered data (e.g., time-series) | `created_at` on a huge append-only log table |
| **Partial**    | Index only a subset of rows                                       | `WHERE deleted_at IS NULL`                   |
| **Expression** | Index on a computed value                                         | `LOWER(email)`                               |

```sql
-- Partial index: only index active users
CREATE INDEX idx_active_users ON users(email) WHERE deleted_at IS NULL;

-- Expression index: case-insensitive email lookup
CREATE INDEX idx_users_email_lower ON users(LOWER(email));

-- GIN for JSONB
CREATE INDEX idx_metadata ON products USING GIN(metadata);

-- Full-text search
CREATE INDEX idx_articles_fts ON articles USING GIN(to_tsvector('english', body));
```

### Composite indexes — column order matters

```sql
CREATE INDEX idx_orders_composite ON orders(user_id, status, created_at);
-- This index helps:   WHERE user_id = $1 AND status = $2
-- This index helps:   WHERE user_id = $1
-- This index does NOT help: WHERE status = $2 (skips first column)
```

The **leftmost prefix rule**: a composite index on (A, B, C) is used for queries filtering on A, A+B, or A+B+C, but not B or C alone.

### When NOT to use indexes

- Tables with very few rows (full scan is faster)
- Columns with very low cardinality (e.g., a boolean `is_active` on a table that's 95% active — index on that alone is useless)
- Columns that are written to extremely frequently (each write updates all indexes)
- Temporary/staging tables used for bulk loading (drop indexes before bulk insert, recreate after)

> [!tip]
> **Covering index**: if all columns a query needs are in the index, PostgreSQL can answer the query using only the index (index-only scan) — no heap access needed. This is very fast.
> ```sql
> -- Query: SELECT email, created_at FROM users WHERE email = $1
> CREATE INDEX idx_covering ON users(email, created_at);
> ```

> [!warning]
> **Index bloat**: over time, frequent updates/deletes leave dead tuples in indexes. Run `VACUUM` (or enable autovacuum) and monitor with `pg_stat_user_indexes`.

---

## 4. EXPLAIN / EXPLAIN ANALYZE

🟡 **Medium**

`EXPLAIN` shows the **query plan** PostgreSQL will use. `EXPLAIN ANALYZE` actually **executes** the query and shows real timing.

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 42;

EXPLAIN ANALYZE
SELECT u.name, COUNT(o.id)
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id;
```

### Reading the output

```
Seq Scan on orders  (cost=0.00..3210.00 rows=1000 width=48) (actual time=0.05..12.3 rows=987 loops=1)
  Filter: (user_id = 42)
  Rows Removed by Filter: 99013
```

Key fields:

| Field | Meaning |
|---|---|
| **Seq Scan** | Full table scan — no index used |
| **Index Scan** | Uses an index, but reads heap for each row |
| **Index Only Scan** | Answers entirely from index (fastest) |
| **Bitmap Heap Scan** | Collects matching pages from index, then reads heap in order |
| **Hash Join** | Builds a hash table from one side, probes with the other |
| **Nested Loop** | For each row on the outer side, scan inner side — good for small datasets |
| **Merge Join** | Both inputs sorted; good for large sorted datasets |
| `cost=start..total` | Estimated cost in arbitrary planner units |
| `rows=N` | Estimated row count |
| `actual time=start..end` | Real execution time in ms (ANALYZE only) |
| `loops=N` | How many times this node was executed |

### Common red flags

- **Seq Scan** on a large table when you expect an index — check if the index exists and is being used
- **rows=1000 actual rows=50000** — bad statistics; run `ANALYZE tablename`
- **High loops count** on a nested loop — may indicate an N+1 pattern
- **Sort** node with high memory usage — consider adding an index to avoid sorting

```sql
-- More verbose output with buffers
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE user_id = 42;
```

> [!tip]
> Use `EXPLAIN (FORMAT JSON)` and paste into **explain.dalibo.com** or **pgMustard** for a visual plan. Much easier to read for complex queries.

> [!important]
> `EXPLAIN ANALYZE` actually runs the query. For destructive statements, wrap in a transaction and roll back:
> ```sql
> BEGIN;
> EXPLAIN ANALYZE DELETE FROM orders WHERE user_id = 99;
> ROLLBACK;
> ```

---

## 5. Transactions and ACID Properties

🔴 **High priority**

A **transaction** is a unit of work that is either fully committed or fully rolled back.

```sql
BEGIN;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT; -- or ROLLBACK if something went wrong
```

### ACID

| Property | Meaning |
|---|---|
| **Atomicity** | All operations in a transaction succeed together or none do. No partial commits. |
| **Consistency** | A transaction brings the database from one valid state to another. Constraints (FK, CHECK, UNIQUE) are enforced. |
| **Isolation** | Concurrent transactions do not see each other's intermediate states (to the degree configured by isolation level). |
| **Durability** | Once committed, data survives crashes. PostgreSQL uses WAL (Write-Ahead Log) for this. |

### In Node.js (with pg / node-postgres)

```javascript
const client = await pool.connect();
try {
  await client.query('BEGIN');
  await client.query(
    'UPDATE accounts SET balance = balance - $1 WHERE id = $2',
    [100, 1]
  );
  await client.query(
    'UPDATE accounts SET balance = balance + $1 WHERE id = $2',
    [100, 2]
  );
  await client.query('COMMIT');
} catch (err) {
  await client.query('ROLLBACK');
  throw err;
} finally {
  client.release();
}
```

### With TypeORM

```typescript
await dataSource.transaction(async (manager) => {
  await manager.decrement(Account, { id: 1 }, 'balance', 100);
  await manager.increment(Account, { id: 2 }, 'balance', 100);
});
```

### With Prisma

```typescript
await prisma.$transaction([
  prisma.account.update({ where: { id: 1 }, data: { balance: { decrement: 100 } } }),
  prisma.account.update({ where: { id: 2 }, data: { balance: { increment: 100 } } }),
]);
// Interactive transaction (for conditional logic):
await prisma.$transaction(async (tx) => {
  const sender = await tx.account.findUnique({ where: { id: 1 } });
  if (sender.balance < 100) throw new Error('Insufficient funds');
  await tx.account.update({ where: { id: 1 }, data: { balance: { decrement: 100 } } });
  await tx.account.update({ where: { id: 2 }, data: { balance: { increment: 100 } } });
});
```

> [!tip]
> Keep transactions **short**. Long-running transactions hold locks, block VACUUM, and increase the chance of deadlocks and lock contention.

---

## 6. Isolation Levels

🔴 **High priority**

Isolation levels define how much a transaction can see from other concurrent transactions. There is a trade-off between correctness and performance.

### The anomalies

| Anomaly | Description |
|---|---|
| **Dirty read** | Reading uncommitted changes from another transaction |
| **Non-repeatable read** | Reading the same row twice gives different results (another transaction committed a change between reads) |
| **Phantom read** | A range query returns different rows on re-execution (another transaction inserted/deleted rows) |

### Isolation levels and what they prevent

| Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED *(PG default)* | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Possible* |
| SERIALIZABLE | Prevented | Prevented | Prevented |

*PostgreSQL's REPEATABLE READ actually prevents phantoms too, due to MVCC.

### Setting isolation level

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- or
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

### In Node.js

```javascript
await client.query('BEGIN ISOLATION LEVEL REPEATABLE READ');
```

### Practical guidance

- **READ COMMITTED** is fine for most CRUD operations.
- **REPEATABLE READ** when you read data and then make decisions based on it within a single transaction (e.g., read stock count, decide to sell).
- **SERIALIZABLE** for financial operations or any "if-this-then-that" logic where correctness is critical. Comes with higher retry overhead (serialization failures return error code 40001).

> [!warning]
> **READ UNCOMMITTED** is not truly supported in PostgreSQL — it behaves like READ COMMITTED. But other databases (MySQL) do allow dirty reads.

> [!tip]
> PostgreSQL uses **MVCC** (Multi-Version Concurrency Control). Readers never block writers and writers never block readers. Each transaction sees a snapshot of the database at the moment the transaction (or statement, for READ COMMITTED) began.

---

## 7. Deadlocks

🟡 **Medium**

A deadlock occurs when two or more transactions are each waiting for the other to release a lock — a circular dependency.

```
Transaction A: LOCK row 1, then tries to LOCK row 2
Transaction B: LOCK row 2, then tries to LOCK row 1
-- Both are stuck waiting forever
```

PostgreSQL detects deadlocks and automatically aborts one of the transactions with error code `40P01`.

### Example

```sql
-- Session A
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- (waits for Session B to release lock on row 2)
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- Session B (concurrent)
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 2;
-- (waits for Session A to release lock on row 1)
UPDATE accounts SET balance = balance + 50 WHERE id = 1;
-- DEADLOCK!
```

### Prevention strategies

1. **Always acquire locks in the same order** — if every transaction locks rows by `id ASC`, circular waits cannot form.
2. **Keep transactions short** — less time holding locks = less chance of conflict.
3. **Use `SELECT ... FOR UPDATE SKIP LOCKED`** — for job queue patterns, skip rows already locked.
4. **Use `LOCK TABLE ... IN SHARE ROW EXCLUSIVE MODE`** only when necessary.
5. **Retry on deadlock** — in application code, detect error code `40P01` and retry.

```javascript
// Node.js retry pattern
async function withDeadlockRetry(fn, retries = 3) {
  for (let attempt = 0; attempt < retries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (err.code === '40P01' && attempt < retries - 1) {
        await new Promise(r => setTimeout(r, Math.random() * 100));
        continue;
      }
      throw err;
    }
  }
}
```

```sql
-- Job queue: skip locked rows instead of waiting
SELECT id, payload FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

> [!warning]
> **Lock ordering is the most reliable prevention**. Document the canonical order (e.g., always update `users` before `accounts`) and enforce it across the codebase.

---

## 8. Normalization — 1NF, 2NF, 3NF, BCNF

🟡 **Medium**

Normalization is the process of organizing a database to reduce data redundancy and improve data integrity. Each "normal form" builds on the previous.

### First Normal Form (1NF)

- Each column contains atomic (indivisible) values
- No repeating groups or arrays in columns

```sql
-- BAD: violates 1NF
CREATE TABLE orders (
  id INT,
  product_names TEXT  -- "Apple, Banana, Cherry" — not atomic
);

-- GOOD: 1NF
CREATE TABLE order_items (
  order_id INT,
  product_name TEXT
);
```

### Second Normal Form (2NF)

- Must be in 1NF
- Every non-key column must depend on the **entire** primary key (no partial dependency)
- Only relevant when the primary key is composite

```sql
-- BAD: product_name depends only on product_id, not the full key (order_id, product_id)
CREATE TABLE order_items (
  order_id    INT,
  product_id  INT,
  product_name TEXT,   -- depends only on product_id
  quantity    INT,     -- depends on (order_id, product_id) ✓
  PRIMARY KEY (order_id, product_id)
);

-- GOOD: separate products table
CREATE TABLE products (id INT PRIMARY KEY, name TEXT);
CREATE TABLE order_items (
  order_id   INT,
  product_id INT REFERENCES products(id),
  quantity   INT,
  PRIMARY KEY (order_id, product_id)
);
```

### Third Normal Form (3NF)

- Must be in 2NF
- No transitive dependencies — non-key columns must not depend on other non-key columns

```sql
-- BAD: zip_code → city (transitive dependency)
CREATE TABLE customers (
  id       INT PRIMARY KEY,
  name     TEXT,
  zip_code TEXT,
  city     TEXT  -- determined by zip_code, not by id directly
);

-- GOOD
CREATE TABLE zip_codes (zip TEXT PRIMARY KEY, city TEXT);
CREATE TABLE customers (id INT PRIMARY KEY, name TEXT, zip_code TEXT REFERENCES zip_codes(zip));
```

### Boyce-Codd Normal Form (BCNF)

- A stricter version of 3NF
- For every functional dependency X → Y, X must be a superkey
- Handles edge cases where 3NF still allows anomalies with overlapping candidate keys

> [!tip]
> In practice, **3NF is the target for most OLTP databases**. BCNF is mentioned in interviews to show depth of knowledge. Beyond 3NF, normalization often comes at a significant performance cost.

---

## 9. Denormalization

🟡 **Medium**

Denormalization is the intentional introduction of redundancy to improve read performance, at the cost of more complex writes and potential inconsistency.

### When to denormalize

- Read-heavy workloads where JOINs are expensive
- Analytics / reporting tables (OLAP)
- Caching aggregated values to avoid recalculation
- High-traffic APIs where latency matters more than perfect normalization

### Techniques

```sql
-- 1. Store computed aggregates
ALTER TABLE users ADD COLUMN order_count INT DEFAULT 0;
-- Update via trigger or application logic on each order insert/delete

-- 2. Duplicate frequently-joined data
ALTER TABLE order_items ADD COLUMN product_name TEXT;
-- Avoid JOIN to products table on every read (at the cost of stale data risk)

-- 3. Flatten a hierarchy into a single table
CREATE TABLE user_profiles (
  user_id      INT PRIMARY KEY,
  email        TEXT,
  first_name   TEXT,
  last_name    TEXT,
  -- address fields that would normally be in a separate table:
  address_line TEXT,
  city         TEXT,
  country      TEXT
);
```

> [!warning]
> Denormalization increases the risk of **data anomalies** (update anomalies: changing a product name must be propagated everywhere it was duplicated). Use triggers, background jobs, or event-driven updates to keep redundant data in sync.

> [!tip]
> **Materialized views** are a safer alternative to manual denormalization — they are refreshed on demand and the source of truth remains normalized.

---

## 10. Primary Key vs Unique vs Foreign Key

🟢 **Easy**

### Primary Key

- Uniquely identifies each row
- Implicitly creates a unique index
- Cannot be NULL
- Only one per table

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email TEXT NOT NULL
);
```

### Unique Constraint

- Enforces uniqueness on one or more columns
- Allows multiple NULLs (NULLs are not considered equal in SQL); PostgreSQL 15+ can forbid this with `UNIQUE NULLS NOT DISTINCT`
- Multiple unique constraints allowed per table

```sql
CREATE TABLE users (
  id    BIGSERIAL PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,
  phone TEXT UNIQUE  -- nullable, many NULLs allowed
);

-- Composite unique constraint
ALTER TABLE team_members ADD CONSTRAINT uq_team_user UNIQUE (team_id, user_id);
```

### Foreign Key

- Enforces referential integrity between two tables
- The referenced column must be a primary key or unique
- Can be NULL (meaning "no relationship")

```sql
CREATE TABLE orders (
  id      BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  total   NUMERIC(10,2)
);
```

### ON DELETE / ON UPDATE actions

| Action | Behavior |
|---|---|
| `CASCADE` | Delete/update child rows automatically |
| `SET NULL` | Set FK column to NULL |
| `SET DEFAULT` | Set FK column to its default value |
| `RESTRICT` | Prevent deletion if child rows exist (checked immediately) |
| `NO ACTION` | Like RESTRICT but checked at end of transaction (default) |

> [!tip]
> Always index foreign key columns. PostgreSQL does NOT automatically create an index on FK columns (only on the referenced side). Without an index, finding all orders for a user requires a full table scan.
> ```sql
> CREATE INDEX idx_orders_user_id ON orders(user_id);
> ```

---

## 11. NULL Handling

🟡 **Medium**

NULL represents an unknown or missing value. It is **not** the same as zero, empty string, or false. Any comparison with NULL returns NULL (not TRUE or FALSE).

```sql
SELECT 1 = NULL;   -- NULL
SELECT NULL = NULL; -- NULL (not TRUE!)
SELECT NULL IS NULL; -- TRUE
```

### IS NULL / IS NOT NULL

```sql
SELECT * FROM users WHERE deleted_at IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;
```

### COALESCE — return first non-NULL value

```sql
SELECT COALESCE(phone, 'N/A') AS phone FROM users;

-- Multiple fallbacks
SELECT COALESCE(nickname, first_name, 'Anonymous') AS display_name FROM users;

-- Default for calculations
SELECT COALESCE(discount, 0) * price AS discounted_price FROM products;
```

### NULLIF — return NULL if two values are equal

```sql
-- Avoid division by zero
SELECT total / NULLIF(quantity, 0) AS unit_price FROM line_items;

-- Convert empty string to NULL
SELECT NULLIF(description, '') AS description FROM products;
```

### NULL in aggregations

```sql
-- COUNT(*) counts all rows; COUNT(column) ignores NULLs
SELECT COUNT(*), COUNT(phone) FROM users;

-- SUM, AVG, MIN, MAX all ignore NULLs
SELECT AVG(score) FROM results; -- NULL scores are excluded from average
```

### NULL in ORDER BY

```sql
SELECT name FROM users ORDER BY deleted_at ASC NULLS LAST;
SELECT name FROM users ORDER BY deleted_at DESC NULLS FIRST;
```

### NULL trap with IN / NOT IN

```sql
-- This returns NO rows if any value in the subquery is NULL!
SELECT * FROM users WHERE id NOT IN (SELECT user_id FROM banned_users);
-- If banned_users has even one NULL user_id, the result is empty

-- Safe alternative:
SELECT * FROM users u
WHERE NOT EXISTS (
  SELECT 1 FROM banned_users b WHERE b.user_id = u.id
);
```

> [!warning]
> The `NOT IN` NULL trap is a very common interview gotcha. Always use `NOT EXISTS` or filter out NULLs explicitly when using `NOT IN`.

---

## 12. Window Functions

🔴 **High priority**

Window functions perform calculations across a set of rows **related to the current row**, without collapsing rows like GROUP BY does.

```sql
SELECT column, window_function() OVER (
  PARTITION BY partition_column
  ORDER BY order_column
  ROWS/RANGE BETWEEN ... AND ...
) AS result
FROM table;
```

### ROW_NUMBER, RANK, DENSE_RANK

```sql
SELECT
  name,
  department,
  salary,
  ROW_NUMBER()  OVER (PARTITION BY department ORDER BY salary DESC) AS row_num,
  RANK()        OVER (PARTITION BY department ORDER BY salary DESC) AS rank,
  DENSE_RANK()  OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rank
FROM employees;
```

For salaries 100, 100, 90:

| Function | Values |
|---|---|
| ROW_NUMBER | 1, 2, 3 |
| RANK | 1, 1, 3 (gap after tie) |
| DENSE_RANK | 1, 1, 2 (no gap) |

### LAG and LEAD — access adjacent rows

```sql
SELECT
  date,
  revenue,
  LAG(revenue, 1)  OVER (ORDER BY date) AS prev_revenue,
  LEAD(revenue, 1) OVER (ORDER BY date) AS next_revenue,
  revenue - LAG(revenue, 1) OVER (ORDER BY date) AS day_over_day_change
FROM daily_revenue;
```

### FIRST_VALUE, LAST_VALUE, NTH_VALUE

```sql
SELECT
  name,
  department,
  salary,
  FIRST_VALUE(name) OVER (PARTITION BY department ORDER BY salary DESC) AS top_earner
FROM employees;
```

### Running totals and moving averages

```sql
SELECT
  date,
  amount,
  SUM(amount) OVER (ORDER BY date) AS running_total,
  AVG(amount) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS rolling_7day_avg
FROM transactions;
```

### Practical use case: get the latest record per group

```sql
-- Most recent order per user
WITH ranked AS (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn
  FROM orders
)
SELECT * FROM ranked WHERE rn = 1;
```

> [!tip]
> Window functions are one of the most impactful SQL features for analytics. Master `ROW_NUMBER()` for deduplication and `LAG()`/`LEAD()` for time-series comparisons — both appear frequently in interviews.

---

## 13. GROUP BY vs HAVING vs WHERE

🟢 **Easy**

### WHERE — filters rows before grouping

```sql
SELECT department, AVG(salary)
FROM employees
WHERE status = 'active'   -- filters BEFORE grouping
GROUP BY department;
```

### GROUP BY — aggregates rows into groups

```sql
SELECT department, COUNT(*) AS headcount, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

### HAVING — filters groups after aggregation

```sql
SELECT department, COUNT(*) AS headcount
FROM employees
GROUP BY department
HAVING COUNT(*) > 10;   -- filters AFTER grouping
```

### Combined example

```sql
SELECT
  department,
  AVG(salary) AS avg_salary,
  COUNT(*)    AS count
FROM employees
WHERE hire_date >= '2020-01-01'    -- 1. Filter rows
GROUP BY department                 -- 2. Group
HAVING AVG(salary) > 70000         -- 3. Filter groups
ORDER BY avg_salary DESC;           -- 4. Sort
```

### Execution order

`FROM` → `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT/OFFSET`

> [!tip]
> You **cannot** use a SELECT alias in HAVING (because HAVING is evaluated before SELECT). Use the expression again or wrap in a subquery/CTE.
> ```sql
> -- This fails in most databases:
> SELECT department, AVG(salary) AS avg_sal FROM employees GROUP BY department HAVING avg_sal > 70000;
> -- This works (PostgreSQL actually allows aliases in HAVING, but it's not standard):
> SELECT department, AVG(salary) FROM employees GROUP BY department HAVING AVG(salary) > 70000;
> ```

---

## 14. CTEs — WITH Clause and Recursive CTEs

🟡 **Medium**

A CTE (Common Table Expression) defines a named temporary result set within a query, using the `WITH` clause. CTEs improve readability and can be referenced multiple times.

### Basic CTE

```sql
WITH active_users AS (
  SELECT id, name, email
  FROM users
  WHERE deleted_at IS NULL
),
user_order_counts AS (
  SELECT user_id, COUNT(*) AS order_count
  FROM orders
  GROUP BY user_id
)
SELECT u.name, COALESCE(oc.order_count, 0) AS orders
FROM active_users u
LEFT JOIN user_order_counts oc ON u.id = oc.user_id
ORDER BY orders DESC;
```

### CTEs vs subqueries

| | CTE | Subquery |
|---|---|---|
| Readability | Better for complex logic | Inline, harder to follow |
| Reuse in same query | Yes (reference multiple times) | Must repeat |
| Performance | PostgreSQL may/may not inline (depends on version) | Usually inlined |
| Side effects | Can use INSERT/UPDATE/DELETE (writable CTEs) | No |

### Writable CTEs (PostgreSQL)

```sql
WITH deleted AS (
  DELETE FROM sessions
  WHERE expires_at < NOW()
  RETURNING user_id
)
SELECT COUNT(*) AS sessions_cleaned, COUNT(DISTINCT user_id) AS users_affected
FROM deleted;
```

### Recursive CTEs

Used for hierarchical/tree data (org charts, comment threads, categories).

```sql
-- Traverse employee hierarchy
WITH RECURSIVE org_chart AS (
  -- Base case: top-level employees (no manager)
  SELECT id, name, manager_id, 0 AS depth
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  -- Recursive case: employees whose manager is in the previous level
  SELECT e.id, e.name, e.manager_id, oc.depth + 1
  FROM employees e
  INNER JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT id, name, depth
FROM org_chart
ORDER BY depth, name;
```

```sql
-- Find all subcategories of a given category
WITH RECURSIVE subcategories AS (
  SELECT id, name, parent_id
  FROM categories
  WHERE id = $1  -- starting category

  UNION ALL

  SELECT c.id, c.name, c.parent_id
  FROM categories c
  INNER JOIN subcategories s ON c.parent_id = s.id
)
SELECT * FROM subcategories;
```

> [!warning]
> Recursive CTEs need a termination condition or they'll loop forever. PostgreSQL has no built-in recursion depth limit, so ensure your data has no cycles or guard the query: carry a depth counter column and add `WHERE depth < 20`, or use the `CYCLE` clause (PostgreSQL 14+) to detect cycles.

---

## 15. Views vs Materialized Views

🟡 **Medium**

### Views

A view is a **stored query** — it does not store data. Every time you query the view, the underlying query is re-executed.

```sql
CREATE VIEW active_user_summary AS
SELECT u.id, u.name, COUNT(o.id) AS order_count, SUM(o.total) AS lifetime_value
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.deleted_at IS NULL
GROUP BY u.id, u.name;

-- Usage
SELECT * FROM active_user_summary WHERE order_count > 5;
```

Pros: always up-to-date, no storage overhead.
Cons: no performance benefit for complex queries.

### Materialized Views

A materialized view **stores the query result** on disk. It must be explicitly refreshed.

```sql
CREATE MATERIALIZED VIEW monthly_revenue AS
SELECT
  DATE_TRUNC('month', created_at) AS month,
  SUM(total) AS revenue,
  COUNT(*) AS order_count
FROM orders
GROUP BY DATE_TRUNC('month', created_at);

-- Create index on materialized view
CREATE INDEX ON monthly_revenue(month);

-- Refresh (blocks reads by default)
REFRESH MATERIALIZED VIEW monthly_revenue;

-- Refresh without blocking reads (requires a unique index)
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_revenue;
```

### Comparison

| | View | Materialized View |
|---|---|---|
| Data freshness | Always current | Stale until refreshed |
| Query performance | Same as underlying query | Fast (pre-computed) |
| Storage | None | Yes |
| Indexable | No | Yes |
| Use case | Simplify complex queries | Expensive reports, dashboards |

> [!tip]
> For dashboards or reports that can tolerate slight staleness (e.g., refreshed every hour), materialized views are an excellent solution. Schedule `REFRESH MATERIALIZED VIEW CONCURRENTLY` with a cron job or pg_cron.

---

## 16. Stored Procedures vs Functions

🟡 **Medium**

### Functions (PostgreSQL)

Functions return a value (scalar, set, or table). They can be used in SELECT, WHERE, etc.

```sql
CREATE OR REPLACE FUNCTION get_user_order_total(p_user_id INT)
RETURNS NUMERIC AS $$
  SELECT COALESCE(SUM(total), 0)
  FROM orders
  WHERE user_id = p_user_id;
$$ LANGUAGE SQL STABLE;

-- Usage
SELECT name, get_user_order_total(id) AS total FROM users;
```

```sql
-- PL/pgSQL function with logic
CREATE OR REPLACE FUNCTION transfer_funds(from_id INT, to_id INT, amount NUMERIC)
RETURNS VOID AS $$
BEGIN
  UPDATE accounts SET balance = balance - amount WHERE id = from_id;
  UPDATE accounts SET balance = balance + amount WHERE id = to_id;
END;
$$ LANGUAGE plpgsql;
```

### Stored Procedures (PostgreSQL 11+)

Procedures can manage their own transactions (COMMIT/ROLLBACK within the procedure). They cannot be used in SELECT.

```sql
CREATE OR REPLACE PROCEDURE batch_close_accounts(cutoff_date DATE)
LANGUAGE plpgsql AS $$
DECLARE
  batch_size INT := 1000;
  processed  INT := 0;
BEGIN
  LOOP
    UPDATE accounts
    SET status = 'closed'
    WHERE id IN (
      SELECT id FROM accounts
      WHERE last_active < cutoff_date AND status = 'active'
      LIMIT batch_size
    );
    GET DIAGNOSTICS processed = ROW_COUNT;
    EXIT WHEN processed < batch_size;
    COMMIT;  -- commit each batch
  END LOOP;
END;
$$;

CALL batch_close_accounts('2024-01-01');
```

### When to use in a Node.js context

| | Stored Procedure/Function | Application Code |
|---|---|---|
| Complex multi-step logic | Good for batch ops | Usually preferred |
| Reuse across multiple apps | Yes | Requires shared library |
| Testability | Harder | Easier |
| Version control / deploys | Via migrations | With app code |
| Performance (reduce round-trips) | Yes | Multiple queries needed |

> [!warning]
> Stored procedures/functions scatter business logic between the database and application. Most Node.js teams prefer keeping logic in the application and using the DB purely for storage. Reserve DB functions for performance-critical operations or cross-app shared logic.

---

## 17. Triggers

🟡 **Medium**

A trigger is a function that executes automatically **before or after** a DML event (INSERT, UPDATE, DELETE) on a table.

```sql
-- Trigger function
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger to table
CREATE TRIGGER set_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION update_updated_at();
```

### Audit log trigger

```sql
CREATE TABLE audit_log (
  id         BIGSERIAL PRIMARY KEY,
  table_name TEXT,
  operation  TEXT,
  old_data   JSONB,
  new_data   JSONB,
  changed_at TIMESTAMPTZ DEFAULT NOW(),
  changed_by TEXT DEFAULT current_user
);

CREATE OR REPLACE FUNCTION audit_changes()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO audit_log(table_name, operation, old_data, new_data)
  VALUES (TG_TABLE_NAME, TG_OP,
          CASE WHEN TG_OP = 'DELETE' THEN row_to_json(OLD) ELSE NULL END,
          CASE WHEN TG_OP IN ('INSERT','UPDATE') THEN row_to_json(NEW) ELSE NULL END);
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER audit_users
AFTER INSERT OR UPDATE OR DELETE ON users
FOR EACH ROW EXECUTE FUNCTION audit_changes();
```

### Risks and downsides

- **Hidden behavior**: Triggers fire invisibly; debugging is harder
- **Performance overhead**: Every affected row executes the trigger function
- **Cascading effects**: Triggers can fire other triggers
- **Testing complexity**: Hard to test in isolation
- **Migration complexity**: Triggers must be managed alongside schema migrations

> [!warning]
> In modern Node.js applications, prefer handling audit logs and `updated_at` via **application middleware** or **ORM hooks** (TypeORM subscribers, Prisma middleware) rather than DB triggers. Triggers are harder to observe and test.

---

## 18. N+1 Query Problem

🔴 **High priority**

The N+1 problem occurs when you fetch N records, then execute 1 additional query **per record** to fetch related data — resulting in N+1 total queries.

### The problem

```javascript
// BAD: N+1
const users = await db.query('SELECT * FROM users LIMIT 100'); // 1 query

for (const user of users.rows) {
  const orders = await db.query(            // 100 queries!
    'SELECT * FROM orders WHERE user_id = $1',
    [user.id]
  );
  user.orders = orders.rows;
}
// Total: 101 queries
```

### Solution 1: JOIN

```javascript
// GOOD: single query
const result = await db.query(`
  SELECT u.id, u.name, o.id AS order_id, o.total
  FROM users u
  LEFT JOIN orders o ON u.id = o.user_id
  LIMIT 100
`);
```

### Solution 2: Batch/IN query

```javascript
const users = await db.query('SELECT * FROM users LIMIT 100');
const userIds = users.rows.map(u => u.id);

// 2 queries total instead of 101
const orders = await db.query(
  'SELECT * FROM orders WHERE user_id = ANY($1)',
  [userIds]
);

// Group in application code
const ordersByUserId = orders.rows.reduce((acc, o) => {
  (acc[o.user_id] ||= []).push(o);
  return acc;
}, {});
```

### Solution 3: ORM eager loading

```typescript
// TypeORM
const users = await userRepository.find({
  relations: { orders: true },
  take: 100,
});

// Prisma
const users = await prisma.user.findMany({
  include: { orders: true },
  take: 100,
});
```

### DataLoader pattern (for GraphQL)

```javascript
import DataLoader from 'dataloader';

const orderLoader = new DataLoader(async (userIds) => {
  const orders = await db.query(
    'SELECT * FROM orders WHERE user_id = ANY($1)',
    [userIds]
  );
  return userIds.map(id => orders.rows.filter(o => o.user_id === id));
});

// In resolver — batched automatically
const orders = await orderLoader.load(user.id);
```

> [!important]
> N+1 is one of the most common performance issues in production Node.js apps. Always check the number of queries being made with query logging enabled. TypeORM has `logging: true`; Prisma has `log: ['query']`.

---

## 19. Pagination — OFFSET/LIMIT vs Keyset

🔴 **High priority**

### OFFSET/LIMIT (traditional)

```sql
-- Page 3, 20 items per page
SELECT * FROM products
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;
```

**Problems:**
1. **Performance degrades** with large offsets — the DB must read and discard all preceding rows
2. **Data drift**: if rows are inserted/deleted between pages, items can be skipped or duplicated

```sql
-- OFFSET 1000000 scans and discards 1 million rows
SELECT * FROM events ORDER BY created_at DESC LIMIT 20 OFFSET 1000000;
-- Slow even with an index!
```

### Keyset pagination (cursor-based)

```sql
-- First page
SELECT id, title, created_at
FROM products
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Next page: use last row's values as cursor
SELECT id, title, created_at
FROM products
WHERE (created_at, id) < ('2024-03-15 10:00:00', 12345)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

**Advantages:**
- O(log n) with a proper index, regardless of page depth
- No data drift between pages

**Limitations:**
- Cannot jump to arbitrary page numbers
- Requires a stable, unique sort key

### In Node.js API

```typescript
// Encode cursor as base64
function encodeCursor(row: { created_at: Date; id: number }): string {
  return Buffer.from(JSON.stringify({ ca: row.created_at, id: row.id })).toString('base64');
}

function decodeCursor(cursor: string): { ca: string; id: number } {
  return JSON.parse(Buffer.from(cursor, 'base64').toString());
}

async function getProducts(cursor?: string, limit = 20) {
  let whereClause = '';
  const params: unknown[] = [limit];

  if (cursor) {
    const { ca, id } = decodeCursor(cursor);
    params.push(ca, id);
    whereClause = `WHERE (created_at, id) < ($2, $3)`;
  }

  const rows = await db.query(
    `SELECT id, title, created_at FROM products ${whereClause}
     ORDER BY created_at DESC, id DESC LIMIT $1`,
    params
  );

  const nextCursor = rows.length === limit
    ? encodeCursor(rows[rows.length - 1])
    : null;

  return { data: rows, nextCursor };
}
```

> [!tip]
> For most public-facing APIs, keyset pagination is preferred. OFFSET/LIMIT is acceptable for admin panels or reporting tools where deep pagination is rare.

---

## 20. Sharding vs Partitioning

🟡 **Medium**

### Partitioning (within a single database)

Partitioning splits a **large table into smaller physical segments** that are still queried as a single logical table. The database handles routing.

```sql
-- Range partitioning by year
CREATE TABLE orders (
  id         BIGSERIAL,
  user_id    INT,
  created_at TIMESTAMPTZ NOT NULL,
  total      NUMERIC(10,2)
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2023 PARTITION OF orders
  FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');

CREATE TABLE orders_2024 PARTITION OF orders
  FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

-- List partitioning by status
CREATE TABLE orders_active PARTITION OF orders
  FOR VALUES IN ('active', 'pending');
```

**Benefits:**
- Query pruning (only scan relevant partitions)
- Faster archival (drop old partition instead of bulk DELETE)
- Maintenance per partition (VACUUM, index rebuild)

### Sharding (across multiple database instances)

Sharding distributes data **across multiple separate database servers**. Each shard holds a subset of the total data.

```
User IDs 1–1M   → Shard 1 (separate PostgreSQL instance)
User IDs 1M–2M  → Shard 2
User IDs 2M–3M  → Shard 3
```

**Types:**
- **Horizontal sharding** (most common): rows distributed across shards
- **Vertical sharding**: different tables on different servers

**Complexity introduced:**
- Cross-shard queries (JOINs across shards) are very hard
- Distributed transactions require 2-phase commit
- Re-sharding when data grows unevenly is painful
- No referential integrity across shards

> [!warning]
> Sharding is a last resort for scale. Before sharding, exhaust: read replicas, caching, partitioning, query optimization, and hardware upgrades. Most applications never need to shard.

| | Partitioning | Sharding |
|---|---|---|
| Scope | Single DB instance | Multiple DB instances |
| Complexity | Low–Medium | High |
| Cross-partition queries | Transparent | Very hard |
| When to use | Large single tables | Global scale, TB+ of data |

---

## 21. Replication

🟡 **Medium**

Replication copies data from one database server (primary) to one or more others (replicas/standbys).

### Streaming Replication (PostgreSQL default)

The primary sends WAL (Write-Ahead Log) stream to replicas in real time.

- **Synchronous**: primary waits for at least one replica to confirm write before returning success. Zero data loss. Higher latency.
- **Asynchronous**: primary does not wait. Slightly stale replicas (replication lag). Lower latency.

### Read Replicas

```
App Server
  │
  ├── Write queries → Primary (read/write)
  └── Read queries  → Replica 1, Replica 2
```

```javascript
// Connection pool routing in Node.js
const writePool = new Pool({ host: 'primary.db' });
const readPool  = new Pool({ host: 'replica.db' });

// Reads
const users = await readPool.query('SELECT * FROM users');
// Writes
await writePool.query('INSERT INTO users ...', [...]);
```

> [!warning]
> **Replication lag**: replicas may be milliseconds to seconds behind the primary. Never read your own writes from a replica immediately after writing to the primary. Use the primary for reads that must reflect a just-committed write.

### Failover

If the primary fails, a replica can be promoted to primary. This is handled by tools like:
- **Patroni** (most common for PostgreSQL)
- **repmgr**
- **AWS RDS Multi-AZ** (automatic failover)

---

## 22. Connection Pooling

🔴 **High priority**

Database connections are expensive: each PostgreSQL connection is a separate OS process consuming ~5–10 MB. Opening a new connection takes time. **Connection pooling** maintains a pool of reusable connections.

### PgBouncer (external pooler)

PgBouncer sits between the app and PostgreSQL and multiplexes many app connections onto fewer DB connections.

Modes:
- **Session mode**: one DB connection per client session (safe, less efficient)
- **Transaction mode**: DB connection held only during a transaction (most efficient, breaks `LISTEN/NOTIFY`, `SET`, prepared statements)
- **Statement mode**: connection released after each statement (most restrictive)

### pg (node-postgres) built-in pool

```javascript
import { Pool } from 'pg';

const pool = new Pool({
  host: 'localhost',
  database: 'mydb',
  user: 'postgres',
  password: 'secret',
  max: 20,              // max connections in pool
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Always release connections back to the pool
const client = await pool.connect();
try {
  const res = await client.query('SELECT NOW()');
  return res.rows[0];
} finally {
  client.release(); // CRITICAL: always release
}

// Or use pool.query() which handles connect/release automatically
const res = await pool.query('SELECT * FROM users WHERE id = $1', [userId]);
```

### Prisma connection pool

```javascript
// In DATABASE_URL:
// postgresql://user:pass@localhost/db?connection_limit=10&pool_timeout=30
const prisma = new PrismaClient({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
});
```

### How many connections?

A common formula: `connections = (num_cpu_cores * 2) + num_disk_spindles`

For a 4-core server: ~10 connections. Beyond that, connections queue and wait rather than speeding things up.

> [!warning]
> **Connection leaks** (forgetting to release) will exhaust the pool and hang new requests. Always use try/finally or the pool's auto-release query method.

---

## 23. ORM vs Raw SQL

🟡 **Medium**

### ORMs (TypeORM, Prisma)

**Pros:**
- Type safety (especially with Prisma's generated types)
- Faster development for standard CRUD
- Migration management
- Query builder for dynamic conditions
- Automatic parameterization (prevents SQL injection)

**Cons:**
- Performance overhead for complex queries
- Generated SQL can be inefficient (over-fetching, N+1)
- Learning curve; abstraction can hide what's actually happening
- Complex queries are awkward to express

### TypeORM example

```typescript
// Repository pattern
const users = await userRepository.find({
  where: { isActive: true },
  relations: { orders: true },
  order: { createdAt: 'DESC' },
  take: 20,
});

// Query builder for complex queries
const result = await dataSource
  .createQueryBuilder('user', 'u')
  .leftJoinAndSelect('u.orders', 'o', 'o.status = :status', { status: 'completed' })
  .where('u.createdAt > :date', { date: '2024-01-01' })
  .groupBy('u.id')
  .having('COUNT(o.id) > :min', { min: 5 })
  .orderBy('COUNT(o.id)', 'DESC')
  .getRawAndEntities();

// Raw SQL escape hatch
const result = await dataSource.query(
  `SELECT u.id, COUNT(o.id) as order_count
   FROM users u LEFT JOIN orders o ON u.id = o.user_id
   GROUP BY u.id HAVING COUNT(o.id) > $1`,
  [5]
);
```

### Prisma example

```typescript
// Prisma is very type-safe
const users = await prisma.user.findMany({
  where: { isActive: true },
  include: { orders: { where: { status: 'completed' } } },
  orderBy: { createdAt: 'desc' },
  take: 20,
});

// Raw SQL when needed
const result = await prisma.$queryRaw<{ id: number; count: bigint }[]>`
  SELECT u.id, COUNT(o.id) as count
  FROM users u LEFT JOIN orders o ON u.id = o.user_id
  GROUP BY u.id
  HAVING COUNT(o.id) > ${5}
`;
```

### Decision guide

| Scenario | Recommendation |
|---|---|
| Standard CRUD | ORM |
| Simple filtering/pagination | ORM |
| Complex reporting/analytics | Raw SQL or query builder |
| Performance-critical path | Raw SQL + EXPLAIN ANALYZE |
| Dynamic query building | Query builder (TypeORM) or `$queryRaw` |
| Full-text search, JSONB ops | Raw SQL (ORM support is limited) |

> [!tip]
> The best approach is **pragmatic**: use the ORM for 80% of queries, and reach for raw SQL when the ORM generates something inefficient or when you need database-specific features.

---

## 24. PostgreSQL-Specific Features

🟡 **Medium**

### JSONB

`JSONB` stores JSON as a binary format, is indexed, and supports efficient querying. Prefer `JSONB` over `JSON` (which stores plain text).

```sql
-- Store semi-structured data
CREATE TABLE products (
  id       SERIAL PRIMARY KEY,
  name     TEXT,
  metadata JSONB
);

INSERT INTO products(name, metadata) VALUES
  ('Laptop', '{"brand": "Dell", "specs": {"ram": 16, "storage": 512}}');

-- Query JSONB
SELECT name, metadata->>'brand' AS brand              -- text result
FROM products;

SELECT name, metadata->'specs'->>'ram' AS ram_gb      -- nested
FROM products;

SELECT name FROM products
WHERE metadata @> '{"brand": "Dell"}';               -- containment operator

-- Index for containment queries
CREATE INDEX idx_products_metadata ON products USING GIN(metadata);

-- Index specific key for equality
CREATE INDEX idx_products_brand ON products((metadata->>'brand'));

-- Update a key
UPDATE products SET metadata = metadata || '{"color": "black"}' WHERE id = 1;

-- Remove a key
UPDATE products SET metadata = metadata - 'color' WHERE id = 1;
```

### Arrays

```sql
CREATE TABLE posts (
  id   SERIAL PRIMARY KEY,
  tags TEXT[]
);

INSERT INTO posts(tags) VALUES (ARRAY['sql', 'postgres', 'backend']);

-- Array operators
SELECT * FROM posts WHERE 'sql' = ANY(tags);          -- contains element
SELECT * FROM posts WHERE tags @> ARRAY['sql', 'postgres'];  -- contains all
SELECT * FROM posts WHERE tags && ARRAY['sql', 'redis'];     -- overlaps

-- GIN index for arrays
CREATE INDEX idx_posts_tags ON posts USING GIN(tags);
```

### pg_trgm — fuzzy/trigram search

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- GIN index for trigram similarity
CREATE INDEX idx_users_name_trgm ON users USING GIN(name gin_trgm_ops);

-- Find similar names (typo-tolerant)
SELECT name, similarity(name, 'Jonh Doe') AS sim
FROM users
WHERE name % 'Jonh Doe'   -- similarity threshold (default 0.3)
ORDER BY sim DESC;

-- LIKE/ILIKE acceleration with trigrams
SELECT * FROM products WHERE name ILIKE '%laptop%';
-- This uses the trigram index automatically!
```

### Other notable features

```sql
-- UUID generation
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
SELECT uuid_generate_v4();
-- Or in PostgreSQL 13+:
SELECT gen_random_uuid();

-- Upsert (INSERT ... ON CONFLICT)
INSERT INTO users(email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT (email)
DO UPDATE SET name = EXCLUDED.name, updated_at = NOW();

-- RETURNING clause
INSERT INTO orders(user_id, total)
VALUES ($1, $2)
RETURNING id, created_at;

-- COPY for bulk loading (much faster than multi-row INSERT)
COPY products(name, price) FROM '/tmp/products.csv' CSV HEADER;
```

---

## 25. Query Optimization Strategies

🔴 **High priority**

### 1. Use indexes appropriately

```sql
-- Check missing indexes
SELECT schemaname, tablename, attname, n_distinct, correlation
FROM pg_stats
WHERE tablename = 'orders';
```

### 2. Avoid functions on indexed columns in WHERE

```sql
-- BAD: index on created_at not used
WHERE DATE(created_at) = '2024-03-01'

-- GOOD: index on created_at is used
WHERE created_at >= '2024-03-01' AND created_at < '2024-03-02'
```

### 3. Use covering indexes

```sql
-- Query only needs id and email; index covers both
CREATE INDEX idx_users_covering ON users(status, email) INCLUDE (id);
```

### 4. Avoid SELECT *

```sql
-- BAD: fetches all columns, including large TEXT/JSONB
SELECT * FROM articles;

-- GOOD: only what you need
SELECT id, title, created_at FROM articles;
```

### 5. Analyze slow queries

```sql
-- Find slow queries (requires pg_stat_statements extension)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

### 6. Update table statistics

```sql
ANALYZE orders;          -- update statistics for query planner
VACUUM ANALYZE orders;   -- reclaim dead tuples + update statistics
```

### 7. Avoid N+1 (see topic 18)

### 8. Use LIMIT early when possible

```sql
-- Push LIMIT into subquery
SELECT u.name
FROM users u
WHERE u.id IN (
  SELECT user_id FROM orders ORDER BY created_at DESC LIMIT 100
);
```

### 9. Batch large writes

```sql
-- Instead of 10,000 individual INSERTs:
INSERT INTO events (user_id, type, created_at)
SELECT * FROM UNNEST($1::int[], $2::text[], $3::timestamptz[])
  AS t(user_id, type, created_at);
```

### 10. Partition large tables (see topic 20)

> [!tip]
> **Profile first, optimize second.** Use `pg_stat_statements` to identify the actual slow queries before making any changes. Premature optimization based on assumptions is a common mistake.

---

## 26. UNION vs UNION ALL

🟢 **Easy**

Both combine result sets from two or more SELECT statements. Columns must match in number and compatible types.

### UNION

Removes duplicate rows (performs a sort/hash to detect duplicates). Slower.

```sql
SELECT email FROM newsletter_subscribers
UNION
SELECT email FROM app_users;
-- Returns distinct emails from both sets
```

### UNION ALL

Keeps all rows including duplicates. Faster because no deduplication step.

```sql
SELECT 'newsletter' AS source, email FROM newsletter_subscribers
UNION ALL
SELECT 'app' AS source, email FROM app_users;
-- Returns every row from both tables; same email may appear twice
```

### When to use which

- Use `UNION ALL` by default — it's faster
- Use `UNION` only when you explicitly need deduplication
- If deduplicating, consider whether `DISTINCT` in a single query or `EXCEPT` might be cleaner

```sql
-- Find emails in subscribers but NOT in unsubscribed
SELECT email FROM subscribers
EXCEPT
SELECT email FROM unsubscribed;
```

> [!tip]
> `INTERSECT` returns only rows that appear in **both** result sets. `EXCEPT` returns rows from the first set that do not appear in the second — both are rarely needed but good to know.

---

## 27. EXISTS vs IN vs JOIN

🟡 **Medium**

All three can express "find rows where a related row exists," but they have different performance characteristics and NULL behavior.

### IN

```sql
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders WHERE total > 100);
```

- Simple to read
- **NULL trap with NOT IN** (see topic 11)
- Slow when the subquery returns many rows (PostgreSQL builds an in-memory hash)

### EXISTS

```sql
SELECT * FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.user_id = u.id AND o.total > 100
);
```

- Short-circuits as soon as one matching row is found
- No NULL trap
- Generally preferred for correlated subqueries

### JOIN

```sql
SELECT DISTINCT u.*
FROM users u
INNER JOIN orders o ON u.id = o.user_id AND o.total > 100;
```

- Can return duplicate rows if not using DISTINCT or GROUP BY
- Best when you also need columns from the joined table
- Modern query planners often rewrite IN/EXISTS as joins anyway

### Performance comparison

In modern PostgreSQL (12+), the planner is smart enough to produce similar plans for all three in many cases. The practical differences:

| | IN | EXISTS | JOIN |
|---|---|---|---|
| NULL safety (NOT) | Dangerous | Safe | Safe |
| Short-circuit | No | Yes | No |
| Need joined columns | No | No | Yes |
| Large subquery | Hash in memory | Efficient | Usually efficient |

> [!tip]
> Prefer **EXISTS** for existence checks (especially NOT EXISTS). Prefer **JOIN** when you need data from the related table. **IN** is fine for small static lists: `WHERE status IN ('active', 'pending')`.

---

## 28. Aggregate Functions

🟢 **Easy**

Aggregate functions compute a single result from a set of rows.

```sql
SELECT
  COUNT(*)              AS total_rows,
  COUNT(phone)          AS rows_with_phone,   -- NULLs excluded
  COUNT(DISTINCT city)  AS distinct_cities,
  SUM(total)            AS revenue,
  AVG(total)            AS avg_order,
  MIN(total)            AS min_order,
  MAX(total)            AS max_order,
  STDDEV(total)         AS stddev,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY total) AS median
FROM orders;
```

### Conditional aggregation

```sql
SELECT
  COUNT(*) AS total_orders,
  COUNT(*) FILTER (WHERE status = 'completed') AS completed,
  COUNT(*) FILTER (WHERE status = 'cancelled') AS cancelled,
  SUM(total) FILTER (WHERE created_at >= NOW() - INTERVAL '30 days') AS last_30_days_revenue
FROM orders;
```

### STRING_AGG — aggregate into a string

```sql
SELECT user_id, STRING_AGG(product_name, ', ' ORDER BY product_name) AS products
FROM order_items
GROUP BY user_id;
```

### ARRAY_AGG — aggregate into an array

```sql
SELECT user_id, ARRAY_AGG(DISTINCT tag) AS tags
FROM user_interests
GROUP BY user_id;
```

### JSON aggregation

```sql
SELECT
  u.id,
  JSON_AGG(JSON_BUILD_OBJECT('id', o.id, 'total', o.total) ORDER BY o.created_at) AS orders
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id;
```

---

## 29. String and Date Functions

🟢 **Easy**

### String functions

```sql
-- Case
SELECT UPPER('hello'), LOWER('WORLD'), INITCAP('john doe');
-- 'HELLO', 'world', 'John Doe'

-- Length and trimming
SELECT LENGTH('  hello  '), TRIM('  hello  '), LTRIM('  hi'), RTRIM('hi  ');

-- Concatenation
SELECT 'Hello' || ' ' || 'World';
SELECT CONCAT('Hello', ' ', 'World');
SELECT CONCAT_WS(', ', first_name, last_name);  -- separator, skips NULLs

-- Substring and position
SELECT SUBSTRING('hello world', 7, 5);  -- 'world'
SELECT POSITION('world' IN 'hello world');  -- 7
SELECT LEFT('hello', 3), RIGHT('hello', 3);  -- 'hel', 'llo'

-- Replace and regex
SELECT REPLACE('hello world', 'world', 'postgres');
SELECT REGEXP_REPLACE(phone, '[^0-9]', '', 'g');  -- strip non-digits

-- Split
SELECT SPLIT_PART('a,b,c', ',', 2);  -- 'b'

-- Padding
SELECT LPAD('42', 5, '0');  -- '00042'
SELECT RPAD('sql', 6, '.');  -- 'sql...'

-- Similarity (with pg_trgm)
SELECT similarity('PostgreSQL', 'Postgress');
```

### Date/time functions

```sql
-- Current time
SELECT NOW(), CURRENT_TIMESTAMP, CURRENT_DATE, CURRENT_TIME;

-- Date arithmetic
SELECT NOW() + INTERVAL '7 days';
SELECT NOW() - INTERVAL '1 month';
SELECT AGE('2000-01-01');  -- age from date to now
SELECT AGE(NOW(), '2000-01-01');  -- age between two dates

-- Truncation and extraction
SELECT DATE_TRUNC('month', NOW());    -- first of current month
SELECT DATE_TRUNC('hour', NOW());     -- start of current hour
SELECT EXTRACT(YEAR FROM NOW());      -- 2026
SELECT EXTRACT(DOW FROM NOW());       -- day of week (0=Sunday)
SELECT EXTRACT(EPOCH FROM NOW());     -- Unix timestamp

-- Formatting
SELECT TO_CHAR(NOW(), 'YYYY-MM-DD HH24:MI:SS');
SELECT TO_DATE('2024-03-15', 'YYYY-MM-DD');
SELECT TO_TIMESTAMP(1710499200);

-- Time zones
SELECT NOW() AT TIME ZONE 'America/New_York';
SELECT TIMESTAMPTZ '2024-03-15 12:00:00+00' AT TIME ZONE 'Asia/Tokyo';
```

> [!tip]
> Always store timestamps as `TIMESTAMPTZ` (timestamp with time zone), not `TIMESTAMP`. `TIMESTAMPTZ` stores in UTC and converts to the session time zone on display. This avoids DST and time zone confusion in distributed systems.

---

## 30. Database Migrations Best Practices

🔴 **High priority**

### Core principles

1. **Migrations are version-controlled code** — treat them the same as application code
2. **Each migration does one logical change**
3. **Migrations must be reversible** (have a down/rollback step) when possible
4. **Never modify an existing migration** that has been applied to production — create a new one

### Tools for Node.js

- **TypeORM**: `typeorm migration:generate`, `migration:run`, `migration:revert`
- **Prisma**: `prisma migrate dev`, `prisma migrate deploy`
- **db-migrate**, **Flyway**, **Liquibase** (database-agnostic)
- **node-pg-migrate**

### TypeORM migration example

```typescript
import { MigrationInterface, QueryRunner, Table } from 'typeorm';

export class CreateOrdersTable1710000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.createTable(new Table({
      name: 'orders',
      columns: [
        { name: 'id', type: 'bigserial', isPrimary: true },
        { name: 'user_id', type: 'bigint', isNullable: false },
        { name: 'total', type: 'numeric', precision: 10, scale: 2 },
        { name: 'status', type: 'varchar', length: '50', default: "'pending'" },
        { name: 'created_at', type: 'timestamptz', default: 'NOW()' },
      ],
    }));

    await queryRunner.createIndex('orders', {
      name: 'idx_orders_user_id',
      columnNames: ['user_id'],
    });
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.dropTable('orders');
  }
}
```

### Zero-downtime migration patterns

Adding a column is safe. Dropping or renaming columns/tables requires a **multi-step migration** to avoid breaking the running application.

```sql
-- Step 1: Add new column (backward compatible)
ALTER TABLE users ADD COLUMN username TEXT;

-- Step 2: Deploy application code that writes to BOTH old and new columns

-- Step 3: Backfill data
UPDATE users SET username = LOWER(REPLACE(name, ' ', '_')) WHERE username IS NULL;

-- Step 4: Add NOT NULL constraint + deploy code that only uses new column
ALTER TABLE users ALTER COLUMN username SET NOT NULL;

-- Step 5: Drop old column in a separate migration (after confirming nothing uses it)
ALTER TABLE users DROP COLUMN name;
```

### Adding an index without locking

```sql
-- Regular CREATE INDEX locks writes on the table
CREATE INDEX idx_users_email ON users(email);

-- CONCURRENTLY builds the index without blocking writes (takes longer)
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
```

### Common mistakes

- **Renaming a column directly** — breaks the running app before deploy
- **Adding NOT NULL without a default** — fails if existing rows have NULLs
- **Running heavy operations in a transaction** — `ALTER TABLE`, `CREATE INDEX CONCURRENTLY` cannot run inside a transaction
- **Skipping rollback plans** — always have a path back

> [!important]
> In CI/CD, run migrations as a separate step **before** deploying new application code. This way the DB schema is compatible with both old and new code during the rollout window.

---

## Quick Reference

### Complexity / priority summary

| Topic | Difficulty |
|---|---|
| JOINs | 🔴 High priority |
| Transactions / ACID | 🔴 High priority |
| Isolation Levels | 🔴 High priority |
| Indexes | 🔴 High priority |
| Window Functions | 🔴 High priority |
| N+1 Problem | 🔴 High priority |
| Pagination | 🔴 High priority |
| Query Optimization | 🔴 High priority |
| Migrations | 🔴 High priority |
| EXPLAIN ANALYZE | 🟡 Medium |
| Subqueries vs JOINs | 🟡 Medium |
| Normalization | 🟡 Medium |
| CTEs | 🟡 Medium |
| Views vs Materialized Views | 🟡 Medium |
| Deadlocks | 🟡 Medium |
| NULL handling | 🟡 Medium |
| ORM vs raw SQL | 🟡 Medium |
| Denormalization | 🟡 Medium |
| Sharding vs Partitioning | 🟡 Medium |
| Replication | 🟡 Medium |
| Connection Pooling | 🔴 High priority |
| EXISTS vs IN vs JOIN | 🟡 Medium |
| Stored Procedures vs Functions | 🟡 Medium |
| Triggers | 🟡 Medium |
| PostgreSQL Features (JSONB) | 🟡 Medium |
| UNION vs UNION ALL | 🟢 Easy |
| GROUP BY / HAVING / WHERE | 🟢 Easy |
| Aggregate Functions | 🟢 Easy |
| String & Date Functions | 🟢 Easy |
| Primary / Unique / Foreign Key | 🟢 Easy |
