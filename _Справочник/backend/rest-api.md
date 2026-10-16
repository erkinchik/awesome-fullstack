> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 API]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# REST API & Web Protocols — Interview Prep

> [!important]
> This file covers REST API design (7 topics) and Web Protocols (10 topics). These questions appear frequently at mid-to-senior backend interviews.

---

## Table of Contents

### REST API

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#REST Principles]] | 🟡 Medium |
| 2 | [[#HTTP Methods]] | 🟢 Easy |
| 3 | [[#HTTP Status Codes]] | 🟢 Easy |
| 4 | [[#REST API Versioning Strategies]] | 🟡 Medium |
| 5 | [[#API Design Best Practices]] | 🟡 Medium |
| 6 | [[#REST vs GraphQL vs gRPC]] | 🔴 High priority |
| 7 | [[#Idempotency]] | 🔴 High priority |

### Web Protocols

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#HTTP/1.1 vs HTTP/2 vs HTTP/3]] | 🔴 High priority |
| 2 | [[#WebSockets]] | 🟡 Medium |
| 3 | [[#TCP vs UDP]] | 🟡 Medium |
| 4 | [[#DNS Resolution Process]] | 🟢 Easy |
| 5 | [[#HTTPS and TLS Handshake]] | 🔴 High priority |
| 6 | [[#CDN]] | 🟡 Medium |
| 7 | [[#Load Balancing Strategies]] | 🟡 Medium |
| 8 | [[#Caching Headers]] | 🔴 High priority |
| 9 | [[#Cookies vs Session vs localStorage]] | 🟡 Medium |
| 10 | [[#CORS Preflight Request Flow]] | 🔴 High priority |

---

## REST API

---

## REST Principles
🟡 Medium

**The question:** What are the core principles of REST?

REST (Representational State Transfer) is an architectural style defined by six constraints:

1. **Statelessness** — Each request from client to server must contain all information needed to understand the request. The server stores no client session state between requests. This enables horizontal scaling: any server can handle any request.

2. **Uniform Interface** — A consistent interface decouples client from server. This includes:
   - Resource identification via URIs (`/users/42`)
   - Manipulation through representations (JSON, XML)
   - Self-descriptive messages (Content-Type headers)
   - HATEOAS (see below)

3. **Resource-Based** — Everything is a resource with a unique URI. You operate on resources, not on remote procedures. Instead of `/getUser?id=42`, you do `GET /users/42`.

4. **HATEOAS** (Hypermedia As The Engine Of Application State) — Responses include links to related actions, allowing clients to navigate the API dynamically without prior knowledge.

```json
{
  "id": 42,
  "name": "Ilia",
  "_links": {
    "self": { "href": "/users/42" },
    "orders": { "href": "/users/42/orders" }
  }
}
```

5. **Client-Server separation** — UI/client concerns are separated from data storage concerns.

6. **Layered System** — Client doesn't need to know if it's talking directly to the server or through a proxy, load balancer, or cache.

7. **Code on Demand** (optional) — Server can send executable code (e.g., JavaScript) to clients.

> [!tip]
> Interviewers often ask specifically about statelessness and HATEOAS. Statelessness is the most important for scalability. HATEOAS is often discussed but rarely fully implemented in practice — it's fine to say so.

---

## HTTP Methods
🟢 Easy

**The question:** Explain the HTTP methods and their semantics.

| Method | Purpose | Body | Idempotent | Safe |
|--------|---------|------|-----------|------|
| GET | Retrieve resource | No | Yes | Yes |
| POST | Create resource / trigger action | Yes | No | No |
| PUT | Replace entire resource | Yes | Yes | No |
| PATCH | Partial update | Yes | No* | No |
| DELETE | Remove resource | Optional | Yes | No |
| HEAD | Like GET but no body (check existence/headers) | No | Yes | Yes |
| OPTIONS | Describe communication options (used in CORS) | No | Yes | Yes |

**Key semantics:**
- **Safe** methods do not modify server state (GET, HEAD, OPTIONS).
- **Idempotent** methods can be called multiple times with the same result. `DELETE /users/42` twice — the user is gone either way.
- `PUT` replaces the whole resource. `PATCH` modifies only specified fields.
- `POST /users` creates a new user. `POST /payments` triggers a payment — POST is flexible for actions.

> [!warning]
> PATCH is theoretically not guaranteed to be idempotent (depends on implementation), but in practice most APIs implement it idempotently.

---

## HTTP Status Codes
🟢 Easy

**The question:** What are the key HTTP status code groups?

**1xx — Informational**
- `100 Continue` — Server received request headers, client should proceed with body.

**2xx — Success**
- `200 OK` — Standard success
- `201 Created` — Resource created (return with `Location` header)
- `204 No Content` — Success with no body (e.g., DELETE)
- `206 Partial Content` — For range requests (streaming/downloads)

**3xx — Redirection**
- `301 Moved Permanently` — Resource permanently at new URL (browsers cache this)
- `302 Found` — Temporary redirect
- `304 Not Modified` — Cached version is still valid (used with ETag / Last-Modified)

**4xx — Client Errors**
- `400 Bad Request` — Malformed request / validation failure
- `401 Unauthorized` — Not authenticated (misleading name)
- `403 Forbidden` — Authenticated but not authorized
- `404 Not Found`
- `405 Method Not Allowed`
- `409 Conflict` — State conflict (e.g., duplicate email)
- `422 Unprocessable Entity` — Semantically invalid (preferred for validation errors in REST)
- `429 Too Many Requests` — Rate limited

**5xx — Server Errors**
- `500 Internal Server Error` — Unexpected server failure
- `502 Bad Gateway` — Upstream server returned invalid response
- `503 Service Unavailable` — Server overloaded or down for maintenance
- `504 Gateway Timeout` — Upstream server didn't respond in time

> [!tip]
> Know the difference between 401 and 403: 401 means "you need to authenticate first", 403 means "you're authenticated but don't have permission". Also know 409 vs 422 for validation scenarios.

---

## REST API Versioning Strategies
🟡 Medium

**The question:** How do you version a REST API? What are the trade-offs?

**1. URL Path Versioning** — Most common
```
GET /api/v1/users
GET /api/v2/users
```
Pros: Explicit, easy to route, visible in logs and browser. Cons: Version is not a resource property — some argue it violates REST.

**2. Header Versioning**
```
GET /api/users
Accept: application/vnd.myapp.v2+json
```
Pros: Clean URLs. Cons: Less visible, harder to test in browser, requires more client sophistication.

**3. Query Parameter Versioning**
```
GET /api/users?version=2
```
Pros: Easy to implement. Cons: Pollutes query string, easy to forget.

**4. Accept Header / Content Negotiation** (similar to header versioning but more RESTful)
```
Accept: application/vnd.github.v3+json
```

**Recommendation:** URL versioning is the pragmatic choice for most teams. It's explicit and well-understood.

> [!important]
> Key points to mention: never remove a version without a deprecation period. Support at least N-1 versions. Communicate sunset dates via `Sunset` or `Deprecation` headers.

---

## API Design Best Practices
🟡 Medium

**The question:** What are best practices for designing a REST API?

**Naming conventions:**
- Use nouns for resources, not verbs: `/users`, not `/getUsers`
- Use plural: `/users/42`, not `/user/42`
- Use kebab-case for multi-word: `/blog-posts`
- Nest sub-resources logically: `/users/42/orders`
- Limit nesting depth to 2-3 levels max

**Pagination:**
```
GET /users?page=2&limit=20        # Offset-based (simple, has issues with data shifting)
GET /users?cursor=eyJ...&limit=20 # Cursor-based (better for real-time data)
```
Cursor-based pagination is preferred for large or frequently-updated datasets. Always return metadata:
```json
{
  "data": [...],
  "meta": { "total": 150, "page": 2, "limit": 20, "nextCursor": "abc..." }
}
```

**Filtering:**
```
GET /users?status=active&role=admin
GET /products?price[gte]=100&price[lte]=500
```

**Sorting:**
```
GET /users?sort=createdAt&order=desc
GET /users?sort=-createdAt   # Minus prefix for descending
```

**Other practices:**
- Always return consistent error response shapes: `{ error: { code, message, details } }`
- Use HTTPS always
- Return `Location` header on 201 responses
- Support `ETag` for caching
- Rate limit and communicate limits via headers (`X-RateLimit-Remaining`)
- Document with OpenAPI/Swagger

---

## REST vs GraphQL vs gRPC
🔴 High priority

**The question:** Compare REST, GraphQL, and gRPC. When would you use each?

|                     | REST                     | GraphQL                      | gRPC                      |
| ------------------- | ------------------------ | ---------------------------- | ------------------------- |
| Protocol            | HTTP/1.1+                | HTTP/1.1+                    | HTTP/2                    |
| Data format         | JSON/XML                 | JSON                         | Protocol Buffers (binary) |
| Typing              | No schema enforcement    | Strongly typed schema        | Strongly typed (protobuf) |
| Over/under-fetching | Common issue             | Solved by design             | Not applicable            |
| Versioning          | Via URL/headers          | Schema evolution             | Via proto versioning      |
| Best for            | Public APIs, simple CRUD | Complex data, mobile clients | Internal microservices    |
| Browser support     | Native                   | Native                       | Needs grpc-web proxy      |
| Streaming           | Limited (SSE/WS)         | Subscriptions                | Native bidirectional      |

**REST** — Use for: public-facing APIs, simple resources, maximum compatibility, teams familiar with HTTP semantics.

**GraphQL** — Use for: clients that need flexible queries (mobile apps with bandwidth constraints), aggregating data from multiple sources, avoiding multiple round-trips (BFF pattern).

**gRPC** — Use for: internal microservice communication where performance matters, real-time streaming, polyglot environments (auto-generated clients in any language), strict contracts.

> [!tip]
> A common interview answer: "REST for public APIs because it's familiar and widely supported. gRPC for internal service-to-service communication for performance and strict typing. GraphQL when clients need flexibility and you want to avoid over-fetching — especially for mobile."

---

## Idempotency
🔴 High priority

**The question:** What is idempotency and why does it matter in REST APIs?

**Definition:** An operation is idempotent if performing it multiple times has the same effect as performing it once.

**Which HTTP methods are idempotent?**
- GET, HEAD, OPTIONS — idempotent and safe
- PUT, DELETE — idempotent (but not safe — they modify state)
- POST — NOT idempotent (submitting a form twice creates two records)
- PATCH — technically not guaranteed, but often implemented idempotently

**Why it matters:**
Networks are unreliable. A client may not know if a request succeeded (timeout, network drop). With idempotent operations, the client can safely retry without risk of duplicates.

**Implementing idempotency for POST:**
Use an `Idempotency-Key` header:
```
POST /payments
Idempotency-Key: a8098c1a-f86e-11da-bd1a-00112444be1e

{ "amount": 100, "currency": "USD" }
```
The server stores the key and response. If the same key is sent again, return the cached response without processing twice. This is how Stripe handles payments.

> [!important]
> Idempotency keys are critical for financial transactions, order creation, and any non-reversible operations. This is a senior-level topic that shows systems thinking.

---

## Web Protocols

---

## HTTP/1.1 vs HTTP/2 vs HTTP/3
🔴 High priority

**The question:** What are the main differences between HTTP versions?

**HTTP/1.1:**
- Text-based protocol
- One request per TCP connection at a time (head-of-line blocking)
- Workarounds: domain sharding, bundling, connection keep-alive (pipelining, rarely used)
- Connections are expensive to establish

**HTTP/2:**
- Binary framing (more efficient to parse)
- **Multiplexing** — multiple requests over a single TCP connection simultaneously
- **Header compression** (HPACK) — reduces overhead for repeated headers
- **Server push** — server can proactively send resources
- **Stream prioritization**
- Still suffers from TCP head-of-line blocking (if a TCP packet is lost, all streams wait)

**HTTP/3:**
- Uses **QUIC** (UDP-based) instead of TCP
- Eliminates TCP head-of-line blocking — each stream is independent at the transport layer
- Built-in TLS 1.3 — 0-RTT or 1-RTT handshake (faster connection establishment)
- Better performance on lossy/mobile networks
- Multiplexing without TCP limitations

> [!tip]
> Key point to emphasize: HTTP/2 solved application-level head-of-line blocking but not transport-level. HTTP/3 solves both by using QUIC over UDP.

---

## WebSockets
🟡 Medium

**The question:** How do WebSockets work? When would you use them vs SSE vs long polling?

**WebSockets:**
- Start as an HTTP/1.1 connection, then upgrade via the `Upgrade: websocket` header
- After the handshake, a persistent, full-duplex TCP connection is established
- Both client and server can send messages at any time
- Messages are framed (text or binary)

```
GET /ws HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==

HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
```

**Comparison:**

| | Long Polling | SSE | WebSockets |
|---|---|---|---|
| Direction | Client-initiated, server holds | Server → Client only | Full duplex |
| Protocol | HTTP | HTTP | WS (upgraded HTTP) |
| Overhead | High (repeated requests) | Low | Low |
| Reconnect | Manual | Auto | Manual |
| Use case | Simple updates, fallback | Live feeds, notifications | Chat, gaming, real-time collab |

**Use WebSockets for:** chat applications, real-time collaboration, live gaming, bidirectional communication.
**Use SSE for:** live dashboards, notifications, logs — when you only need server-to-client push.
**Use long polling for:** when WebSockets are not available (legacy environments).

> [!warning]
> WebSockets don't work well behind some proxies/firewalls. They also require sticky sessions or a shared pub/sub layer (Redis) when scaling horizontally.

---

## TCP vs UDP
🟡 Medium

**The question:** What are the differences between TCP and UDP, and when do you use each?

**TCP (Transmission Control Protocol):**
- Connection-oriented (three-way handshake: SYN, SYN-ACK, ACK)
- Reliable delivery — acknowledgments, retransmission of lost packets
- Ordered delivery — packets are reassembled in order
- Flow control and congestion control
- Higher overhead
- Use for: HTTP, HTTPS, email, file transfer, databases — anything where data integrity matters

**UDP (User Datagram Protocol):**
- Connectionless — no handshake
- No guaranteed delivery, no ordering
- No congestion control — just fire and forget
- Very low latency, low overhead
- Use for: DNS queries, video streaming, VoIP, gaming, QUIC/HTTP3

**Decision guide:**
- Need reliability and order → TCP
- Need speed and can tolerate packet loss → UDP
- Need reliability on top of UDP → Implement it yourself (QUIC does this)

> [!tip]
> A good example: in live video streaming, a dropped frame is better than a delayed one, so UDP is preferred. DNS uses UDP because queries are small and fast retries are cheap.

---

## DNS Resolution Process
🟢 Easy

**The question:** Walk me through what happens when you type a URL in the browser.

DNS resolution is a hierarchical lookup:

1. **Browser cache** — Check if the domain is in the browser's DNS cache
2. **OS cache** — Check the OS resolver cache (`/etc/hosts`, system cache)
3. **Recursive resolver** (usually your ISP or a public DNS like 8.8.8.8) — If not cached, your machine asks this resolver
4. **Root nameserver** — Resolver asks a root server, which returns the address of the TLD nameserver (e.g., for `.com`)
5. **TLD nameserver** — Returns the address of the authoritative nameserver for the domain
6. **Authoritative nameserver** — Returns the actual IP address (the A record)
7. The resolver caches the result (TTL-based) and returns the IP to the client
8. Browser opens TCP connection to the IP on port 80/443

> [!tip]
> Mention TTL — DNS records have a Time-To-Live which controls how long the cache is valid. This is important for understanding DNS propagation delays when you change a record.

---

## HTTPS and TLS Handshake
🔴 High priority

**The question:** How does HTTPS work? Walk me through the TLS handshake.

HTTPS = HTTP + TLS (Transport Layer Security).

**TLS 1.2 Handshake (simplified):**
1. **ClientHello** — Client sends: TLS version, supported cipher suites, random number
2. **ServerHello** — Server sends: chosen cipher suite, random number, server's certificate (contains public key)
3. **Certificate verification** — Client verifies certificate against trusted CA chain
4. **Key exchange** — Client generates a pre-master secret, encrypts it with the server's public key, sends it
5. **Both sides derive** the same session key from the pre-master secret + random numbers
6. **Finished messages** — Both confirm they've computed the same key
7. Symmetric encryption begins for all subsequent communication

**TLS 1.3 improvements:**
- Reduced handshake to 1-RTT (vs 2-RTT in 1.2)
- Supports 0-RTT for resumed sessions (with some security trade-offs)
- Removed weak cipher suites
- Forward secrecy is mandatory (ephemeral key exchange — Diffie-Hellman)

> [!important]
> Key points: TLS uses asymmetric crypto (public/private keys) only during the handshake to establish a shared secret. All actual data is encrypted with fast symmetric encryption (AES). Forward secrecy means a compromised private key cannot decrypt past sessions.

---

## CDN
🟡 Medium

**The question:** How does a CDN work?

A **Content Delivery Network** is a distributed network of servers (edge nodes/PoPs — Points of Presence) geographically distributed around the world.

**How it works:**
1. User requests `cdn.example.com/image.jpg`
2. DNS routes the request to the nearest edge node (via Anycast routing)
3. Edge node checks its cache
   - **Cache hit** → Serve the asset directly from edge (low latency)
   - **Cache miss** → Edge fetches from origin server, caches it, serves the user
4. Subsequent requests for the same asset are served from the edge

**What CDNs provide:**
- Reduced latency (user served from nearby edge)
- Reduced origin load
- DDoS protection (absorb traffic at the edge)
- TLS termination at the edge
- Static asset serving (JS, CSS, images, video)
- Some CDNs offer edge compute (Cloudflare Workers, Vercel Edge Functions)

**Cache invalidation:** CDNs cache based on Cache-Control headers. Invalidation is done by setting short TTLs, using versioned URLs (`main.abc123.js`), or via CDN API purge.

> [!tip]
> Mention cache-busting with content hashes in asset filenames — this allows infinite cache TTLs for immutable assets.

---

## Load Balancing Strategies
🟡 Medium

**The question:** What are the common load balancing strategies?

**Round Robin** — Distribute requests sequentially across all servers.
- Simple, equal distribution
- Problem: ignores server load/capacity differences

**Weighted Round Robin** — Like round robin but servers get different weights.
- Server A gets 3x traffic of Server B
- Good for heterogeneous hardware

**Least Connections** — Route to the server with the fewest active connections.
- Better for requests with varying processing time
- Prevents overloading slow servers

**IP Hash** — Hash the client's IP to always route to the same server.
- Ensures session stickiness (useful for stateful apps without shared session storage)
- Problem: uneven distribution if many users are behind the same NAT

**Least Response Time** — Route to server with lowest response time and fewest connections.
- Most intelligent, requires health-check data

**Random** — Pick a server randomly. Simple, works well at scale.

**Layer 4 vs Layer 7:**
- L4 (transport layer): routes based on IP/port. Fast, no content inspection.
- L7 (application layer): routes based on URL, headers, cookies. More powerful (route `/api` to backend, `/static` to CDN). Used by Nginx, HAProxy, AWS ALB.

> [!tip]
> In a stateless microservices world, round robin or least connections is ideal. For session-based apps, use sticky sessions (IP hash) or move session state to Redis.

---

## Caching Headers
🔴 High priority

**The question:** Explain Cache-Control, ETag, and If-None-Match.

**Cache-Control directives:**
```
Cache-Control: max-age=3600           # Cache for 1 hour
Cache-Control: no-cache               # Must revalidate with server before using cache
Cache-Control: no-store               # Don't cache at all (sensitive data)
Cache-Control: public                 # Can be cached by CDN/proxies
Cache-Control: private                # Only browser cache (not CDN)
Cache-Control: immutable              # Content will never change (use with versioned filenames)
Cache-Control: stale-while-revalidate=60  # Serve stale while fetching fresh in background
```

**ETag (Entity Tag):**
A unique identifier for a specific version of a resource (usually a hash of the content).

**Conditional requests flow:**
```
1. GET /users/42
   → 200 OK
   → ETag: "abc123"
   → Cache-Control: max-age=60

2. (after 60s) GET /users/42
   → If-None-Match: "abc123"

3a. Resource unchanged:
   → 304 Not Modified  (no body, saves bandwidth)

3b. Resource changed:
   → 200 OK
   → ETag: "def456"
   → (new body)
```

**Last-Modified / If-Modified-Since** — Same pattern but time-based instead of hash-based. ETags are more reliable (time-based can have precision issues).

> [!important]
> `no-cache` does NOT mean "don't cache". It means "cache it but always revalidate". `no-store` means truly don't cache. This is a common interview gotcha.

---

## Cookies vs Session vs localStorage
🟡 Medium

**The question:** What are the differences between cookies, server-side sessions, and localStorage?

**Cookies:**
- Stored in browser, sent automatically with every HTTP request to the matching domain
- Can be set by server (Set-Cookie header) or client (document.cookie)
- Supports: `HttpOnly` (no JS access), `Secure` (HTTPS only), `SameSite` (CSRF protection), expiry, domain/path scope
- Size limit: ~4KB
- Use for: authentication tokens (session ID or JWT), tracking, preferences

**Server-side Sessions:**
- Session ID stored in a cookie; actual session data lives on the server (in-memory, Redis, DB)
- Stateful — server must store and look up session state
- Easy to invalidate (delete server-side record)
- Doesn't scale horizontally without shared session store (Redis)

**localStorage:**
- Key-value store in the browser, ~5-10MB
- Persists across browser sessions (no expiry)
- Only accessible via JavaScript, never sent to server automatically
- Vulnerable to XSS attacks — don't store sensitive tokens here

**sessionStorage:** Same as localStorage but cleared when tab is closed.

| | Cookie | localStorage | sessionStorage |
|---|---|---|---|
| Sent to server | Yes, automatically | No | No |
| Size | ~4KB | ~5MB | ~5MB |
| Expiry | Configurable | None (manual) | Tab close |
| HttpOnly | Yes | No | No |
| XSS exposure | With HttpOnly: No | Yes | Yes |

> [!warning]
> JWTs in localStorage are vulnerable to XSS. Prefer HttpOnly cookies for auth tokens. But cookies are vulnerable to CSRF — mitigate with `SameSite=Strict/Lax` and CSRF tokens.

---

## CORS Preflight Request Flow
🔴 High priority

**The question:** Explain CORS and the preflight request flow.

**CORS (Cross-Origin Resource Sharing)** is a browser security mechanism that restricts web pages from making requests to a different origin (protocol + domain + port) than the one that served the page.

**Simple requests** (GET/POST with basic headers + `text/plain` or `application/x-www-form-urlencoded`) — browser sends directly, server must include `Access-Control-Allow-Origin` in response.

**Preflight flow** (for "non-simple" requests like `Content-Type: application/json`, custom headers, PUT/DELETE):

```
1. Browser sends OPTIONS preflight:
   OPTIONS /api/users HTTP/1.1
   Origin: https://app.example.com
   Access-Control-Request-Method: DELETE
   Access-Control-Request-Headers: Authorization, Content-Type

2. Server responds:
   HTTP/1.1 204 No Content
   Access-Control-Allow-Origin: https://app.example.com
   Access-Control-Allow-Methods: GET, POST, PUT, DELETE
   Access-Control-Allow-Headers: Authorization, Content-Type
   Access-Control-Max-Age: 86400   ← cache preflight for 24h

3. Browser sends actual request:
   DELETE /api/users/42
   Authorization: Bearer ...

4. Server responds with actual data + CORS headers
```

**Key headers:**
- `Access-Control-Allow-Origin: *` — allow all origins (public APIs)
- `Access-Control-Allow-Credentials: true` — allow cookies/auth headers (cannot use `*` with this)
- `Access-Control-Max-Age` — cache preflight result to avoid repeated OPTIONS calls

> [!tip]
> CORS is enforced by the **browser**, not the server. Server-to-server requests are not affected. This is a very common interview misconception. Also: `Access-Control-Max-Age` is important for performance — preflights add latency.
