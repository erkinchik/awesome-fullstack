> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 System Design]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# SQL Practice & Frontend System Design

> [!info] About this file
> A hands-on guide combining SQL interview challenges and frontend system design. SQL section includes realistic schemas, challenges, and solutions with complexity analysis. System design section provides a structured framework and worked examples.

---

## Table of Contents

### SQL Practice

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Query 1 — Aggregation 🟢\|Query 1 — Aggregation]] | 🟢 Easy |
| 2 | [[#Query 2 — Sorting and Pagination 🟡\|Query 2 — Sorting and Pagination]] | 🟡 Medium |
| 3 | [[#Query 3 — Aggregation with JOINs 🟡\|Query 3 — Aggregation with JOINs]] | 🟡 Medium |
| 4 | [[#Query 4 — Window Functions 🔴\|Query 4 — Window Functions]] | 🔴 Hard |

### Frontend System Design

| Topic | |
|-------|--|
| [[#How to Answer Frontend System Design Questions]] | |
| [[#Example 1 — Design a URL Shortener Frontend]] | |
| [[#Example 2 — Design an Infinite Scroll Feed]] | |
| [[#Example 3 — Design a Real-Time Chat UI]] | |
| [[#Resources]] | |

---

# SQL Practice

> [!tip] Before You Write a Single Query
> In SQL interviews, the same mental habits from coding interviews apply:
> - **Clarify the schema** — ask about NULL constraints, data types, whether `customer_id` is always present
> - **Narrate your approach** — "First I'll filter, then group, then apply HAVING to filter aggregates"
> - **Know your complexity** — indexes, full table scans, the cost of JOINs
> - **Handle NULLs explicitly** — `NULL` propagates in arithmetic; `SUM(NULL)` returns NULL, not 0

---

## Query 1 — Aggregation 🟢

### Schema

```sql
CREATE TABLE orders (
    id          SERIAL PRIMARY KEY,
    customer_id INT            NOT NULL,
    amount      DECIMAL(10, 2) NOT NULL,
    status      VARCHAR(20)    NOT NULL,  -- 'completed', 'pending', 'cancelled'
    created_at  TIMESTAMP      NOT NULL DEFAULT NOW()
);

-- Sample data
INSERT INTO orders (customer_id, amount, status) VALUES
(1, 150.00, 'completed'),
(1,  75.50, 'completed'),
(1,  20.00, 'cancelled'),
(2, 200.00, 'completed'),
(3,  50.00, 'pending'),
(2,  80.00, 'completed');
```

### Challenge

> "Find the total revenue per customer, but only count **completed** orders. Show customers with more than one completed order. Sort by total revenue descending."

### Solution

```sql
-- Step-by-step thought process:
-- 1. Filter to only 'completed' orders (WHERE)
-- 2. Group by customer (GROUP BY)
-- 3. Sum the amounts per group (SUM aggregate)
-- 4. Filter groups with > 1 order (HAVING)
-- 5. Sort by total revenue (ORDER BY ... DESC)

SELECT
    customer_id,
    COUNT(*)            AS order_count,
    SUM(amount)         AS total_revenue,
    AVG(amount)         AS avg_order_value,
    MIN(created_at)     AS first_order_date,
    MAX(created_at)     AS last_order_date
FROM
    orders
WHERE
    status = 'completed'              -- filter BEFORE grouping (WHERE is faster than HAVING here)
GROUP BY
    customer_id
HAVING
    COUNT(*) > 1                      -- filter AFTER grouping (on aggregate result)
ORDER BY
    total_revenue DESC;
```

**Expected output:**

| customer_id | order_count | total_revenue | avg_order_value |
|-------------|-------------|---------------|-----------------|
| 1           | 2           | 225.50        | 112.75          |
| 2           | 2           | 280.00        | 140.00          |

> [!tip] WHERE vs HAVING
> `WHERE` filters rows **before** grouping — it can use indexes and is evaluated early. `HAVING` filters **after** grouping — it operates on aggregate values like `SUM()` or `COUNT()`. Never use `HAVING` where `WHERE` would work: `HAVING status = 'completed'` forces a full scan and group before filtering.

**Complexity note:**
- Without an index on `status`: full table scan O(n)
- With an index on `(status, customer_id)`: index range scan — significantly faster
- Always mention: `CREATE INDEX idx_orders_status_customer ON orders(status, customer_id);`

**Follow-up questions:**
- "How would you also include customers with zero completed orders?" (LEFT JOIN with a customers table)
- "What if `amount` can be NULL? What does `SUM(NULL)` return? How would you handle it?"
- "How would you add a column showing what percentage of each customer's orders were completed?"

---

## Query 2 — Sorting and Pagination 🟡

### Schema

```sql
CREATE TABLE products (
    id          SERIAL PRIMARY KEY,
    name        VARCHAR(255)   NOT NULL,
    category    VARCHAR(100),
    price       DECIMAL(10, 2) NOT NULL,
    stock       INT            NOT NULL DEFAULT 0,
    created_at  TIMESTAMP      NOT NULL DEFAULT NOW()
);

-- Index for the pagination query
CREATE INDEX idx_products_price ON products(price DESC);
```

### Challenge

> "Return page 3 of products sorted by price descending, with 10 items per page. Also show an alternative using keyset (cursor) pagination and explain when you'd use each."

### Solution — OFFSET Pagination

```sql
-- OFFSET pagination: the classic approach
-- Page number is 1-indexed in this example.
-- Formula: OFFSET = (page_number - 1) * page_size

SELECT
    id,
    name,
    category,
    price,
    stock
FROM
    products
ORDER BY
    price DESC,
    id DESC          -- secondary sort on a unique column for stable ordering
                     -- without this, items with equal price can appear on multiple pages
LIMIT  10            -- page_size
OFFSET 20;           -- (3 - 1) * 10 = 20
```

> [!warning] The OFFSET Problem
> `OFFSET 20` does NOT mean "skip 20 rows cheaply." The database still reads and discards rows 1-20. At `OFFSET 1000000` the query reads 1,000,010 rows and throws away the first million. This becomes unacceptably slow on large tables. Use keyset pagination for anything beyond a few hundred pages.

### Solution — Keyset (Cursor) Pagination

```sql
-- Keyset pagination: instead of "skip N rows", use a WHERE clause
-- that starts AFTER the last item from the previous page.
-- The client sends back the (price, id) of the last item it received.

-- Page 1 (no cursor):
SELECT id, name, price
FROM products
ORDER BY price DESC, id DESC
LIMIT 10;
-- → last item on page 1: { price: 89.99, id: 42 }

-- Page 2 (cursor = {price: 89.99, id: 42}):
SELECT id, name, price
FROM products
WHERE
    (price, id) < (89.99, 42)   -- "everything after the cursor"
    -- This works because of the composite sort order:
    -- either price < 89.99, OR (price = 89.99 AND id < 42)
ORDER BY price DESC, id DESC
LIMIT 10;

-- More explicit equivalent (works in all databases including MySQL 5.x):
SELECT id, name, price
FROM products
WHERE
    price < 89.99
    OR (price = 89.99 AND id < 42)
ORDER BY price DESC, id DESC
LIMIT 10;
```

### Side-by-side comparison

| | OFFSET | Keyset |
|---|--------|--------|
| Implementation | Simple | Requires cursor state on client |
| Performance at page N | O(N × page_size) | O(log n) with index |
| Supports jumping to page | Yes (`OFFSET = page * size`) | No (must page sequentially) |
| Handles new inserts | Items can shift between pages | Stable — cursor anchors position |
| Use when | Admin tables, small datasets, user jumps to page | Infinite scroll, feeds, large tables |

> [!tip] Key Insight for the Interview
> The secondary sort on `id` (or any unique column) is not optional — it makes pagination **stable**. Without it, if two products have the same price, their relative order can differ between pages as the query planner chooses, causing items to appear twice or not at all.

**Follow-up questions:**
- "How would you implement a 'next page' button vs. infinite scroll? Which pagination suits each?"
- "Your products table has 50 million rows. A user wants to jump to page 5000. What do you do?"
- "How would you expose this pagination via a REST API? What would the response look like?"

---

## Query 3 — Aggregation with JOINs 🟡

### Schema

```sql
CREATE TABLE departments (
    id   SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    id            SERIAL PRIMARY KEY,
    name          VARCHAR(100)   NOT NULL,
    department_id INT            REFERENCES departments(id),
    salary        DECIMAL(10, 2) NOT NULL,
    hire_date     DATE           NOT NULL
);

-- Sample data
INSERT INTO departments VALUES (1, 'Engineering'), (2, 'Marketing'), (3, 'HR');
INSERT INTO employees (name, department_id, salary, hire_date) VALUES
('Alice',   1, 90000, '2021-03-01'),
('Bob',     1, 85000, '2020-06-15'),
('Charlie', 1, 70000, '2022-01-10'),
('Diana',   2, 45000, '2021-08-20'),
('Eve',     2, 48000, '2022-04-01'),
('Frank',   3, 52000, '2020-11-30');
```

### Challenge

> "Find all departments where the average employee salary is greater than $50,000. Include the department name, number of employees, and average salary. Sort by average salary descending."

### Solution

```sql
-- Approach:
-- 1. JOIN employees to departments to get department names
-- 2. GROUP BY department
-- 3. Compute AVG(salary) per group
-- 4. Use HAVING to filter groups where avg > 50000

SELECT
    d.id                        AS department_id,
    d.name                      AS department_name,
    COUNT(e.id)                 AS employee_count,
    ROUND(AVG(e.salary), 2)     AS avg_salary,
    MIN(e.salary)               AS min_salary,
    MAX(e.salary)               AS max_salary
FROM
    departments d
    INNER JOIN employees e ON e.department_id = d.id
GROUP BY
    d.id, d.name          -- must include all non-aggregate SELECT columns
HAVING
    AVG(e.salary) > 50000 -- cannot use alias 'avg_salary' here in most databases
ORDER BY
    avg_salary DESC;
```

**Expected output:**

| department_name | employee_count | avg_salary | min_salary | max_salary |
|-----------------|----------------|------------|------------|------------|
| Engineering     | 3              | 81666.67   | 70000.00   | 90000.00   |
| HR              | 1              | 52000.00   | 52000.00   | 52000.00   |

> [!tip] Key Insight
> In most SQL databases (PostgreSQL, MySQL, SQL Server), you **cannot** reference a column alias in `HAVING`. You must repeat the aggregate: `HAVING AVG(e.salary) > 50000`. PostgreSQL is an exception and allows alias references in `ORDER BY` but not `HAVING`.

**Extension — also show departments with NO employees:**

```sql
-- Use LEFT JOIN to include departments with no employees
SELECT
    d.id,
    d.name,
    COUNT(e.id)             AS employee_count,  -- COUNT(e.id) = 0 for departments with no employees
    COALESCE(AVG(e.salary), 0) AS avg_salary    -- COALESCE handles NULL for empty departments
FROM
    departments d
    LEFT JOIN employees e ON e.department_id = d.id
GROUP BY
    d.id, d.name
HAVING
    COALESCE(AVG(e.salary), 0) > 50000
    -- Note: Marketing (avg 46500) and departments with no staff will be excluded
ORDER BY
    avg_salary DESC;
```

> [!warning] Common Mistakes
> - Using `COUNT(*)` instead of `COUNT(e.id)` with a LEFT JOIN — `COUNT(*)` counts NULL rows, inflating the count for departments with no employees
> - Forgetting to include `d.id` in `GROUP BY` when using `d.name` — if two departments had the same name, grouping by name alone would merge them

**Follow-up questions:**
- "How would you find the highest-paid employee in each department?" (Window function: `ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC)`)
- "How would you find employees who earn more than the average in their own department?"
- "What is the difference between `INNER JOIN`, `LEFT JOIN`, and `FULL OUTER JOIN`? Give a use case for each."

---

## Query 4 — Window Functions 🔴

### Schema

```sql
CREATE TABLE sales (
    id             SERIAL PRIMARY KEY,
    salesperson_id INT            NOT NULL,
    salesperson    VARCHAR(100)   NOT NULL,
    month          DATE           NOT NULL,  -- stored as first day of month: 2024-01-01
    amount         DECIMAL(10, 2) NOT NULL
);

INSERT INTO sales (salesperson_id, salesperson, month, amount) VALUES
(1, 'Alice',   '2024-01-01', 15000),
(2, 'Bob',     '2024-01-01', 22000),
(3, 'Charlie', '2024-01-01', 22000),
(4, 'Diana',   '2024-01-01', 18000),
(1, 'Alice',   '2024-02-01', 20000),
(2, 'Bob',     '2024-02-01', 17000),
(3, 'Charlie', '2024-02-01', 25000),
(4, 'Diana',   '2024-02-01', 19000);
```

### Challenge

> "Rank salespeople within each month by their sales amount (descending). Show both `ROW_NUMBER` and `RANK` in the same query. Explain the difference between them."

### Solution

```sql
SELECT
    salesperson,
    TO_CHAR(month, 'YYYY-MM')           AS month,
    amount,

    -- ROW_NUMBER: always assigns unique sequential numbers (1,2,3,4...)
    -- even when values are tied — the tie is broken arbitrarily (or by ORDER BY)
    ROW_NUMBER() OVER (
        PARTITION BY month
        ORDER BY amount DESC
    )                                    AS row_number,

    -- RANK: assigns the same rank to ties, then SKIPS ranks
    -- e.g., two rows tied for 1st both get rank 1, next gets rank 3 (not 2)
    RANK() OVER (
        PARTITION BY month
        ORDER BY amount DESC
    )                                    AS rank,

    -- DENSE_RANK: assigns the same rank to ties, does NOT skip ranks
    -- e.g., two rows tied for 1st both get 1, next gets 2
    DENSE_RANK() OVER (
        PARTITION BY month
        ORDER BY amount DESC
    )                                    AS dense_rank,

    -- Running total within the month (bonus)
    SUM(amount) OVER (
        PARTITION BY month
        ORDER BY amount DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    )                                    AS running_total,

    -- Percentage of monthly total (bonus)
    ROUND(
        100.0 * amount / SUM(amount) OVER (PARTITION BY month),
        2
    )                                    AS pct_of_monthly_total

FROM
    sales
ORDER BY
    month,
    amount DESC;
```

**Expected output for January 2024:**

| salesperson | month   | amount | row_number | rank | dense_rank |
|-------------|---------|--------|------------|------|------------|
| Bob         | 2024-01 | 22000  | 1          | 1    | 1          |
| Charlie     | 2024-01 | 22000  | 2          | 1    | 1          |
| Diana       | 2024-01 | 18000  | 3          | 3    | 2          |
| Alice       | 2024-01 | 15000  | 4          | 4    | 3          |

> [!tip] ROW_NUMBER vs RANK vs DENSE_RANK — the key difference
> - `ROW_NUMBER`: deterministic unique order. Use when you need exactly 1 result per partition (e.g., "get the top seller per region").
> - `RANK`: Olympic-style — tied golds both get 1, there is no 2nd place. Use for leaderboards where ties matter.
> - `DENSE_RANK`: no gaps in rankings. Use when you want "the 2nd place tier" to actually mean something.

**Extension — get only the top salesperson per month:**

```sql
-- Use a CTE or subquery with ROW_NUMBER to get the top 1 per month
WITH ranked_sales AS (
    SELECT
        salesperson,
        month,
        amount,
        ROW_NUMBER() OVER (
            PARTITION BY month
            ORDER BY amount DESC, salesperson_id ASC  -- tiebreaker: lower ID wins
        ) AS rn
    FROM sales
)
SELECT salesperson, TO_CHAR(month, 'YYYY-MM') AS month, amount
FROM ranked_sales
WHERE rn = 1
ORDER BY month;
```

**Extension — month-over-month change:**

```sql
SELECT
    salesperson,
    TO_CHAR(month, 'YYYY-MM') AS month,
    amount,
    LAG(amount) OVER (
        PARTITION BY salesperson_id
        ORDER BY month
    )                          AS prev_month_amount,
    amount - LAG(amount) OVER (
        PARTITION BY salesperson_id
        ORDER BY month
    )                          AS month_over_month_change
FROM sales
ORDER BY salesperson, month;
```

> [!warning] Common Mistakes
> - Confusing `PARTITION BY` (like GROUP BY but without collapsing rows) with `GROUP BY` (which collapses rows)
> - Forgetting that window functions run AFTER `WHERE` and `GROUP BY` but BEFORE `ORDER BY` in the logical query order
> - Using `RANK` when you need exactly one winner — use `ROW_NUMBER` with a deterministic tiebreaker

**Follow-up questions:**
- "How would you find the top 3 salespeople per month, including ties?" (`RANK() ... WHERE rank <= 3`)
- "What is the difference between `PARTITION BY` and `GROUP BY`?"
- "When would you use `LAG` and `LEAD`? Give a real-world example."
- "What is the `ROWS BETWEEN` frame clause? What is the default if you omit it?"

---

# Frontend System Design

## How to Answer Frontend System Design Questions

System design interviews at the senior level test your ability to think through a problem end-to-end — not just write code. The goal is to show that you can make reasoned tradeoffs, not that you know the one "right" answer (there isn't one).

### The Framework (use this for every question)

**1. Clarify Requirements (2-3 minutes)**
Never start designing immediately. Ask:
- "How many concurrent users are we designing for?"
- "Is this a new product or migrating an existing one?"
- "What are the most critical user journeys?"
- "Do we need offline support? Mobile?"
- "What are the latency requirements?"

Separate **functional requirements** (what it does) from **non-functional requirements** (how well it does it).

**2. High-Level Components (5 minutes)**
Draw the architecture: client → API → backend → DB. Name the major frontend components. Don't go deep yet — establish the skeleton.

**3. Data Flow (5 minutes)**
Walk through the primary user journey: "User opens the app → the client fetches X → renders Y → user does Z → optimistic update → sync with server."

**4. API Design (5 minutes)**
Define the API contract. REST or GraphQL? What are the endpoints/queries? What does the response shape look like? How do you handle pagination?

**5. Scaling & Performance (5 minutes)**
- Caching: what, where, for how long?
- CDN: what assets live there?
- Code splitting: what is lazy-loaded?
- State management: local vs server vs global?
- Rendering strategy: CSR, SSR, SSG, ISR?

**6. Edge Cases & Failure Modes (3 minutes)**
- What happens when the network is slow or offline?
- How do you handle conflicting updates (optimistic UI that fails)?
- How do you handle auth token expiry mid-session?
- What's your error boundary strategy?

> [!tip] The Interviewer's Real Question
> In frontend system design, they are almost always asking: "How would you architect the **client-side** of this system?" Focus on component structure, data fetching strategies, state management, performance, and UX resilience — not database sharding or load balancers (unless asked).

---

## Example 1 — Design a URL Shortener Frontend

### Requirements clarification

- Users can submit a long URL and receive a short code (e.g., `sho.rt/abc123`)
- Clicking a short link redirects to the original
- Users can see a list of their created links and basic click stats
- ~100k DAU, no offline support needed

### Component structure

```
<App>
  ├── <AuthGuard>              ← route-level auth protection
  │     ├── <Dashboard>
  │     │     ├── <ShortenForm>      ← URL input + submit
  │     │     ├── <LinkList>         ← paginated list of user's links
  │     │     │     └── <LinkRow>    ← individual link + copy button + stats
  │     │     └── <StatsPanel>       ← aggregate stats (total clicks, top links)
  └── <RedirectHandler>        ← catches /[code] routes, fetches original URL
```

### API design

```
POST   /api/links
       Body: { url: string, customCode?: string, expiresAt?: string }
       Response: { id, shortCode, shortUrl, originalUrl, createdAt }

GET    /api/links?page=1&limit=20
       Response: { data: Link[], nextCursor: string, total: number }

DELETE /api/links/:id

GET    /api/links/:id/stats
       Response: { totalClicks, clicksByDay: [{date, count}], topReferrers }

GET    /r/:code                ← redirect endpoint (server-side, not React)
       Response: 301 redirect to originalUrl
```

### Data flow

```
ShortenForm submits
  → POST /api/links
  → on success: optimistically add to LinkList (no re-fetch needed)
  → on failure: show inline error, rollback optimistic update

LinkList mounts
  → GET /api/links (cursor-based pagination)
  → cache response in React Query / SWR
  → "Load more" appends next page to list
```

### Performance considerations

- **Debounce** the URL validation (check if URL is reachable): 400ms debounce
- **Optimistic UI** for link creation — add to list immediately, mark as "saving"
- **Copy-to-clipboard** uses the Clipboard API with fallback
- **Code splitting**: stats charts are lazily loaded (`React.lazy`)
- **CDN**: static assets (JS, CSS, images) served from CDN

> [!warning] Edge Cases to Discuss
> - What if the user submits a URL that returns a non-200 status? Warn but allow.
> - What if two users try to claim the same custom code? The API returns 409 — show "code taken" error.
> - What if a link expires? Show a "this link has expired" page rather than a blank error.

---

## Example 2 — Design an Infinite Scroll Feed

### Requirements clarification

- Social media feed: posts with text, images, likes, comments count
- Infinite scroll (no pagination buttons)
- Near-real-time updates (new posts appear at top)
- ~500k DAU, mobile-first

### Key design decisions

**1. Virtualization — the most important decision**

With infinite scroll, the DOM will accumulate thousands of items. Without virtualization, the browser slows to a crawl.

Use `react-window` or `react-virtual` to render only the visible items + a small buffer:

```jsx
import { FixedSizeList } from "react-window";

function Feed({ posts }) {
  return (
    <FixedSizeList
      height={window.innerHeight}
      itemCount={posts.length}
      itemSize={200}       // each post row height in px
      width="100%"
    >
      {({ index, style }) => (
        <PostCard key={posts[index].id} post={posts[index]} style={style} />
      )}
    </FixedSizeList>
  );
}
```

For variable-height posts (text varies), use `VariableSizeList` or a layout measurement approach (`IntersectionObserver` + `ResizeObserver`).

**2. Data fetching with cursor pagination**

```javascript
// Fetch next page when the sentinel element enters the viewport
const { data, fetchNextPage, hasNextPage, isFetchingNextPage } =
  useInfiniteQuery({
    queryKey: ["feed"],
    queryFn: ({ pageParam = null }) =>
      fetch(`/api/feed?cursor=${pageParam}&limit=20`).then((r) => r.json()),
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
  });
```

**3. New posts at the top — without destroying scroll position**

When new posts arrive (via polling or WebSocket), do NOT prepend them into the list directly — this shifts the user's view. Instead:
1. Buffer new posts in a ref
2. Show a "3 new posts — tap to refresh" banner at the top
3. On click: prepend buffered posts and scroll to top

**4. Real-time updates strategy**

| Approach | Latency | Cost | Use when |
|----------|---------|------|----------|
| Short polling (every 30s) | ~30s | Low | Low activity feed |
| Long polling | ~1s | Medium | Moderate activity |
| Server-Sent Events (SSE) | Near real-time | Medium | Read-heavy, server pushes |
| WebSocket | Real-time | High | Bidirectional (chat, live reactions) |

For a feed: **SSE** is ideal — server pushes new post IDs, client fetches the actual content.

> [!warning] Edge Cases to Discuss
> - **Network lost mid-scroll**: show an offline banner, queue pending likes, sync on reconnect
> - **Posts deleted after fetching**: handle 404 gracefully in PostCard, remove from local cache
> - **Images not loaded yet (layout shift)**: use aspect-ratio containers or skeleton loaders with fixed dimensions

---

## Example 3 — Design a Real-Time Chat UI

### Requirements clarification

- 1-to-1 and group chat (up to 500 members)
- Message history with infinite scroll (reverse — oldest at top, newest at bottom)
- Real-time message delivery with read receipts
- Typing indicators
- File/image uploads
- ~200k DAU

### Architecture overview

```
Client (React)
  ├── WebSocket connection (for real-time: new messages, typing, read receipts)
  └── REST API (for history: paginated message loading, file upload)

State management:
  ├── Socket messages → buffered in a local queue → merged into chat store
  ├── Message history → React Query (keyset pagination, scroll to load older)
  └── Typing/presence → ephemeral state, not persisted
```

### Key implementation details

**WebSocket management:**

```javascript
// Centralized WebSocket hook
function useChat(conversationId) {
  const queryClient = useQueryClient();
  const socketRef = useRef(null);

  useEffect(() => {
    const ws = new WebSocket(`wss://api.example.com/ws?conv=${conversationId}`);
    socketRef.current = ws;

    ws.onmessage = (event) => {
      const message = JSON.parse(event.data);

      switch (message.type) {
        case "NEW_MESSAGE":
          // Add to React Query cache without a re-fetch
          queryClient.setQueryData(["messages", conversationId], (old) => ({
            ...old,
            pages: [
              { ...old.pages[0], messages: [message.payload, ...old.pages[0].messages] },
              ...old.pages.slice(1),
            ],
          }));
          break;

        case "TYPING":
          // Update ephemeral typing state
          setTypingUsers((prev) => ({ ...prev, [message.userId]: Date.now() }));
          break;

        case "READ_RECEIPT":
          // Mark messages as read in cache
          break;
      }
    };

    ws.onclose = () => {
      // Reconnection with exponential backoff
      setTimeout(() => reconnect(), backoffDelay());
    };

    return () => ws.close();
  }, [conversationId]);

  const sendMessage = useCallback((text) => {
    const optimisticMessage = {
      id: `temp-${Date.now()}`,
      text,
      status: "sending",
      createdAt: new Date().toISOString(),
    };

    // Optimistic update — show immediately
    queryClient.setQueryData(["messages", conversationId], addMessageToCache(optimisticMessage));

    socketRef.current?.send(JSON.stringify({ type: "SEND_MESSAGE", text }));
  }, [conversationId]);

  return { sendMessage };
}
```

**Scroll management in reverse-chronological chat:**

The challenge: loading older messages (scrolling up) should not jump the user's position.

```javascript
// Preserve scroll position when prepending older messages
const topAnchorRef = useRef(null);
const prevScrollHeight = useRef(0);

useEffect(() => {
  if (isLoadingOlderMessages) {
    prevScrollHeight.current = scrollContainerRef.current.scrollHeight;
  } else {
    const newScrollHeight = scrollContainerRef.current.scrollHeight;
    const delta = newScrollHeight - prevScrollHeight.current;
    scrollContainerRef.current.scrollTop += delta;
    // User stays at the same visual position despite new content above
  }
}, [isLoadingOlderMessages]);
```

**Typing indicator:**

```javascript
// Send typing event, but debounce to avoid flooding the server
const sendTypingIndicator = useMemo(
  () =>
    debounce(() => {
      socket.send(JSON.stringify({ type: "TYPING", conversationId }));
    }, 500),
  [conversationId]
);

// Auto-clear typing indicator if user hasn't typed in 3s
useEffect(() => {
  const staleAfter = 3000;
  const interval = setInterval(() => {
    const now = Date.now();
    setTypingUsers((prev) =>
      Object.fromEntries(
        Object.entries(prev).filter(([, timestamp]) => now - timestamp < staleAfter)
      )
    );
  }, 1000);
  return () => clearInterval(interval);
}, []);
```

> [!warning] Edge Cases to Discuss
> - **Message send fails**: show a retry button on the optimistic message, mark with an error state
> - **WebSocket disconnects**: queue outgoing messages locally, replay on reconnect; show "reconnecting..." banner
> - **Large file uploads**: use multipart upload to S3 directly (presigned URL), send only the URL via WebSocket
> - **Notification when tab is in background**: use the Notifications API + Page Visibility API

---

## Resources

> [!info] Curated Learning Resources

### System Design (General)
- **System Design 101** — visual explanations of core concepts: https://github.com/ByteByteGoHq/system-design-101
- **The System Design Primer** — comprehensive guide with practice questions: https://github.com/donnemartin/system-design-primer

### Frontend-Specific
- **Frontend Interview Handbook — System Design** — specifically covers frontend system design questions with worked examples: https://www.frontendinterviewhandbook.com/front-end-system-design

### Video
- **Frontend System Design Playlist** — video walkthroughs of common frontend SD questions: https://youtube.com/playlist?list=PLI9W87-Dqn7j_x6QtR6sUjycJR7nQLBqT

---

> [!summary] Quick Reference
>
> **SQL Cheat Sheet**
> | Concept | When to use |
> |---------|-------------|
> | `WHERE` | Filter rows before grouping |
> | `HAVING` | Filter groups after aggregation |
> | `INNER JOIN` | Only rows with matches in both tables |
> | `LEFT JOIN` | All rows from left table, NULLs for unmatched right |
> | `OFFSET` | Simple pagination, small tables, page-jump needed |
> | `Keyset` | Large tables, infinite scroll, stable pagination |
> | `ROW_NUMBER()` | Unique rank, break ties arbitrarily |
> | `RANK()` | Tied ranks skip numbers (1,1,3) |
> | `DENSE_RANK()` | Tied ranks don't skip (1,1,2) |
>
> **System Design Checklist**
> - [ ] Clarify functional + non-functional requirements
> - [ ] Define component tree / high-level architecture
> - [ ] Walk through primary data flow
> - [ ] Define API contract (shape, pagination, error handling)
> - [ ] Discuss caching, CDN, code splitting
> - [ ] Discuss rendering strategy (CSR/SSR/SSG)
> - [ ] Discuss edge cases: offline, errors, race conditions, auth expiry
