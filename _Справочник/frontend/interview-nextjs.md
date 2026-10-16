> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Next.js]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Next.js Interview Prep

> [!important]
> This file covers core Next.js rendering strategies, routing, optimization patterns, and built-in components — everything you need for a frontend interview focused on Next.js.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#1. Client Side Rendering (CSR) 🟢\|Client Side Rendering (CSR)]] | 🟢 Easy |
| 2 | [[#2. Server Side Rendering (SSR) 🟡\|Server Side Rendering (SSR)]] | 🟡 Medium |
| 3 | [[#3. Static Site Generation (SSG) 🟡\|Static Site Generation (SSG)]] | 🟡 Medium |
| 4 | [[#4. Next.js Routing: Pages Directory vs App Directory 🔴\|Next.js Routing: Pages vs App Directory]] | 🔴 Hard |
| 5 | [[#5. Prefetching 🟡\|Prefetching]] | 🟡 Medium |
| 6 | [[#6. Lazy Loading for Pages 🟡\|Lazy Loading for Pages]] | 🟡 Medium |
| 7 | [[#7. Minification 🟢\|Minification]] | 🟢 Easy |
| 8 | [[#8. Bundle Splitting 🟡\|Bundle Splitting]] | 🟡 Medium |
| 9 | [[#9. Built-in Components (Image, Link, Head, Script) 🟢\|Built-in Components]] | 🟢 Easy |
| — | [[#Bonus: CSR vs SSR vs SSG vs ISR Comparison Table\|Bonus: CSR vs SSR vs SSG vs ISR]] | — |
| — | [[#Bonus: When to Use Each Rendering Strategy\|Bonus: When to Use Each Strategy]] | — |
| — | [[#Bonus: App Router vs Pages Router Differences\|Bonus: App Router vs Pages Router]] | — |
| — | [[#Bonus: Server Components vs Client Components\|Bonus: Server vs Client Components]] | — |
| — | [[#Bonus: getServerSideProps vs getStaticProps vs getStaticPaths\|Bonus: getServerSideProps vs getStaticProps]] | — |

---

## 1. Client Side Rendering (CSR) 🟢

> [!tip] Reference
> https://www.patterns.dev/react/client-side-rendering/

### What it is

Client Side Rendering means the browser downloads a minimal HTML shell, then JavaScript runs in the browser to fetch data and render the full UI. The server sends essentially an empty `<div id="root"></div>` and a JS bundle.

### How it works

1. Browser requests a page
2. Server responds with a bare HTML file + JS bundle link
3. Browser downloads and parses the JS
4. React hydrates and renders components
5. Components fetch data (via `useEffect`, React Query, SWR, etc.)
6. UI updates once data arrives

### Code Example

```jsx
// pages/dashboard.jsx (Pages Router — CSR with useEffect)
import { useState, useEffect } from 'react'

export default function Dashboard() {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch('/api/dashboard')
      .then(res => res.json())
      .then(json => {
        setData(json)
        setLoading(false)
      })
  }, [])

  if (loading) return <p>Loading...</p>
  return <div>{data.title}</div>
}
```

```jsx
// app/dashboard/page.jsx (App Router — CSR with 'use client')
'use client'
import { useState, useEffect } from 'react'

export default function Dashboard() {
  const [data, setData] = useState(null)

  useEffect(() => {
    fetch('/api/dashboard')
      .then(res => res.json())
      .then(setData)
  }, [])

  return <div>{data ? data.title : 'Loading...'}</div>
}
```

### Pros and Cons

| Pros | Cons |
|------|------|
| Rich interactivity after load | Poor initial SEO (empty HTML) |
| Cheap server — no per-request rendering | Slow Time to First Meaningful Paint |
| Great for auth-gated, dynamic dashboards | Requires JS to be enabled |
| Subsequent navigation is instant | Large JS bundles slow startup |

> [!warning]
> CSR is bad for SEO-sensitive pages. Search engines may not execute JS, so your content won't be indexed.

> [!tip] Interview Answer Template
> "CSR means rendering happens entirely in the browser. The server sends a minimal HTML shell, then JavaScript fetches data and builds the UI client-side. It's great for authenticated dashboards where SEO doesn't matter and interactivity is high, but it leads to slower initial loads and poor SEO for public-facing content."

---

## 2. Server Side Rendering (SSR) 🟡

> [!tip] Reference
> https://www.patterns.dev/react/server-side-rendering/

### What it is

SSR renders the full HTML on the server for **every incoming request**. The browser receives complete, ready-to-display HTML, then React "hydrates" it — attaching event listeners to the already-rendered DOM.

### How it works

1. User requests a page
2. Server runs React, fetches data, produces HTML string
3. Full HTML is sent to the browser
4. Browser displays the page immediately (fast FCP)
5. React bundle downloads in background
6. React hydrates — the page becomes interactive

### Code Example

```jsx
// pages/product/[id].jsx — Pages Router (getServerSideProps)
export async function getServerSideProps(context) {
  const { id } = context.params
  const res = await fetch(`https://api.example.com/products/${id}`)
  const product = await res.json()

  return {
    props: { product },
    // notFound: true  — returns 404 page
    // redirect: { destination: '/login' }
  }
}

export default function ProductPage({ product }) {
  return (
    <article>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </article>
  )
}
```

```jsx
// app/product/[id]/page.jsx — App Router (async Server Component)
async function getProduct(id) {
  const res = await fetch(`https://api.example.com/products/${id}`, {
    cache: 'no-store', // Equivalent to SSR — no caching
  })
  return res.json()
}

export default async function ProductPage({ params }) {
  const { id } = await params // Next.js 15+: params is a Promise
  const product = await getProduct(id)

  return (
    <article>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </article>
  )
}
```

> [!important]
> In the App Router, `cache: 'no-store'` on a `fetch` call opts the route into SSR behavior. This is the modern equivalent of `getServerSideProps`.

### Pros and Cons

| Pros | Cons |
|------|------|
| Great SEO — full HTML for crawlers | Higher server load (renders per request) |
| Fast First Contentful Paint (FCP) | Slower TTFB than static pages |
| Always fresh data | No CDN caching for HTML |
| Works without JS enabled | Hydration mismatch risk |

> [!tip] Interview Answer Template
> "SSR renders the full HTML on the server on every request. It's ideal for pages that need fresh data and good SEO — like e-commerce product pages or news articles. The tradeoff is higher server costs and slower TTFB compared to static pages, because you can't cache the HTML on a CDN."

---

## 3. Static Site Generation (SSG) 🟡

> [!tip] Reference
> https://www.patterns.dev/react/static-rendering/

### What it is

SSG pre-renders pages at **build time**. The HTML is generated once, stored as a static file, and served from a CDN on every request. It's the fastest possible delivery — no server rendering per request.

### How it works

1. `next build` runs
2. Next.js calls `getStaticProps` (Pages Router) or renders the route at build time (App Router) — routes that use no request-time APIs (`cookies()`, `headers()`, `searchParams`) are prerendered; since Next.js 15 `fetch` is **not** cached by default, so opt in with `cache: 'force-cache'` or `next: { revalidate }`
3. HTML files are generated for each page
4. Files are deployed to CDN
5. Every user gets the same cached HTML instantly

### Code Example

```jsx
// pages/blog/[slug].jsx — Pages Router
export async function getStaticPaths() {
  const res = await fetch('https://api.example.com/posts')
  const posts = await res.json()

  return {
    paths: posts.map(post => ({ params: { slug: post.slug } })),
    fallback: false,      // 404 for unknown slugs
    // fallback: 'blocking' — SSR unknown slugs on first request, then cache
    // fallback: true       — show loading state, render in background
  }
}

export async function getStaticProps({ params }) {
  const res = await fetch(`https://api.example.com/posts/${params.slug}`)
  const post = await res.json()

  return {
    props: { post },
    revalidate: 60, // ISR — regenerate every 60 seconds
  }
}

export default function BlogPost({ post }) {
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>
}
```

```jsx
// app/blog/[slug]/page.jsx — App Router
export async function generateStaticParams() {
  const posts = await fetch('https://api.example.com/posts').then(r => r.json())
  return posts.map(post => ({ slug: post.slug }))
}

export default async function BlogPost({ params }) {
  const { slug } = await params // Next.js 15+: params is a Promise
  const post = await fetch(`https://api.example.com/posts/${slug}`, {
    next: { revalidate: 60 }, // ISR
  }).then(r => r.json())

  return <article><h1>{post.title}</h1></article>
}
```

> [!tip]
> ISR (Incremental Static Regeneration) is SSG + a `revalidate` time. After the interval, the next request triggers a background re-render, and future requests get the fresh version — without a full rebuild.

### Pros and Cons

| Pros | Cons |
|------|------|
| Fastest TTFB — served from CDN | Stale data until next rebuild/revalidation |
| Excellent SEO | Build time grows with page count |
| Cheap hosting | Not suitable for highly dynamic data |
| Scales infinitely with CDN | |

> [!tip] Interview Answer Template
> "SSG pre-renders HTML at build time. Every user gets the same cached HTML served from a CDN, making it the fastest delivery method. It's perfect for blogs, marketing pages, and documentation. For dynamic content, you can layer ISR on top — adding a `revalidate` timer so pages auto-regenerate in the background."

---

## 4. Next.js Routing: Pages Directory vs App Directory 🔴

### Overview

Next.js has two routing systems. The **Pages Router** (stable since v1) is file-system based with `pages/`. The **App Router** (stable in Next.js 13.4) uses `app/` and introduces React Server Components as the default.

### Pages Router

```
pages/
  index.jsx          → /
  about.jsx          → /about
  blog/
    index.jsx        → /blog
    [slug].jsx       → /blog/:slug
    [...slug].jsx    → /blog/* (catch-all)
  api/
    users.js         → /api/users (API Route)
```

```jsx
// pages/blog/[slug].jsx
import { useRouter } from 'next/router'

export default function Post() {
  const router = useRouter()
  const { slug } = router.query  // Available after hydration

  return <div>Post: {slug}</div>
}
```

### App Router

```
app/
  layout.jsx         → Root layout (required)
  page.jsx           → /
  about/
    page.jsx         → /about
  blog/
    layout.jsx       → Nested layout for /blog/*
    page.jsx         → /blog
    [slug]/
      page.jsx       → /blog/:slug
  (marketing)/       → Route group — no URL segment
    landing/
      page.jsx       → /landing
  @modal/            → Parallel route slot
    page.jsx
  route.js           → API Route Handler
```

```jsx
// app/blog/[slug]/page.jsx
import { notFound } from 'next/navigation'

export default async function Post({ params, searchParams }) {
  const { slug } = await params  // Next.js 15+: params and searchParams are Promises

  const post = await fetch(`/api/posts/${slug}`).then(r => r.json())
  if (!post) notFound()

  return <article><h1>{post.title}</h1></article>
}
```

### Key Differences

| Feature | Pages Router | App Router |
|---------|-------------|------------|
| Default component type | Client Component | **Server Component** |
| Data fetching | `getServerSideProps`, `getStaticProps` | `async/await` in components |
| Layouts | `_app.jsx`, manual wrapping | `layout.jsx` — nested, persistent |
| Loading states | Manual | `loading.jsx` (automatic Suspense) |
| Error boundaries | `_error.jsx` | `error.jsx` (per-segment) |
| Parallel routes | Not supported | `@slot` convention |
| Intercepting routes | Not supported | `(.)folder` convention |
| Streaming | Limited | First-class (Suspense) |
| Route handlers | `pages/api/*` | `app/*/route.js` |
| Middleware | `middleware.js` | `middleware.js` → renamed to `proxy.ts` in Next.js 16 (Node.js runtime by default) |

> [!important]
> In the App Router, all components are **Server Components by default**. To use hooks, browser APIs, or event listeners, you must add `'use client'` at the top of the file. This directive makes the component and all its imports render on the client.

> [!warning]
> You cannot use `useRouter` from `next/router` in the App Router. Use `useRouter`, `usePathname`, `useSearchParams` from `next/navigation` instead.

```jsx
// App Router navigation
'use client'
import { useRouter, usePathname, useSearchParams } from 'next/navigation'

export function NavButton() {
  const router = useRouter()
  const pathname = usePathname()

  return (
    <button onClick={() => router.push('/about')}>
      Current: {pathname}
    </button>
  )
}
```

### Special Files in App Router

| File | Purpose |
|------|---------|
| `page.jsx` | UI for a route segment |
| `layout.jsx` | Shared UI — persists across navigation |
| `loading.jsx` | Instant loading state (Suspense boundary) |
| `error.jsx` | Error boundary for the segment |
| `not-found.jsx` | Rendered when `notFound()` is called |
| `route.js` | API endpoint (GET, POST, etc.) |
| `template.jsx` | Like layout but re-mounts on navigation |
| `proxy.ts` (`middleware.js` before Next.js 16) | Runs before request is processed |

> [!tip] Interview Answer Template
> "The Pages Router is the classic Next.js system — every file in `pages/` maps to a route, data is fetched via `getServerSideProps` or `getStaticProps`, and all components are client-rendered by default. The App Router, introduced in Next.js 13, uses `app/` and makes Server Components the default. It introduces nested layouts via `layout.jsx`, file-based loading/error states, and replaces the old data fetching functions with `async/await` directly in components. The App Router is the future of Next.js and supports more granular control over what runs on the server vs client."

---

## 5. Prefetching 🟡

> [!tip] Reference
> https://www.patterns.dev/vanilla/prefetch/

### What it is

Prefetching loads resources (pages, data, assets) **before the user navigates** to them. Next.js does this automatically for `<Link>` components that are visible in the viewport.

### How Next.js Prefetches

**Pages Router:**
- `<Link>` components that enter the viewport automatically prefetch the linked page's JS chunks
- Controlled with `prefetch={false}` to disable
- Happens only in production (`next start`), not `next dev`

**App Router:**
- Static segments are prefetched immediately when the `<Link>` is visible
- Dynamic segments prefetch up to the nearest `loading.jsx` boundary
- Uses `router.prefetch('/path')` for manual prefetching

```jsx
// Pages Router — Link with prefetch control
import Link from 'next/link'

export default function Nav() {
  return (
    <nav>
      {/* Prefetched automatically when in viewport */}
      <Link href="/about">About</Link>

      {/* Disable prefetching for heavy pages */}
      <Link href="/heavy-report" prefetch={false}>
        Annual Report
      </Link>
    </nav>
  )
}
```

```jsx
// App Router — manual programmatic prefetch
'use client'
import { useRouter } from 'next/navigation'

export function HoverPrefetch({ href, children }) {
  const router = useRouter()

  return (
    <a
      href={href}
      onMouseEnter={() => router.prefetch(href)}
      onClick={e => {
        e.preventDefault()
        router.push(href)
      }}
    >
      {children}
    </a>
  )
}
```

> [!tip]
> For prefetching data (not just JS), use libraries like React Query or SWR which support prefetching API responses into their cache before navigation.

> [!warning]
> Prefetching consumes bandwidth. On slow connections or mobile, consider disabling it for large pages with `prefetch={false}`.

> [!tip] Interview Answer Template
> "Next.js automatically prefetches pages linked via the `<Link>` component when they become visible in the viewport. In production, this means users experience nearly instant navigation because the JS chunks for the destination page are already downloaded. You can disable it with `prefetch={false}` for heavy pages, or trigger it programmatically with `router.prefetch()` — for example, on hover."

---

## 6. Lazy Loading for Pages 🟡

> [!tip] Reference
> https://nextjs.org/docs/app/guides/lazy-loading

### What it is

Lazy loading defers loading a component's JavaScript until it's actually needed. This reduces the initial bundle size and speeds up page load.

### Two approaches in Next.js

**1. `next/dynamic` — for components**

```jsx
import dynamic from 'next/dynamic'

// Basic lazy load — component JS loads when it's about to render
const HeavyChart = dynamic(() => import('./HeavyChart'))

// With custom loading state
const Modal = dynamic(() => import('./Modal'), {
  loading: () => <div>Loading modal...</div>,
})

// Disable SSR — loads only in browser (useful for browser-only libs)
const MapWidget = dynamic(() => import('./MapWidget'), {
  ssr: false,
})

// Named export
const BarChart = dynamic(() =>
  import('./charts').then(mod => mod.BarChart)
)

export default function Dashboard() {
  const [showModal, setShowModal] = useState(false)

  return (
    <div>
      <HeavyChart />
      {showModal && <Modal />}  {/* Only loads when showModal is true */}
    </div>
  )
}
```

**2. React `lazy` + `Suspense` (App Router)**

```jsx
// app/dashboard/page.jsx
import { lazy, Suspense } from 'react'

const HeavyChart = lazy(() => import('./HeavyChart'))

export default function DashboardPage() {
  return (
    <Suspense fallback={<div>Loading chart...</div>}>
      <HeavyChart />
    </Suspense>
  )
}
```

> [!important]
> `next/dynamic` is essentially a wrapper around React's `lazy` + `Suspense` with Next.js-specific features like SSR control. In the App Router, you can use either, but `next/dynamic` gives you the `ssr: false` option that `React.lazy` doesn't.

```jsx
// Conditional lazy load — good for feature flags
const AdminPanel = dynamic(() => import('./AdminPanel'), { ssr: false })

export default function App({ user }) {
  return (
    <div>
      {user.isAdmin && <AdminPanel />}
    </div>
  )
}
```

> [!tip] Interview Answer Template
> "Lazy loading in Next.js uses `next/dynamic` to defer loading component JavaScript until it's needed. This shrinks the initial bundle. Common use cases: loading heavy charting libraries only when a chart is rendered, disabling SSR for browser-only widgets with `ssr: false`, or loading admin panels only for admin users. In the App Router you can also use React's native `lazy` + `Suspense`."

---

## 7. Minification 🟢

### What it is

Minification removes unnecessary characters from JavaScript and CSS — whitespace, comments, long variable names — without changing behavior. The result is smaller files that download faster.

### How Next.js handles it

Next.js uses **SWC** (Speedy Web Compiler, written in Rust) as its default minifier since v12. Before that, it used Terser. SWC is ~7x faster.

```js
// next.config.js — minification is ON by default in production
/** @type {import('next').NextConfig} */
const nextConfig = {
  // swcMinify: true  // Default in Next.js 13+, field removed in Next.js 15
}

module.exports = nextConfig
```

**What gets minified:**
- JavaScript: variable name shortening, dead code elimination, whitespace removal
- CSS (via PostCSS + cssnano): removes whitespace, shortens property names

**Techniques used:**
- **Whitespace removal** — newlines, tabs, spaces stripped
- **Comment stripping** — all comments removed
- **Variable mangling** — `longVariableName` → `a`
- **Dead code elimination** — unreachable code removed
- **Constant folding** — `2 * 3` → `6` at compile time

```js
// Before minification
function calculateTotal(price, quantity) {
  // Multiply price by quantity
  const total = price * quantity;
  return total;
}

// After minification
function calculateTotal(a,b){return a*b}
```

> [!tip] Interview Answer Template
> "Next.js automatically minifies JavaScript using SWC (a Rust-based compiler) in production builds, and CSS via PostCSS/cssnano. Minification removes whitespace, comments, and shortens variable names without changing runtime behavior. In Next.js 13+, SWC minification is the default and requires no configuration."

---

## 8. Bundle Splitting 🟡

> [!tip] Reference
> https://www.patterns.dev/vanilla/bundle-splitting/

### What it is

Bundle splitting (code splitting) divides the JavaScript bundle into smaller chunks. Instead of sending all JS upfront, only the chunks needed for the current page are loaded.

### How Next.js splits bundles automatically

Next.js uses webpack (or Turbopack) to split bundles automatically:

1. **Page-level splitting** — each page gets its own JS chunk; only the current page's JS loads
2. **Shared chunks** — code used by multiple pages is extracted into a shared chunk (loaded once, cached)
3. **Dynamic imports** — `next/dynamic` creates a separate chunk loaded on demand
4. **Third-party splitting** — vendor libraries are often split into their own chunks

```
.next/static/chunks/
  pages/
    index-[hash].js        // Only loads on /
    about-[hash].js        // Only loads on /about
    blog/[slug]-[hash].js  // Only loads on /blog/*
  commons-[hash].js        // Shared code (React, etc.)
  framework-[hash].js      // React + ReactDOM
  main-[hash].js           // Next.js runtime
```

```jsx
// Manual splitting with dynamic import
import dynamic from 'next/dynamic'

// This creates a separate chunk: charts-[hash].js
// Only loaded when ChartsSection renders
const ChartsSection = dynamic(() => import('../components/ChartsSection'))

// This creates another separate chunk
const DataTable = dynamic(() => import('../components/DataTable'))

export default function AnalyticsPage() {
  const [view, setView] = useState('charts')

  return (
    <div>
      <button onClick={() => setView('charts')}>Charts</button>
      <button onClick={() => setView('table')}>Table</button>

      {view === 'charts' && <ChartsSection />}
      {view === 'table' && <DataTable />}
    </div>
  )
}
```

```js
// next.config.js — analyze your bundle
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer({})
// Run: ANALYZE=true next build
```

> [!tip]
> Use `@next/bundle-analyzer` to visualize your bundle and identify oversized dependencies. Run `ANALYZE=true next build` to generate an interactive treemap.

> [!tip] Interview Answer Template
> "Next.js splits JavaScript bundles automatically — each page loads only its own JS, shared code goes into a commons chunk, and vendor libraries like React are isolated. Dynamic imports with `next/dynamic` create additional on-demand chunks. This means users don't download code for pages they haven't visited. For further optimization you can use the bundle analyzer to spot and replace heavy dependencies."

---

## 9. Built-in Components (Image, Link, Head, Script) 🟢

> [!tip] Reference
> https://nextjs.org/docs/pages/api-reference/components

### `<Image>`

Automatically optimizes images: lazy loading, WebP/AVIF conversion, responsive sizes, prevents layout shift (CLS).

```jsx
import Image from 'next/image'

// Remote image — must add domain to next.config.js
export function Avatar({ user }) {
  return (
    <Image
      src={user.avatarUrl}
      alt={user.name}
      width={64}
      height={64}
      preload={false}           // Next.js 16: replaces deprecated `priority`; for LCP images prefer loading="eager" or fetchPriority="high"
      placeholder="blur"        // Shows blur while loading
      blurDataURL="data:..."    // Base64 blur placeholder
      quality={80}              // 1-100, default 75
    />
  )
}

// Fill parent container (responsive)
export function HeroBanner() {
  return (
    <div style={{ position: 'relative', height: '400px' }}>
      <Image
        src="/hero.jpg"
        alt="Hero"
        fill
        style={{ objectFit: 'cover' }}
        sizes="(max-width: 768px) 100vw, 50vw"
      />
    </div>
  )
}
```

```js
// next.config.js — allow remote image domains
module.exports = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'cdn.example.com' },
    ],
  },
}
```

### `<Link>`

Client-side navigation with automatic prefetching.

```jsx
import Link from 'next/link'

export function Navigation() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about" prefetch={false}>About</Link>
      <Link href={{ pathname: '/blog/[slug]', query: { slug: 'hello' } }}>
        Blog Post
      </Link>
      {/* replace: replaces history entry instead of pushing */}
      <Link href="/search" replace>Search</Link>
    </nav>
  )
}
```

### `<Head>` (Pages Router only)

Injects elements into the document `<head>`.

```jsx
import Head from 'next/head'

export default function Page() {
  return (
    <>
      <Head>
        <title>My Page Title</title>
        <meta name="description" content="Page description" />
        <meta property="og:title" content="My Page" />
        <link rel="icon" href="/favicon.ico" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
      </Head>
      <main>Content</main>
    </>
  )
}
```

```jsx
// App Router equivalent — export metadata object
// app/about/page.jsx
export const metadata = {
  title: 'About Us',
  description: 'Learn about our company',
  openGraph: { title: 'About Us', images: ['/og-image.png'] },
}

export default function AboutPage() {
  return <main>About content</main>
}
```

### `<Script>`

Loads third-party scripts with performance-friendly loading strategies.

```jsx
import Script from 'next/script'

export default function Page() {
  return (
    <>
      {/* beforeInteractive: loads before page is interactive (use sparingly) */}
      <Script src="/critical-polyfill.js" strategy="beforeInteractive" />

      {/* afterInteractive (default): loads after hydration — good for analytics */}
      <Script
        src="https://www.googletagmanager.com/gtag/js?id=GA_ID"
        strategy="afterInteractive"
        onLoad={() => console.log('Analytics loaded')}
      />

      {/* lazyOnload: loads during browser idle time — good for chat widgets */}
      <Script src="https://chat-widget.com/widget.js" strategy="lazyOnload" />

      {/* worker: offloads to Web Worker (experimental, requires Partytown) */}
      <Script src="https://third-party.com/heavy.js" strategy="worker" />
    </>
  )
}
```

> [!important]
> Never use a plain `<script>` tag in Next.js pages — it bypasses optimization. Always use `next/script` for third-party scripts.

> [!tip] Interview Answer Template
> "Next.js provides four optimized built-in components: `Image` (automatic WebP conversion, lazy loading, CLS prevention), `Link` (client-side navigation + viewport-based prefetching), `Head` (injects into `<head>` in Pages Router, replaced by `metadata` export in App Router), and `Script` (controls third-party script loading strategy — beforeInteractive, afterInteractive, or lazyOnload)."

---

## Bonus: CSR vs SSR vs SSG vs ISR Comparison Table

| | CSR | SSR | SSG | ISR |
|---|---|---|---|---|
| **Rendered** | Client (browser) | Server (per request) | Build time | Build time + revalidate |
| **TTFB** | Fast (empty HTML) | Slower | Fastest | Fastest |
| **FCP** | Slow (needs JS) | Fast | Fastest | Fastest |
| **SEO** | Poor | Excellent | Excellent | Excellent |
| **Data freshness** | Real-time | Real-time | Stale (until rebuild) | Configurable staleness |
| **Server cost** | Low | High | Very low | Very low |
| **CDN cacheable** | Partial (assets) | No | Yes | Yes |
| **Use case** | Dashboards, auth | Product pages, feeds | Blogs, docs, marketing | News, e-commerce |
| **Next.js API** | `useEffect`, SWR | `getServerSideProps`, `cache:'no-store'` | `getStaticProps`, `fetch` with `cache: 'force-cache'` (not cached by default since Next.js 15) | `getStaticProps` + `revalidate` |

---

## Bonus: When to Use Each Rendering Strategy

```
Is the page public-facing and SEO important?
├─ No  → CSR (dashboard, admin panel, user-specific data)
└─ Yes → Does the data change often?
         ├─ Rarely/Never → SSG (blog, docs, marketing)
         ├─ Sometimes    → ISR (product catalog, news)
         └─ Every request → SSR (user-personalized, stock prices)
```

| Strategy | Best for | Avoid when |
|----------|---------|-----------|
| CSR | Auth-protected apps, real-time data, high interactivity | SEO-sensitive pages |
| SSR | Personalized pages, always-fresh public data | High traffic — expensive at scale |
| SSG | Marketing, blogs, docs, portfolio | Frequently updated data |
| ISR | Large product catalogs, content-heavy sites | Real-time requirements |

---

## Bonus: App Router vs Pages Router Differences

| Aspect | Pages Router | App Router |
|--------|-------------|-----------|
| Directory | `pages/` | `app/` |
| Default rendering | Client Components | **Server Components** |
| Data fetching | `getServerSideProps` / `getStaticProps` | `async/await` + `fetch` cache options |
| Layouts | `_app.jsx` (global only) | `layout.jsx` (per segment, nested) |
| Loading UI | Manual | `loading.jsx` (auto Suspense) |
| Error handling | `_error.jsx` | `error.jsx` (per segment) |
| 404 | `404.jsx` | `not-found.jsx` |
| API routes | `pages/api/*.js` | `app/*/route.js` (Route Handlers) |
| Streaming | No | Yes (Suspense) |
| Route groups | No | `(group)/` — organizes without affecting URL |
| Parallel routes | No | `@slot/` |
| Intercepting routes | No | `(.)route/` |
| Router hook | `useRouter` from `next/router` | `useRouter` from `next/navigation` |
| Head/metadata | `<Head>` component | `export const metadata` |

> [!important]
> Both routers can coexist in the same project. The App Router takes precedence when a route exists in both.

---

## Bonus: Server Components vs Client Components

| | Server Component | Client Component |
|--|-----------------|-----------------|
| **Runs on** | Server only | Browser (+ server during SSR) |
| **Default in App Router** | Yes | No (`'use client'` required) |
| **Can use hooks** | No | Yes |
| **Can use browser APIs** | No | Yes |
| **Can fetch data directly** | Yes (async/await) | No (need useEffect / lib) |
| **Sent to browser** | HTML + RSC payload (no component JS) | HTML + RSC payload + JS bundle |
| **Access to secrets** | Yes (env vars, DB) | No (exposed to browser) |
| **Event handlers** | No | Yes |

```jsx
// Server Component — runs on server, zero JS sent to client
// app/user-profile/page.jsx
import { db } from '@/lib/db'
import ClientCounter from './ClientCounter'  // Can include Client Components

export default async function UserProfile({ params }) {
  const { id } = await params
  const user = await db.users.findById(id)  // Direct DB access

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <ClientCounter initialCount={user.loginCount} />  {/* Client island */}
    </div>
  )
}
```

```jsx
// Client Component — runs in browser
// app/user-profile/ClientCounter.jsx
'use client'
import { useState } from 'react'

export default function ClientCounter({ initialCount }) {
  const [count, setCount] = useState(initialCount)
  return <button onClick={() => setCount(c => c + 1)}>Clicks: {count}</button>
}
```

> [!warning]
> You cannot import a Server Component into a Client Component (it would get bundled for the client). But you CAN pass a Server Component as `children` to a Client Component — the children are evaluated on the server first.

---

## Bonus: getServerSideProps vs getStaticProps vs getStaticPaths

| Function | When it runs | Use when |
|----------|-------------|---------|
| `getServerSideProps` | Every request, server-side | Need fresh data, personalization |
| `getStaticProps` | Build time (+ revalidate) | Data can be pre-fetched |
| `getStaticPaths` | Build time, with `getStaticProps` | Dynamic routes with SSG |

```jsx
// getServerSideProps — runs on every request
export async function getServerSideProps(context) {
  const { req, res, params, query, locale } = context

  // Read cookies for personalization
  const token = req.cookies.authToken
  const user = await getUserFromToken(token)

  if (!user) {
    return { redirect: { destination: '/login', permanent: false } }
  }

  return {
    props: { user },
  }
}
```

```jsx
// getStaticProps — runs at build time
export async function getStaticProps(context) {
  const { params, locale, preview } = context

  const data = await fetchData()

  return {
    props: { data },
    revalidate: 3600,   // ISR: regenerate after 1 hour
    // notFound: true   // Return 404
  }
}
```

```jsx
// getStaticPaths — required for dynamic routes with getStaticProps
export async function getStaticPaths() {
  const slugs = await getAllSlugs()

  return {
    paths: slugs.map(slug => ({ params: { slug } })),
    fallback: false,        // 404 unknown paths
    // fallback: true,      // Show fallback, generate in background
    // fallback: 'blocking' // Wait for generation, then serve
  }
}
```

> [!tip]
> `getStaticPaths` with `fallback: 'blocking'` is useful for large content sites where you can't pre-build all pages — build the most popular ones at build time and generate the rest on first request.
