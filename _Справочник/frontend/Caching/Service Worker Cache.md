> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».


> Service Workers allow you to intercept network requests and cache responses manually using the **Cache API**, giving you full control over what, when, and how data is cached.

---

## 🧠 What is a Service Worker?

- A **background script** that acts like a proxy between your web app and the network.
- Can **intercept fetch requests**, **serve cached responses**, and **sync data** in the background.
- Runs **separately from the main thread**, doesn’t block rendering.

---

## 🔁 Cache API vs HTTP Caching

| Feature               | HTTP Cache                     | Service Worker Cache (Cache API)     |
|------------------------|-------------------------------|---------------------------------------|
| **Controlled by**      | Server via headers            | Developer via JS                     |
| **Storage location**   | Memory/Disk (browser-managed) | CacheStorage (origin-specific)       |
| **Granular control**   | ❌ Limited                    | ✅ Full control                       |
| **Versioning**         | ❌ Complex                    | ✅ Easy to implement with keys        |
| **Offline support**    | ❌ No                         | ✅ Yes                                |

---

## 🔨 Installing a Service Worker

```js
// In your main JS (e.g., index.js)
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
    .then(() => console.log('✅ Service Worker registered'))
    .catch(console.error);
}
```

## 📦 Sample Service Worker (sw.js)

```js
const CACHE_NAME = 'my-cache-v1';
const URLS_TO_CACHE = [
  '/',
  '/index.html',
  '/styles.css',
  '/script.js',
  'https://rickandmortyapi.com/api/character/1'
];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME).then(cache => cache.addAll(URLS_TO_CACHE))
  );
});

// Serve from cache first, then fetch and update cache
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(response => {
      if (response) return response; // Serve from cache

      // Otherwise fetch and optionally cache
      return fetch(event.request).then(networkResponse => {
        return caches.open(CACHE_NAME).then(cache => {
          // Clone response so it can be consumed twice
          cache.put(event.request, networkResponse.clone());
          return networkResponse;
        });
      });
    })
  );
});
```

## ⚠️ Gotchas and Best Practices

- **Don't cache everything** — cache only static or frequently used assets.
    
- **Use versioned cache names** (`my-cache-v2`) and delete old caches:

```js
self.addEventListener('activate', event => {
  const whitelist = [CACHE_NAME];
  event.waitUntil(
    caches.keys().then(keys =>
      Promise.all(keys.map(key => {
        if (!whitelist.includes(key)) return caches.delete(key);
      }))
    )
  );
});
```

 - Always `clone()` responses when storing in Cache API — streams can only be read once.

## 📶 Offline Support

Once a response is cached using the Cache API, it’s available **even when the user is offline**. You can:

- Serve a fallback offline page
    
- Show cached data for APIs (like a profile or post list)
    
- Combine with IndexedDB for more complex caching

## 💡 Real Use Cases

|Use Case|Description|
|---|---|
|Offline-first apps|Serve cached app shell + dynamic data offline|
|PWA|Add to home screen, instant startup|
|Fast repeat visits|Cache assets and API responses for reuse|
|Background sync|Retry failed requests when back online|

## ⚙️ Example:

#### 🧩 HTML
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>SW Cache Example</title>
</head>
<body>
  <button onclick="getData()">Get Post</button>
  <button onclick="prev()">prev</button>
  <button onclick="inc()">next</button>
  <pre id="output"></pre>

  <script>
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('sw.js')
        .then(() => console.log('✅ Service Worker Registered'))
        .catch(console.error);
    }

	const inc =() => {
		num++;
		getData();
	}

  
	const prev =() => {
		num--;
		getData();
	}

    async function getData() {
      const num = 1;
	  const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${num}`);
      const data = await res.json();
      document.getElementById('output').textContent = JSON.stringify(data, null, 2);
    }
  </script>
</body>
</html>
```

#### ⚙️ Service Worker (sw.js)
```js
const CACHE_NAME = "frontend-api-cache-v2";

self.addEventListener("fetch", (event) => {
  const { request } = event;

  const isTarget = request.url.includes("jsonplaceholder.typicode.com");

  if (isTarget) {
    event.respondWith(
      caches.open(CACHE_NAME).then(async (cache) => {
        const cached = await cache.match(request);
        if (cached) {
          console.log("[SW] Serving from cache:", request.url);
          return cached;
        }

        return fetch(request).then((res) => {
          cache.put(request, res.clone());
          console.log("[SW] Cached:", request.url);
          return res;
        });
      })
    );
  }
});
```

## 🔍 How It Works — Line by Line

- Unique name for your cache. Useful for versioning.
```js
const CACHE_NAME = "frontend-api-cache-v2";
```

- Service Worker intercepts every network request.
```js
self.addEventListener("fetch", (event) => {
  const { request } = event;
```

- Only cache responses from a specific API.
```js
  const isTarget = request.url.includes("jsonplaceholder.typicode.com");
```

- - If the request is in the cache → return it.
    
- If not, fetch it and store it.
```js
  if (isTarget) {
    event.respondWith(
      caches.open(CACHE_NAME).then(async (cache) => {
        const cached = await cache.match(request);
        ...
```

- The response is **cloned** before caching, because `Response` can only be consumed once.
```js
        return fetch(request).then((res) => {
          cache.put(request, res.clone());
          return res;
        });
```

## 🔑 Inspecting Cached Data (optional helper)

```js
caches.open(CACHE_NAME).then(async (cache) => {
  const requests = await cache.keys();

  for (const request of requests) {
    const response = await cache.match(request);
    const cloned = response.clone();
    const contentType = cloned.headers.get("content-type");

    if (contentType?.includes("application/json")) {
      const data = await cloned.json();
      console.log("📦 Cached JSON data:", data);
    }
  }
});
```

