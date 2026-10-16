> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Browser Rendering

> [!important]
> Covers how the browser converts HTML/CSS into pixels — from parsing to compositing. Core topic for frontend performance interviews.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Rendering Stages]] | 🟢 Easy |
| 2 | [[#Critical Rendering Path]] | 🔴 High priority |
| 3 | [[#Blocking Resources]] | 🔴 High priority |
| 4 | [[#First Contentful Paint (FCP)]] | 🔴 High priority |
| 5 | [[#GPU-Accelerated Animations]] | 🟡 Medium |

---

## Rendering Stages

The browser converts HTML/CSS into pixels through 6 sequential stages:

```
HTML ──► DOM ──┐
               ├──► Render Tree ──► Layout ──► Paint ──► Composite
CSS  ──► CSSOM─┘
```

### DOM

HTML is parsed into a tree of nodes called the **DOM (Document Object Model)**.

```
<h1>Hello</h1>  →  DOM: h1 element → Text node: "Hello"
```

The parser reads HTML top-to-bottom. When it encounters a `<script>` without `async`/`defer`, it stops and waits — script execution blocks DOM construction.

### CSSOM

CSS is parsed into the **CSSOM (CSS Object Model)** — a separate tree containing all styles.

```
h1 { color: red }  →  CSSOM node: h1 { color: red }
```

The CSSOM must be fully built before the browser can construct the Render Tree. Large CSS files delay rendering.

### Render Tree

The browser combines DOM and CSSOM into the **Render Tree** — only visible elements with their computed styles.

- `display: none` elements are excluded entirely
- `visibility: hidden` elements are included (they take up space)
- Pseudo-elements like `::before` are included

### Layout

The browser calculates the **exact position and size** of every element in the Render Tree. Also called **Reflow**.

Layout is expensive — changing `width`, `height`, `top`, `left`, `margin`, or `padding` triggers a full recalculation. Minimizing layout thrashing (read → write → read → write) is critical for performance.

### Paint

The browser fills in pixels based on layout results — colors, text, borders, shadows, images. Also called **Rasterization**.

Paint is done per-layer. Elements on separate compositor layers (e.g. via `will-change`) are painted independently, enabling faster updates.

### Composite

The final step — the browser assembles all painted layers and sends the final image to the screen.

`transform` and `opacity` changes happen at this stage — they skip Layout and Paint entirely, which is why they're GPU-friendly.

---

## Critical Rendering Path

The **Critical Rendering Path (CRP)** is the sequence of steps the browser must complete before the user sees anything on screen:

```
HTML download → DOM → CSSOM → Render Tree → Layout → Paint → Composite
```

**Goal:** reach First Paint as fast as possible. Every blocking resource in this path delays the user's first view of content.

---

## Blocking Resources

### CSS blocks Render Tree construction

The browser can't build the Render Tree until CSSOM is complete. Any CSS file in `<head>` blocks rendering until it's downloaded and parsed.

### JavaScript blocks DOM parsing

A `<script>` tag without `async` or `defer` stops HTML parsing entirely — the browser waits for the script to download and execute before continuing.

### Solutions

| Technique | How it helps |
|-----------|-------------|
| `<script async>` | Script downloads in parallel, executes immediately when ready — doesn't block parsing |
| `<script defer>` | Script downloads in parallel, executes after DOM is complete |
| `<link rel="preload">` | Starts loading critical resources early without blocking the parser |
| `media` attribute on CSS | Non-matching media queries don't block rendering (`media="print"`) |
| Inline critical CSS | Embeds above-the-fold styles in `<head>` — no network round trip needed |

---

## First Contentful Paint (FCP)

**FCP** measures the time from navigation start to when the browser renders the first piece of content (text, image, SVG).

Blocking resources delay FCP — the browser shows a white screen until DOM and CSSOM are ready. Optimizing the CRP directly improves FCP.

### Diagnosing with Lighthouse

Lighthouse (Chrome DevTools → Lighthouse tab, or [pagespeed.web.dev](https://pagespeed.web.dev)) identifies:
- Render-blocking CSS and JS
- Unused CSS/JS
- Opportunities to use `async`, `defer`, `preload`

---

## GPU-Accelerated Animations

The GPU handles visual operations more efficiently than the CPU. Animations that only affect **compositor-stage** properties bypass Layout and Paint entirely.

### GPU-friendly properties

| Property | Triggers Layout | Triggers Paint | Notes |
|----------|----------------|----------------|-------|
| `transform` | ❌ | ❌ | GPU composited |
| `opacity` | ❌ | ❌ | GPU composited |
| `width`, `height` | ✅ | ✅ | Expensive |
| `top`, `left` | ✅ | ✅ | Use `transform: translate()` instead |
| `color`, `background` | ❌ | ✅ | Medium cost |

### `will-change`

Hints the browser to promote an element to its own compositor layer before animation starts:

```css
.animated {
  will-change: transform, opacity;
}
```

> [!warning]
> Don't overuse `will-change` — each promoted layer consumes GPU memory. Apply only to actively animated elements.

### Target: 60 FPS

At 60 FPS, the browser has ~16ms per frame. Layout + Paint can easily exceed this. GPU-accelerated animations (transform/opacity only) consistently stay within budget.

---

> [!tip]
> Strong interview answer: "The browser parses HTML into a DOM and CSS into a CSSOM, combines them into a Render Tree, calculates Layout, Paints pixels, then Composites layers. To optimize, I minimize render-blocking resources, use `async`/`defer` on scripts, inline critical CSS, and animate only `transform` and `opacity` to stay on the compositor thread."
