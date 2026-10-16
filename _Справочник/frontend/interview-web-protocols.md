> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 API]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Web Protocols — Interview Prep

> 12 questions | Covers: TCP/UDP, HTTP, REST, GraphQL, JWT, WebSockets, status codes

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#TCP vs UDP 🔴\|TCP vs UDP]] | 🔴 Hard |
| 2 | [[#HTTP vs HTTPS 🟡\|HTTP vs HTTPS]] | 🟡 Medium |
| 3 | [[#REST vs REST API 🟡\|REST vs REST API]] | 🟡 Medium |
| 4 | [[#REST API vs GraphQL 🔴\|REST API vs GraphQL]] | 🔴 Hard |
| 5 | [[#JWT 🟡\|JWT]] | 🟡 Medium |
| 6 | [[#Access and refresh tokens 🟡\|Access and refresh tokens]] | 🟡 Medium |
| 7 | [[#HTTP methods: GET, POST, PATCH, PUT, DELETE 🟢\|HTTP methods]] | 🟢 Easy |
| 8 | [[#PATCH vs PUT 🟢\|PATCH vs PUT]] | 🟢 Easy |
| 9 | [[#HTTP status codes 🟡\|HTTP status codes]] | 🟡 Medium |
| 10 | [[#Data transfer protocols (HTTP/TCP/SSH/FTP) 🔴\|Data transfer protocols]] | 🔴 Hard |
| 11 | [[#HTTP vs HTTP/2 🔴\|HTTP vs HTTP/2]] | 🔴 Hard |
| 12 | [[#WebSockets 🔴\|WebSockets]] | 🔴 Hard |

---

## TCP vs UDP 🔴

> **Difficulty:** Hard | **Category:** Networking fundamentals

### One-sentence answer
TCP is a connection-oriented protocol that guarantees ordered, reliable delivery through acknowledgements and retransmission; UDP is connectionless and sends packets without delivery guarantees, making it faster and suitable for latency-sensitive applications.

### Full answer

#### TCP — Transmission Control Protocol

TCP establishes a connection via a **3-way handshake** before any data is transferred:

```
Client → Server:  SYN  (synchronize — "I want to connect")
Server → Client:  SYN-ACK  (synchronize-acknowledge — "OK, I'm ready")
Client → Server:  ACK  (acknowledge — "Great, let's go")
```

**Key features:**
- Guaranteed delivery — lost packets are retransmitted
- Ordered delivery — packets are reassembled in sequence
- Flow control — prevents sender from overwhelming receiver (sliding window)
- Congestion control — backs off when network is congested
- Connection teardown — 4-way FIN handshake

**Use cases:** HTTP/HTTPS, email (SMTP, IMAP), file transfer (FTP), SSH

#### UDP — User Datagram Protocol

No connection, no handshake — just fire and forget.

**Key features:**
- No guarantee of delivery
- No ordering — packets may arrive out of order
- No retransmission — lost packets are lost
- Very low overhead — minimal header (8 bytes vs TCP's 20+ bytes)
- Supports broadcast and multicast

**Use cases:** DNS (speed > reliability), video/audio streaming, gaming, VoIP, WebRTC

#### Comparison table

| Feature | TCP | UDP |
|---|---|---|
| Connection | Yes (handshake) | No |
| Reliability | Guaranteed | Best-effort |
| Ordering | Guaranteed | Not guaranteed |
| Speed | Slower | Faster |
| Header size | 20+ bytes | 8 bytes |
| Flow control | Yes | No |
| Congestion control | Yes | No |
| Use cases | HTTP, SSH, FTP, email | DNS, video, gaming, VoIP |

> [!note] HTTP/3 uses UDP
> HTTP/3 (QUIC protocol) is built on UDP, not TCP. QUIC implements its own reliability and ordering at the application layer while eliminating TCP's head-of-line blocking. This is faster, especially on unreliable networks.

> [!tip] Interview answer template
> "TCP is the reliable one — it does a handshake, guarantees delivery and ordering, and retransmits lost packets. UDP doesn't bother with any of that — it's just raw speed. I'd use TCP for anything where data integrity matters (HTTP, file transfer) and UDP where a dropped packet is better than a delayed one (live video, gaming, DNS lookups). Interestingly, HTTP/3 (QUIC) is UDP-based — it reimplements reliability at the application layer to get around TCP's head-of-line blocking."

---

## HTTP vs HTTPS 🟡

> **Difficulty:** Medium | **Category:** Networking / Security

### One-sentence answer
HTTP transmits data in plain text with no encryption, while HTTPS encrypts all traffic using TLS (Transport Layer Security), preventing eavesdropping, tampering, and impersonation.

### Full answer

#### HTTP — HyperText Transfer Protocol
- Operates on port **80** by default
- Data sent as plain text — anyone on the network can read it
- No server identity verification
- Vulnerable to: man-in-the-middle, eavesdropping, packet sniffing

#### HTTPS — HTTP Secure (HTTP + TLS)
- Operates on port **443** by default
- Encrypts all traffic between client and server
- Server identity verified via SSL/TLS certificates signed by a CA
- Modern sites also use **HSTS** to force HTTPS

#### TLS Handshake (simplified TLS 1.3)

```
1. Client Hello — "I support TLS 1.3, here are my cipher suites"
2. Server Hello — "Use this cipher, here's my certificate"
3. Certificate validation — client checks cert against trusted CAs
4. Key exchange — both parties derive the same session key
5. Encrypted communication begins
```

#### What TLS provides

- **Confidentiality** — data is encrypted (symmetric AES after handshake)
- **Integrity** — HMAC ensures data wasn't tampered with
- **Authentication** — certificate proves server identity

```javascript
// You can detect HTTPS in the browser
if (location.protocol === 'https:') {
  console.log('Secure connection');
}

// Service workers, camera/mic access, geolocation,
// and many modern APIs REQUIRE HTTPS
navigator.geolocation.getCurrentPosition(...); // requires HTTPS
```

> [!note] HSTS — HTTP Strict Transport Security
> ```http
> Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
> ```
> Tells browsers to *always* use HTTPS for this domain — even if the user types `http://`. Sites can be added to the browser's HSTS preload list.

> [!tip] Interview answer template
> "HTTP is plaintext — anyone between client and server can read or modify the data. HTTPS adds a TLS layer that encrypts everything, verifies the server's identity via certificates, and ensures data integrity. All modern sites should use HTTPS — not just for security, but because browsers restrict APIs like Service Workers and geolocation to secure origins."

---

## REST vs REST API 🟡

> **Difficulty:** Medium | **Category:** API design

### One-sentence answer
REST (Representational State Transfer) is an architectural style with 6 constraints; a REST API is a web API that follows those constraints to expose resources over HTTP.

### Full answer

#### REST — the architectural style

Defined by Roy Fielding in his 2000 PhD dissertation. REST has **6 constraints**:

1. **Client-Server** — UI and data storage concerns are separated
2. **Stateless** — each request contains all information needed; server stores no session state
3. **Cacheable** — responses must define themselves as cacheable or non-cacheable
4. **Uniform Interface** — consistent resource identification and manipulation via URIs
5. **Layered System** — client doesn't know if it's talking to the server or a proxy/load balancer
6. **Code on Demand** (optional) — server can send executable code (JS) to the client

#### REST API — the implementation

A REST API exposes server-side resources as URLs (endpoints) and uses HTTP methods to perform CRUD operations on them.

```
Resource:  /users
Resource:  /users/42
Resource:  /users/42/posts

GET    /users          → list all users
GET    /users/42       → get user 42
POST   /users          → create a new user
PUT    /users/42       → replace user 42
PATCH  /users/42       → partial update user 42
DELETE /users/42       → delete user 42
```

#### RESTful design principles

```javascript
// Good REST API design:
GET  /articles            // Not: GET /getArticles
POST /articles            // Not: POST /createArticle
GET  /articles/123        // Not: GET /articles?id=123
DELETE /articles/123      // Not: POST /articles/deleteArticle

// Versioning
GET /api/v1/articles
GET /api/v2/articles

// Pagination
GET /articles?page=2&limit=20
GET /articles?cursor=eyJpZCI6MTAwfQ

// Filtering & sorting
GET /articles?status=published&sort=createdAt&order=desc
```

#### What makes an API "not RESTful"

- Using verbs in URLs: `/getUser`, `/deletePost`
- Ignoring HTTP semantics: `POST /user/42` to fetch a user
- Storing session state on the server
- Not using proper HTTP status codes

> [!tip] Interview answer template
> "REST is an architectural style — a set of constraints Fielding defined for distributed hypermedia systems. The key ones are statelessness, uniform interface, and client-server separation. A REST API is an API that follows these constraints — it uses HTTP methods and resource-based URLs to expose CRUD operations. In practice, the most important constraint is statelessness: every request must carry all context; the server holds no session."

---

## REST API vs GraphQL 🔴

> **Difficulty:** Hard | **Category:** API design
> **Reference:** [bytebytego.com — What is GraphQL?](https://bytebytego.com/guides/what-is-graphql/)

### One-sentence answer
REST uses multiple fixed endpoints where the server controls what data is returned; GraphQL uses a single endpoint where the client specifies exactly what data it needs, eliminating over-fetching and under-fetching.

### Full answer

#### The core problems GraphQL solves

**Over-fetching (REST):** Getting more data than you need
```http
GET /users/42
→ { id, name, email, address, phone, createdAt, lastLogin, ... }
// You only needed name and email
```

**Under-fetching (REST):** Making multiple requests to assemble data
```http
GET /users/42              → { name, email, postIds: [1, 2, 3] }
GET /posts/1               → { title, ... }
GET /posts/2               → { title, ... }
GET /posts/3               → { title, ... }
// 4 round trips for one page
```

#### GraphQL solution

```graphql
# One request, exactly the fields you need
query GetUserWithPosts {
  user(id: "42") {
    name
    email
    posts {
      title
      createdAt
    }
  }
}

# Response — only what was asked for
{
  "data": {
    "user": {
      "name": "John",
      "email": "john@example.com",
      "posts": [
        { "title": "Hello World", "createdAt": "2024-01-01" }
      ]
    }
  }
}
```

#### GraphQL core concepts

```graphql
# Schema definition
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  author: User!
}

type Query {
  user(id: ID!): User
  posts: [Post!]!
}

type Mutation {
  createPost(title: String!, authorId: ID!): Post!
}

type Subscription {
  postAdded: Post!   # real-time via WebSocket
}
```

#### Comparison table

| Feature | REST | GraphQL |
|---|---|---|
| Endpoints | Multiple (`/users`, `/posts`) | Single (`/graphql`) |
| Data shape | Fixed by server | Specified by client |
| Over-fetching | Common | Eliminated |
| Under-fetching | Requires multiple requests | Single query |
| Caching | Easy (HTTP cache by URL) | Harder (POST requests) |
| Type system | No standard | Strong schema + types |
| Learning curve | Low | Higher |
| Versioning | URL versioning (`/v2/`) | Schema evolution |
| File uploads | Easy | Complex (multipart) |
| Best for | Public APIs, simple CRUD | Complex, nested data; mobile apps |

> [!warning] GraphQL trade-offs
> - **N+1 problem** — naive resolvers make one DB query per item (use DataLoader to batch)
> - **Query complexity** — clients can request deeply nested/expensive data (use query depth limits + cost analysis)
> - **Caching** — most GraphQL queries are POSTs, so HTTP caching doesn't work out of the box (use persisted queries or CDN-level caching)

> [!tip] Interview answer template
> "REST has multiple endpoints where the server decides what comes back — you often get too much or too little and need multiple requests. GraphQL has one endpoint; the client declares exactly what fields it wants in a typed query. That fixes over- and under-fetching. The trade-offs: caching is harder, and you need to guard against expensive queries. I'd choose GraphQL for a product with complex nested data (think social feed or dashboard) and REST for simple public APIs."

---

## JWT 🟡

> **Difficulty:** Medium | **Category:** Authentication

### One-sentence answer
JWT (JSON Web Token) is a compact, self-contained token format that encodes claims as a signed (and optionally encrypted) JSON payload, allowing stateless authentication without server-side session storage.

### Full answer

#### JWT structure

A JWT is three Base64URL-encoded parts separated by dots:
```
header.payload.signature
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4iLCJpYXQiOjE1MTYyMzkwMjJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Header:**
```json
{ "alg": "HS256", "typ": "JWT" }
```

**Payload (claims):**
```json
{
  "sub": "user_42",         // subject (user ID)
  "name": "John Doe",
  "email": "john@example.com",
  "role": "admin",
  "iat": 1716239022,        // issued at (Unix timestamp)
  "exp": 1716242622,        // expiry (Unix timestamp)
  "iss": "https://auth.example.com"  // issuer
}
```

**Signature:**
```
HMACSHA256(base64url(header) + "." + base64url(payload), secret)
```

#### Verification flow

```javascript
// Server creates JWT on login
const token = jwt.sign(
  { sub: user.id, role: user.role },
  process.env.JWT_SECRET,
  { expiresIn: '15m', issuer: 'https://auth.myapp.com' }
);

// Client sends JWT in Authorization header
// Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

// Server verifies on each request
try {
  const payload = jwt.verify(token, process.env.JWT_SECRET);
  // payload.sub, payload.role are now trusted
  req.user = payload;
} catch (err) {
  // TokenExpiredError, JsonWebTokenError, etc.
  res.status(401).json({ error: 'Invalid token' });
}
```

#### JWT vs Session cookies

| | JWT (stateless) | Session cookie (stateful) |
|---|---|---|
| State stored | In token (client) | On server (DB/cache) |
| Revocation | Hard (wait for expiry) | Easy (delete session) |
| Scalability | Easier (no shared state) | Requires shared session store |
| Size | Larger (payload in token) | Small (session ID only) |
| Microservices | Ideal | Requires centralized store |

> [!warning] Security pitfalls
> - Never put sensitive data in the payload — it's **Base64-encoded, not encrypted** (anyone can decode it)
> - Use short expiry for access tokens (15min) + refresh tokens
> - Store in memory or `HttpOnly` cookie — NOT `localStorage` (XSS risk)
> - Always validate `exp`, `iss`, and `aud` claims

> [!tip] Interview answer template
> "JWT is a self-contained token — it carries the user's claims (ID, role) inside the token itself, signed with a secret. The server validates the signature on each request without hitting a database. That makes it great for stateless, distributed systems. The trade-off: you can't easily revoke a JWT before it expires — that's why short expiry + refresh tokens are the standard pattern."

---

## Access and refresh tokens 🟡

> **Difficulty:** Medium | **Category:** Authentication

### One-sentence answer
Access tokens are short-lived credentials used to authenticate API requests; refresh tokens are long-lived tokens used exclusively to obtain new access tokens without requiring the user to log in again.

### Full answer

#### Why two tokens?

- **Access token** (short-lived, 5–15 min) — used in every API call; if stolen, damage is limited by expiry
- **Refresh token** (long-lived, days/weeks) — stored securely, used only to get new access tokens; revocable

#### Flow

```
1. User logs in with credentials
2. Server returns: { accessToken, refreshToken }

3. Client stores:
   - accessToken: in memory (JS variable or state)
   - refreshToken: in HttpOnly cookie (server-managed)

4. Client uses accessToken for API calls:
   Authorization: Bearer <accessToken>

5. When accessToken expires (401 response):
   POST /auth/refresh
   Cookie: refreshToken=<value>
   → Server validates refreshToken, issues new accessToken (+ rotates refreshToken)

6. When refreshToken expires: redirect to login
```

#### Implementation example

```javascript
// Axios interceptor to auto-refresh expired tokens
let isRefreshing = false;
let failedQueue = [];

apiClient.interceptors.response.use(
  response => response,
  async error => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      if (isRefreshing) {
        // Queue concurrent requests until refresh completes
        return new Promise((resolve, reject) => {
          failedQueue.push({ resolve, reject });
        }).then(token => {
          originalRequest.headers.Authorization = `Bearer ${token}`;
          return apiClient(originalRequest);
        });
      }

      isRefreshing = true;
      try {
        const { data } = await apiClient.post('/auth/refresh');
        const newToken = data.accessToken;
        setAccessToken(newToken);  // update in-memory store

        failedQueue.forEach(({ resolve }) => resolve(newToken));
        failedQueue = [];

        originalRequest.headers.Authorization = `Bearer ${newToken}`;
        return apiClient(originalRequest);
      } catch (refreshError) {
        failedQueue.forEach(({ reject }) => reject(refreshError));
        redirectToLogin();
        return Promise.reject(refreshError);
      } finally {
        isRefreshing = false;
      }
    }
    return Promise.reject(error);
  }
);
```

#### Refresh token rotation

```
Each use of a refresh token issues a NEW refresh token and invalidates the old one.
If an attacker steals and uses a refresh token, the legitimate user's next refresh
will fail (old token is invalid) — alerting the system to a potential breach.
```

> [!warning] Where to store tokens
> - **Access token**: JavaScript memory (state/variable) — not localStorage (XSS risk)
> - **Refresh token**: `HttpOnly; Secure; SameSite=Strict` cookie — not accessible by JS, not sent cross-site

> [!tip] Interview answer template
> "The split exists for security: a short-lived access token limits the blast radius if stolen — it's valid for 15 minutes. The refresh token is long-lived but stored in an HttpOnly cookie (invisible to JS) and only ever sent to the `/auth/refresh` endpoint. When the access token expires, the client silently calls refresh to get a new one. Refresh token rotation means each refresh token is single-use — this detects theft."

---

## HTTP methods: GET, POST, PATCH, PUT, DELETE 🟢

> **Difficulty:** Easy | **Category:** HTTP / API design

### One-sentence answer
HTTP methods define the intended action on a resource: GET retrieves, POST creates, PUT replaces, PATCH partially updates, and DELETE removes.

### Full answer

#### Method reference

| Method | Action | Idempotent | Safe | Request body | Response body |
|---|---|---|---|---|---|
| `GET` | Retrieve resource | Yes | Yes | No | Yes |
| `POST` | Create resource / submit data | No | No | Yes | Yes |
| `PUT` | Replace entire resource | Yes | No | Yes | Yes |
| `PATCH` | Partial update | No* | No | Yes | Yes |
| `DELETE` | Remove resource | Yes | No | Optional | Optional |
| `HEAD` | Like GET but no body | Yes | Yes | No | No |
| `OPTIONS` | Describe supported methods | Yes | Yes | No | Yes |

*PATCH can be idempotent depending on implementation

#### Definitions

- **Safe**: Does not modify server state (GET, HEAD, OPTIONS)
- **Idempotent**: Calling multiple times produces the same result (GET, PUT, DELETE — but NOT POST)

#### Examples

```http
# GET — retrieve, no body
GET /users/42 HTTP/1.1

# POST — create, body required
POST /users HTTP/1.1
Content-Type: application/json
{ "name": "Alice", "email": "alice@example.com" }

# PUT — full replace (send entire object)
PUT /users/42 HTTP/1.1
{ "name": "Alice Smith", "email": "alice@example.com", "role": "admin" }

# PATCH — partial update (send only changed fields)
PATCH /users/42 HTTP/1.1
{ "name": "Alice Smith" }

# DELETE — remove
DELETE /users/42 HTTP/1.1
```

> [!tip] Interview answer template
> "The key properties are safety and idempotency. GET is safe and idempotent — no side effects. PUT and DELETE are idempotent — doing them multiple times has the same effect as once. POST is neither — it creates a new resource each time. PATCH is for partial updates, PUT for full replacement."

---

## PATCH vs PUT 🟢

> **Difficulty:** Easy | **Category:** HTTP / API design

### One-sentence answer
PUT replaces the entire resource with the provided payload, while PATCH applies a partial update — only the fields you send are changed.

### Full answer

```javascript
// Current resource state:
// GET /users/42 → { id: 42, name: "John", email: "john@example.com", role: "user", active: true }

// PUT — must send the FULL resource
// Missing fields may be set to null/default
PUT /users/42
{
  "name": "John Doe",
  "email": "john@example.com",  // must re-send even if unchanged
  "role": "user",
  "active": true
}
// If you forget "active", it might be set to null!

// PATCH — send only what you want to change
PATCH /users/42
{
  "name": "John Doe"
  // email, role, active remain unchanged
}
```

#### Idempotency

```
PUT  is idempotent:  PUT /users/42 multiple times → same result
PATCH is NOT necessarily idempotent:
  PATCH /counter { "increment": 1 } called 3 times → counter += 3
  PATCH /user { "name": "John" } called 3 times → same result (it depends on the operation)
```

> [!tip] Interview answer template
> "PUT is a full replacement — you send the entire object, and the server replaces what it has. PATCH is surgical — you send only the fields you want to change. I prefer PATCH for most updates since it's more efficient and less error-prone than requiring clients to send the full object. PUT is useful for simple resources where you want guaranteed idempotency."

---

## HTTP status codes 🟡

> **Difficulty:** Medium | **Category:** HTTP

### One-sentence answer
HTTP status codes are 3-digit numbers in the server response that communicate the result of a request — grouped by hundreds: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error.

### Full answer

#### 1xx — Informational

| Code | Name | Use |
|---|---|---|
| 100 | Continue | Server received request headers, client should proceed |
| 101 | Switching Protocols | WebSocket upgrade response |

#### 2xx — Success

| Code | Name | Use |
|---|---|---|
| 200 | OK | Standard success (GET, PUT, PATCH) |
| 201 | Created | Resource created (POST) |
| 204 | No Content | Success with no body (DELETE, PATCH with no return) |
| 206 | Partial Content | Range request (video streaming) |

#### 3xx — Redirection

| Code | Name | Use |
|---|---|---|
| 301 | Moved Permanently | Permanent redirect (update bookmarks/SEO) |
| 302 | Found | Temporary redirect |
| 304 | Not Modified | Cache is valid — browser uses cached response |
| 307 | Temporary Redirect | Like 302 but preserves HTTP method |
| 308 | Permanent Redirect | Like 301 but preserves HTTP method |

#### 4xx — Client Errors

| Code | Name | Use |
|---|---|---|
| 400 | Bad Request | Invalid input / malformed request |
| 401 | Unauthorized | Not authenticated (send credentials) |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource doesn't exist |
| 405 | Method Not Allowed | HTTP method not supported |
| 409 | Conflict | State conflict (e.g. duplicate email) |
| 410 | Gone | Resource permanently deleted |
| 422 | Unprocessable Entity | Validation errors |
| 429 | Too Many Requests | Rate limiting |

#### 5xx — Server Errors

| Code | Name | Use |
|---|---|---|
| 500 | Internal Server Error | Unhandled exception on server |
| 501 | Not Implemented | Feature not yet implemented |
| 502 | Bad Gateway | Upstream server returned invalid response |
| 503 | Service Unavailable | Server down or overloaded |
| 504 | Gateway Timeout | Upstream server timed out |

> [!note] 401 vs 403
> **401 Unauthorized** = "Who are you? Please authenticate." (no/invalid credentials)
> **403 Forbidden** = "I know who you are, but you can't do this." (insufficient permissions)

> [!tip] Interview answer template
> "Status codes group by hundreds: 2xx = success, 3xx = redirect, 4xx = client's fault, 5xx = server's fault. The ones I use most: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized (not authenticated), 403 Forbidden (no permission), 404 Not Found, 422 Unprocessable Entity (validation), 429 Too Many Requests, 500 Server Error."

---

## Data transfer protocols (HTTP/TCP/SSH/FTP) 🔴

> **Difficulty:** Hard | **Category:** Networking

### One-sentence answer
These protocols operate at different network layers and serve different purposes: TCP is the transport layer foundation; HTTP is an application-layer protocol for web content transfer built on TCP; SSH provides encrypted remote access; and FTP is a legacy file transfer protocol.

### Full answer

#### OSI/TCP-IP model context

```
Application Layer:  HTTP, HTTPS, FTP, SSH, DNS, SMTP, WebSocket
Transport Layer:    TCP, UDP
Network Layer:      IP (IPv4, IPv6), ICMP
Data Link Layer:    Ethernet, Wi-Fi
```

#### Protocol comparison

| Protocol | Layer | Port(s) | Transport | Encrypted | Purpose |
|---|---|---|---|---|---|
| HTTP | Application | 80 | TCP | No | Web content transfer |
| HTTPS | Application | 443 | TCP | Yes (TLS) | Secure web content |
| FTP | Application | 20, 21 | TCP | No | File transfer |
| SFTP | Application | 22 | TCP | Yes (SSH) | Secure file transfer |
| SSH | Application | 22 | TCP | Yes | Remote shell access |
| DNS | Application | 53 | UDP (TCP for zone transfers) | No | Domain resolution |
| SMTP | Application | 25, 587 | TCP | Optional (TLS) | Email sending |
| TCP | Transport | — | — | No | Reliable data transport |
| UDP | Transport | — | — | No | Fast, unreliable transport |

#### HTTP

```http
# Request
GET /index.html HTTP/1.1
Host: example.com
Accept: text/html

# Response
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234

<!DOCTYPE html>...
```

#### SSH

```bash
# Remote shell access
ssh user@server.com -p 22

# Key-based auth (no password)
ssh -i ~/.ssh/id_ed25519 user@server.com

# SSH tunnel (port forwarding) — secure channel for other protocols
ssh -L 3306:localhost:3306 user@server.com  # forward MySQL port
```

#### FTP vs SFTP

```bash
# FTP — plain text, credentials visible on network
ftp ftp.example.com

# SFTP (SSH File Transfer Protocol) — encrypted, preferred
sftp user@server.com
sftp> put localfile.txt /remote/path/
sftp> get /remote/file.txt
```

> [!tip] Interview answer template
> "These protocols work at the application layer on top of TCP. HTTP is the stateless request-response protocol the web uses. SSH uses asymmetric encryption for secure remote access and tunneling. FTP is the legacy way to transfer files — it's unencrypted, so SFTP (FTP over SSH) or FTPS (FTP with TLS) are used instead. DNS is unique in that it uses UDP by default for speed, since a lookup is a single small request-response."

---

## HTTP vs HTTP/2 🔴

> **Difficulty:** Hard | **Category:** Networking / Performance
> **Reference:** [DigitalOcean — HTTP/1.1 vs HTTP/2](https://www.digitalocean.com/community/tutorials/http-1-1-vs-http-2-what-s-the-difference)

### One-sentence answer
HTTP/2 introduces binary framing, multiplexing (multiple requests over one connection), header compression, and server push (now effectively dead) — solving the performance bottlenecks of HTTP/1.1's text-based, one-request-at-a-time model.

### Full answer

#### HTTP/1.1 limitations

**1. Head-of-line blocking**
Only one request at a time per TCP connection. To work around this, browsers open 6–8 parallel TCP connections per origin.

**2. Verbose headers**
Headers are plain text and repeated in full for every request (User-Agent, Accept, cookies — often 700-800 bytes per request, uncompressed).

**3. No prioritization**
All requests are treated equally; the browser can't say "load the CSS first."

#### HTTP/2 improvements

**1. Binary framing**
HTTP/2 is binary (not text). Messages are split into **frames** (DATA, HEADERS, SETTINGS, PUSH_PROMISE) and multiplexed over a single TCP connection.

**2. Multiplexing**
Multiple requests and responses interleaved over one TCP connection — no head-of-line blocking at the application layer.

```
HTTP/1.1 (6 connections):          HTTP/2 (1 connection):
conn1: req1 → res1                  conn1: req1 + req2 + req3 + req4 + ...
conn2: req2 → res2                        → res1 + res2 + res3 (interleaved)
conn3: req3 → res3
...
```

**3. Header compression (HPACK)**
Headers are compressed using HPACK — a static table of common headers + Huffman encoding + differential encoding (only changed headers are sent).

**4. Stream prioritization**
Clients can assign priority weights and dependencies to streams — CSS before images, for example.

**5. Server Push**
Server can proactively send resources it knows the client will need.

```
Client: GET /index.html
Server: → /index.html + PUSH /styles.css + PUSH /app.js
// Server pushes CSS and JS without client requesting them
```

> [!warning] Server push is obsolete
> Chrome removed HTTP/2 server push in 2022 (Chrome 106) and other browsers never used it widely — it often pushed resources already in the cache. Use `103 Early Hints` with `Link: rel=preload` / `rel=preconnect` headers, or `<link rel="preload">`, instead.

#### Comparison table

| Feature | HTTP/1.1 | HTTP/2 |
|---|---|---|
| Format | Text | Binary |
| Connections | 6–8 per origin | 1 per origin |
| Multiplexing | No | Yes |
| Header compression | No | HPACK |
| Server push | No | In spec, but removed from Chrome (use 103 Early Hints) |
| Stream priority | No | Yes |
| TLS requirement | Optional | De facto required (browsers enforce) |

> [!note] HTTP/3
> HTTP/3 replaces TCP with **QUIC** (UDP-based). It eliminates TCP's head-of-line blocking entirely (a lost packet in TCP stalls the entire connection; in QUIC it only stalls that stream). HTTP/3 also has faster connection setup (0-RTT for known servers).

> [!tip] Interview answer template
> "HTTP/1.1 sends requests sequentially per connection, using text headers repeated every time — so browsers open 6+ connections to parallelize. HTTP/2 fixes this with binary multiplexing over one connection: requests and responses are interleaved as frames, headers are compressed via HPACK. Server push existed in the spec but was removed from Chrome — 103 Early Hints plus preload replaced it. The net effect is far fewer round trips and less bandwidth. HTTP/3 goes further by replacing TCP with QUIC to eliminate head-of-line blocking at the transport layer."

---

## WebSockets 🔴

> **Difficulty:** Hard | **Category:** Networking / Real-time
> **Reference:** [javascript.info/websocket](https://javascript.info/websocket)

### One-sentence answer
WebSocket is a communication protocol that provides a persistent, full-duplex (bidirectional) channel between client and server over a single TCP connection, enabling real-time data exchange without the overhead of repeated HTTP requests.

### Full answer

#### HTTP vs WebSocket

```
HTTP (request-response):
Client: → GET /messages (poll every second)
Server: ← { messages: [] }
Client: → GET /messages
Server: ← { messages: [{ text: "Hi" }] }

WebSocket (persistent, bidirectional):
Client: → [connect]
Server: ← "Hi there!"
Server: ← "New notification"
Client: → "Hello!"
// Both sides push messages at any time
```

#### WebSocket handshake

WebSocket starts as an HTTP request and upgrades:

```http
# Client request
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13

# Server response
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

After the 101 response, the connection is no longer HTTP — it's a WebSocket connection.

#### Client API

```javascript
const ws = new WebSocket('wss://chat.example.com/ws');
//                          ↑ wss = WebSocket Secure (TLS) — always use in production

ws.onopen = (event) => {
  console.log('Connected');
  ws.send(JSON.stringify({ type: 'join', room: 'general' }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};

ws.onerror = (error) => {
  console.error('WebSocket error:', error);
};

ws.onclose = (event) => {
  console.log('Disconnected:', event.code, event.reason);
  // Reconnect with exponential backoff
  setTimeout(reconnect, Math.min(1000 * 2 ** reconnectAttempts, 30000));
};

// Sending data
ws.send('Hello server!');
ws.send(JSON.stringify({ type: 'message', text: 'Hello' }));
ws.send(new ArrayBuffer(32)); // binary data

// Closing
ws.close(1000, 'Normal closure');

// Check state
console.log(ws.readyState);
// 0 = CONNECTING, 1 = OPEN, 2 = CLOSING, 3 = CLOSED
```

#### Server implementation (Node.js + ws library)

```javascript
const { WebSocketServer } = require('ws');
const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (ws, req) => {
  console.log('Client connected:', req.socket.remoteAddress);

  ws.on('message', (data) => {
    const message = JSON.parse(data.toString());

    // Broadcast to all connected clients
    wss.clients.forEach(client => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(JSON.stringify({
          type: 'message',
          text: message.text,
          timestamp: Date.now()
        }));
      }
    });
  });

  ws.on('close', () => {
    console.log('Client disconnected');
  });

  // Heartbeat to detect dead connections
  ws.isAlive = true;
  ws.on('pong', () => { ws.isAlive = true; });
});

// Ping all clients every 30s, terminate unresponsive ones
setInterval(() => {
  wss.clients.forEach(ws => {
    if (!ws.isAlive) return ws.terminate();
    ws.isAlive = false;
    ws.ping();
  });
}, 30000);
```

#### WebSocket vs alternatives

| Feature | WebSocket | HTTP polling | Server-Sent Events (SSE) |
|---|---|---|---|
| Direction | Bidirectional | Client → Server only | Server → Client only |
| Latency | Very low | High (poll interval) | Low |
| Connection | Persistent | New per request | Persistent |
| Protocol | ws:// / wss:// | http:// / https:// | http:// / https:// |
| HTTP/2 support | Limited | Yes | Yes (HTTP/2 SSE) |
| Auto-reconnect | No (manual) | N/A | Yes (built-in) |
| Use case | Chat, gaming, collab | Simple updates | Notifications, feeds |

> [!tip] Interview answer template
> "WebSocket upgrades an HTTP connection to a persistent, full-duplex channel — both sides can push messages at any time without a new request. The handshake is HTTP; after the 101 upgrade, it's raw frames over TCP. It's the right choice for chat, collaborative editing, live dashboards, and multiplayer games. For server-only push (notifications, live feeds), SSE is simpler and works better with HTTP/2."
