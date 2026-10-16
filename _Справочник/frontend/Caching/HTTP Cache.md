> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».



> Learn how the browser caches HTTP responses, how servers control it, and how you can inspect and optimize it.

---

## ✅ What Is HTTP Caching?

HTTP caching allows **browsers to store responses** (HTML, JS, CSS, JSON, images, etc.) **to avoid unnecessary network requests** and speed up subsequent loads.

---

## 🔧 Key HTTP Headers for Caching

| Header         | Purpose                                                       |
|----------------|---------------------------------------------------------------|
| `Cache-Control`| Defines **how, when, and for how long** the resource is cached |
| `Expires`      | Legacy alternative to `Cache-Control`, defines expiration time |
| `ETag`         | A unique fingerprint of the response content                   |
| `Last-Modified`| Timestamp of the last change to the resource                  |
| `Vary`         | Defines request headers that affect the response (e.g., `Accept-Encoding`) |

---

## 📦 Common Cache-Control Directives

```http
Cache-Control: public, max-age=3600
```

|Directive|Meaning|
|---|---|
|`public`|Response may be cached by **any cache** (browser, CDN, etc.)|
|`private`|Response is **user-specific**; only the browser may cache it|
|`no-cache`|Can be cached, but must be revalidated on every request (uses ETag)|
|`no-store`|**Do not cache at all** — sensitive data|
|`max-age=3600`|Resource is fresh for **3600 seconds (1 hour)**|
|`immutable`|Resource **won’t change**, skip revalidation until expiration|
## 🔁 Revalidation with ETag / Last-Modified

When the resource expires, the browser may send a **conditional request**:

```http
If-None-Match: "abc123" ← based on ETag If-Modified-Since: Tue, 07 Jul 2025 10:00:00 GMT`

If the resource has **not changed**, the server replies:

304 Not Modified

⏩ The browser **reuses the cached version** (saves bandwidth and time).
```

## 🔍 Real Example: Rick & Morty API

```js
const url = 'https://rickandmortyapi.com/api/character/1';

fetch(url)
  .then(res => {
    console.log('Status:', res.status);
    console.log('Headers:', [...res.headers.entries()]);
    return res.json();
  })
  .then(data => {
    console.log('Character:', data.name);
  });
```

### Example Response Headers:

```http
cache-control: max-age=259200
expires: Fri, 11 Jul 2025 08:12:26 GMT
content-type: application/json; charset=utf-8
```

✅ Means the response can be cached **for 3 days** (259200 seconds).  
On next load, the browser may **not make a request at all**.

## 🧪 Forcing Manual Revalidation with ETag

```js
fetch(url)
  .then(res => {
    const etag = res.headers.get('etag');
    return fetch(url, {
      headers: { 'If-None-Match': etag }
    });
  })
  .then(res => {
    if (res.status === 304) {
      console.log('✅ Not Modified - Used cache');
    } else {
      return res.json().then(console.log);
    }
  });
```

