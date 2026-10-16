> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».


Caching is a critical concept in web performance. It allows browsers to store previously fetched resources so they can be reused without re-downloading them from the network.

---

## 🧠 Why Caching Matters

- ⚡ Faster load times (no need to fetch everything again)
- 🔌 Reduces server load and bandwidth usage
- 📶 Provides offline access to resources
- ✅ Enhances user experience with snappier interactions

---

## 🔄 Types of Caching in Browsers

### 1. 🗂️ [[HTTP Cache]] (Browser Cache)

- **Location**: Managed by the browser
- **Used for**: Static assets like images, scripts, stylesheets
- **Controlled by**: Response headers from the server

#### Common Headers:

| Header              | Purpose                                                      |
|---------------------|--------------------------------------------------------------|
| `Cache-Control`     | Defines how and for how long the resource can be cached      |
| `Expires`           | Date after which the resource is considered stale            |
| `ETag`              | Identifier for cache validation                              |
| `Last-Modified`     | Timestamp for validating if the resource has changed         |

#### `Cache-Control` examples:

```http
Cache-Control: no-store               # Never cache
Cache-Control: no-cache               # Must revalidate
Cache-Control: max-age=3600           # Cache for 1 hour
Cache-Control: public, max-age=31536000, immutable  # Cache forever
```

### 2. 📦 [[Service Worker Cache]]

- **Location**: JavaScript-controlled caching layer (in the browser)
    
- **Used for**: Full offline capabilities, fine-grained control
    
- **Controlled by**: Your service worker script (`sw.js`)



```js
self.addEventListener('fetch', (event) => {   
	event.respondWith(     
		caches.match(event.request).then((cachedResponse) => {       
			return cachedResponse || fetch(event.request);     
	    })   
	); 
});
```


- Can cache HTML, API responses, images, and more
    
- Fully programmable: e.g. stale-while-revalidate, cache-first, network-first

### 3. 📜 **Memory Cache**

- Short-lived, in-RAM storage
    
- **Very fast**, but cleared when tab is closed or memory is needed
    
- Used for recently accessed resources — may skip even disk cache

### 4. 💾 **IndexedDB / LocalStorage / SessionStorage**

|API|Persistent?|Size Limit|Use Case|
|---|---|---|---|
|`LocalStorage`|✅ (until cleared)|~5MB|Small key/value pairs, sync|
|`SessionStorage`|❌ (per tab)|~5MB|Per-tab temporary storage|
|`IndexedDB`|✅ (persistent)|100MB+|Complex structured data, offline-first apps|

Note: These are not part of HTTP cache but **used for app-level caching**.

## 🔍 Cache Validation

When a resource is expired or marked `no-cache`, browser may still check:

- **ETag**: Server responds with `304 Not Modified` if tag matches
    
- **Last-Modified**: Server compares timestamp

``` bash
If-None-Match: "abc123"
→ 304 Not Modified
```

## 📦 [[Caching Strategies]]

| Strategy                   | Description                      | Use Case                         |
| -------------------------- | -------------------------------- | -------------------------------- |
| **Cache-first**            | Try cache → fallback to network  | Static assets, fonts             |
| **Network-first**          | Try network → fallback to cache  | Dynamic content, user data       |
| **Stale-while-revalidate** | Show cache → fetch in background | Combines speed + freshness       |
| **No-cache**               | Always fetch from network        | Highly dynamic or sensitive data |
## ⚠️ Cache Pitfalls

- ❌ Caching HTML can break content freshness
    
- ❌ Over-aggressive `Cache-Control` can prevent critical updates
    
- ❌ Misconfigured service workers can show stale pages forever

## 📊 How to Inspect Cache in Chrome DevTools

1. Open DevTools → Network tab
    
2. Reload page → check **Size** and **Status** columns
    
3. Look for:
    
    - `from disk cache`
        
    - `from memory cache`
        
    - `200` vs `304` statuses
        
4. Use **Application → Cache Storage / IndexedDB** to explore service worker caches


## 🧪 Tips for Better Caching

- Set far-future expiration (`max-age`) for assets with **fingerprints**  
    Example: `main.6c8b9a1.js`
    
- Use `immutable` for files that **never change**
    
- Avoid caching HTML unless using service workers carefully
    
- Use `Cache-Control: no-store` for sensitive API responses (e.g. user auth)

## ✅ Summary

- Caching improves speed, performance, and offline access
    
- Use the **right cache for the right use case**
    
- Leverage headers like `Cache-Control`, `ETag`, and service workers
    
- Monitor caching behavior using browser DevTools