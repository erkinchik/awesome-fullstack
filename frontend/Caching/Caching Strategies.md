
Effective caching improves performance, user experience, and offline capabilities. Below are popular caching strategies and their practical implementations.

---

## 1. 🧊 Cache-first (Static-first)

> Try the cache first. If not found, go to the network.

### ✅ Pros:
- Very fast (served from cache)
- Great for static assets

### ❌ Cons:
- Can show outdated data

### 📦 Use cases:
- Fonts, icons, CSS
- App shell (SPA)

### 🛠 Example:
```ts
event.respondWith(
  caches.match(request).then((cached) => {
    return cached || fetch(request);
  })
);
```

## 2. 🔄 Network-first

> Try network first. If fails, fallback to cache.

### ✅ Pros:

- Always tries fresh data

### ❌ Cons:

- Slower, requires fallback logic

### 📦 Use cases:

- Dynamic APIs
    
- News feeds

### 🛠 Example:



```js
event.respondWith(
  fetch(request)
    .then((res) => {
      caches.open("cache-v1").then((cache) => cache.put(request, res.clone()));
      return res;
    })
    .catch(() => caches.match(request))
);
```

## 3. ♻️ Stale-While-Revalidate (SWR)

> Serve cached version **immediately**, and in background, fetch fresh and update cache.

### ✅ Pros:

- Fast + fresh
    
- Ideal for user interfaces (React, SWR lib)

### ❌ Cons:

- Might show stale data briefly

### 📦 Use cases:

- Dashboards
    
- Profile data
    
- React with `swr` or `react-query`

### 🛠 Example:

```js
event.respondWith(
  caches.open("swr-demo").then(async (cache) => {
    const cached = await cache.match(request);

    const networkPromise = fetch(request).then((res) => {
      cache.put(request, res.clone());
      return res;
    });

    return cached || networkPromise;
  })
);
```

## 4. 🕓 TTL (Time-To-Live)

> Manually expire cached entries after a certain time.

### ✅ Pros:

- Keeps data fresh

### ❌ Cons:

- Needs timestamp tracking logic

### 📦 Use cases:

- Custom cache stores (e.g., `Map`, `indexedDB`)

### 🛠 Example:

```js
const TTL = 5 * 60 * 1000; // 5 minutes
const timestamps = new Map();

event.respondWith(
  caches.open("ttl-demo").then(async (cache) => {
    const cached = await cache.match(request);
    const now = Date.now();

    if (cached && now - (timestamps.get(request.url) || 0) < TTL) {
      return cached;
    }

    const res = await fetch(request);
    cache.put(request, res.clone());
    timestamps.set(request.url, now);
    return res;
  })
);
```

## 5. 🧾 ETag + 304 (Server-side validation)

> Browser sends `If-None-Match`, server responds `304` if data unchanged.

### ✅ Pros:

- Smart validation without full download
    
- Server-controlled

### ❌ Cons:

- Requires server support

### 📦 Use cases:

- REST APIs
    
- Static JSON files

### 🛠 Flow:

```pgsql
Client: GET /data.json + If-None-Match: "abc123"
Server: 304 Not Modified
```

## 6. 🆕 Versioned Cache + Activation Cleanup

> Store version in cache name and delete outdated caches on `activate`.

### 📦 Use cases:

- Updating static assets between deploys

### 🛠 Example:

```js
const CURRENT_CACHE = "cache-v2";

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(
        keys
          .filter((key) => key !== CURRENT_CACHE)
          .map((key) => caches.delete(key))
      )
    )
  );
});
```

## 🧰 Summary Table

|Strategy|Speed|Freshness|Offline|Use Case|
|---|---|---|---|---|
|Cache-first|⭐⭐⭐⭐|⭐|✅|Fonts, images, shell|
|Network-first|⭐⭐|⭐⭐⭐⭐|✅|APIs, dynamic data|
|Stale-While-Revalidate|⭐⭐⭐⭐|⭐⭐⭐|✅|React, UI data|
|TTL|⭐⭐⭐|⭐⭐⭐|✅|Custom client cache|
|ETag (304)|⭐⭐|⭐⭐⭐⭐|❌|Server-controlled|
|Versioned cache cleanup|N/A|⭐⭐⭐⭐|✅|Deployment asset updates|