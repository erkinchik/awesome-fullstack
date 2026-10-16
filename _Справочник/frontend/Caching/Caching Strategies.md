> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».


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
      const copy = res.clone(); // clone before the body is consumed
      // keep the SW alive until the cache write finishes
      event.waitUntil(caches.open("cache-v1").then((cache) => cache.put(request, copy)));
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

    const networkPromise = fetch(request).then(async (res) => {
      await cache.put(request, res.clone());
      return res;
    });

    // without waitUntil the SW may be stopped before the background update completes
    event.waitUntil(networkPromise.catch((err) => console.warn("[SW] revalidate failed:", request.url, err)));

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

- Custom cache stores (e.g., a timestamp header on the cached `Response`, or `indexedDB`)

### 🛠 Example:

```js
const TTL = 5 * 60 * 1000; // 5 minutes
// The timestamp is stored with the cached response itself: SW globals (e.g. a Map)
// are lost whenever the browser stops an idle service worker.

event.respondWith(
  caches.open("ttl-demo").then(async (cache) => {
    const cached = await cache.match(request);
    const now = Date.now();
    const cachedAt = Number(cached?.headers.get("sw-cached-at") ?? 0);

    if (cached && now - cachedAt < TTL) {
      return cached;
    }

    const res = await fetch(request);
    const headers = new Headers(res.headers);
    headers.set("sw-cached-at", String(now));
    const body = await res.clone().blob();
    event.waitUntil(
      cache.put(request, new Response(body, { status: res.status, statusText: res.statusText, headers }))
    );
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