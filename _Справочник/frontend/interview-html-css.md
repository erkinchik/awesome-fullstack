> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 HTML и CSS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# HTML & CSS — Frontend Interview Prep

> [!important]
> This file covers the most common HTML & CSS questions asked in frontend developer interviews. Each question includes a concise answer, code examples, and an "Interview answer" hint for what to actually say out loud.

---

## Table of Contents

### HTML

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#1. DOCTYPE and HTML Tags 🟢\|DOCTYPE and HTML Tags]] | 🟢 Easy |
| 2 | [[#2. HTML Document Structure 🟢\|HTML Document Structure]] | 🟢 Easy |
| 3 | [[#3. Block and Inline Elements 🟡\|Block and Inline Elements]] | 🟡 Medium |
| 4 | [[#4. Semantic HTML and SEO Tags 🟡\|Semantic HTML and SEO Tags]] | 🟡 Medium |
| 5 | [[#5. Alt Attribute for Images 🟢\|Alt Attribute for Images]] | 🟢 Easy |
| 6 | [[#6. Viewport Meta Tag for Responsive Design 🟡\|Viewport Meta Tag]] | 🟡 Medium |
| 7 | [[#7. Data Attributes 🟡\|Data Attributes]] | 🟡 Medium |

### CSS

| # | Topic | Difficulty |
|---|-------|------------|
| 8 | [[#8. Ways to Connect CSS to HTML 🟢\|Ways to Connect CSS to HTML]] | 🟢 Easy |
| 9 | [[#9. CSS box-sizing 🟢\|CSS box-sizing]] | 🟢 Easy |
| 10 | [[#10. Styles Priority — Specificity 🟢\|Styles Priority — Specificity]] | 🟢 Easy |
| 11 | [[#11. CSS Positioning 🟡\|CSS Positioning]] | 🟡 Medium |
| 12 | [[#12. CSSOM 🟡\|CSSOM]] | 🟡 Medium |
| 13 | [[#13. Adaptive vs Responsive Web Design 🟡\|Adaptive vs Responsive Web Design]] | 🟡 Medium |
| 14 | [[#14. Pseudo-classes and Pseudo-elements 🟡\|Pseudo-classes and Pseudo-elements]] | 🟡 Medium |
| 15 | [[#15. CSS Units 🟡\|CSS Units]] | 🟡 Medium |
| 16 | [[#16. Relative vs Absolute Units 🟢\|Relative vs Absolute Units]] | 🟢 Easy |
| 17 | [[#17. CSS Selectors 🟢\|CSS Selectors]] | 🟢 Easy |
| 18 | [[#18. How to Fix Browser-Specific Styling Issues 🟡\|Browser-Specific Styling Issues]] | 🟡 Medium |
| 19 | [[#19. Flexbox vs Grid 🟡\|Flexbox vs Grid]] | 🟡 Medium |
| 20 | [[#20. CSS Specificity — Practical Task 🟡\|CSS Specificity — Practical Task]] | 🟡 Medium |
| 21 | [[#21. CSS Preprocessors — SASS/SCSS 🟡\|CSS Preprocessors — SASS/SCSS]] | 🟡 Medium |

---

## HTML

---

## 1. DOCTYPE and HTML Tags 🟢

> [!tip] Reference
> https://www.w3schools.com/tags/tag_doctype.ASP

### What is DOCTYPE?

`<!DOCTYPE html>` is a declaration (not an HTML tag) that tells the browser which version of HTML the document uses. It must be the very first line of any HTML file, before the `<html>` tag.

- In HTML5, the doctype is simply `<!DOCTYPE html>` (case-insensitive).
- Without it, browsers enter **quirks mode** — they try to emulate old, non-standard rendering behavior, which causes inconsistent layouts.
- With it, browsers use **standards mode** (also called "no-quirks mode") for predictable, spec-compliant rendering.

### What are HTML Tags?

HTML tags are the building blocks of a webpage. They are keywords enclosed in angle brackets that define the structure and content of a page.

- **Opening tag**: `<p>`
- **Closing tag**: `</p>`
- **Self-closing (void) tag**: `<img>`, `<br>`, `<input>` — these have no content and no closing tag.
- Tags can have **attributes** that provide additional information: `<a href="url">`.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Page Title</title>
  </head>
  <body>
    <h1>Hello World</h1>
    <p>This is a paragraph.</p>
    <img src="photo.jpg" alt="A photo" />
    <a href="https://example.com">Click me</a>
  </body>
</html>
```

> [!important] Interview answer
> "DOCTYPE tells the browser what version of HTML we're using. In HTML5 it's just `<!DOCTYPE html>`. Without it, the browser falls into quirks mode, which causes rendering inconsistencies. HTML tags are the markup elements that define the structure and semantics of content — they can have attributes, and some are self-closing void elements like `<img>` or `<input>`."

---

## 2. HTML Document Structure 🟢

> [!tip] Reference
> https://web.dev/learn/html/document-structure

### The Essential Skeleton

Every HTML document has a required structure:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- Metadata — not visible on the page -->
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Page description for SEO" />
    <title>Document Title — shown in browser tab</title>
    <link rel="stylesheet" href="styles.css" />
    <link rel="icon" href="favicon.ico" />
  </head>
  <body>
    <!-- All visible page content goes here -->
    <header>...</header>
    <main>...</main>
    <footer>...</footer>

    <script src="app.js" defer></script>
  </body>
</html>
```

### Key Elements Explained

| Element | Purpose |
|---|---|
| `<html lang="en">` | Root element; `lang` attribute helps screen readers and search engines |
| `<head>` | Container for metadata — not rendered on the page |
| `<meta charset="UTF-8">` | Character encoding; prevents garbled text |
| `<meta name="viewport">` | Controls layout on mobile — essential for responsive design |
| `<title>` | Text shown in the browser tab and in search engine results |
| `<link rel="stylesheet">` | Links an external CSS file |
| `<body>` | All visible content lives here |
| `<script defer>` | `defer` loads JS after HTML is parsed — avoids blocking render |

> [!tip] Script placement
> Place `<script>` tags at the end of `<body>` or use the `defer` / `async` attributes. Scripts without these attributes block HTML parsing.

> [!important] Interview answer
> "Every HTML document starts with `<!DOCTYPE html>`, then the `<html>` root. The `<head>` contains metadata — charset, viewport, title, CSS links — nothing visible. The `<body>` has all visible content. Scripts should be deferred or placed at the bottom so they don't block rendering."

---

## 3. Block and Inline Elements 🟡

> [!tip] Reference
> https://www.samanthaming.com/pictorials/css-inline-vs-inlineblock-vs-block/

### Three Display Behaviors

```
BLOCK                      INLINE                   INLINE-BLOCK
┌─────────────────────┐    ┌──┐┌──┐┌──┐             ┌──┐┌──┐┌──┐
│ Takes full width    │    │A ││B ││C │             │A ││B ││C │
│ of parent           │    └──┘└──┘└──┘             └──┘└──┘└──┘
├─────────────────────┤    Flows inline, no         Flows inline BUT
│ Next element below  │    width/height control     respects width/height
└─────────────────────┘
```

### Block Elements
- Take the full width of their parent container.
- Always start on a new line.
- Respect `width`, `height`, `margin`, and `padding` on all sides.
- Examples: `<div>`, `<p>`, `<h1>`–`<h6>`, `<ul>`, `<ol>`, `<li>`, `<section>`, `<article>`, `<header>`, `<footer>`, `<form>`, `<table>`

### Inline Elements
- Only take up as much width as their content.
- Do **not** start on a new line — they flow with text.
- `width` and `height` have **no effect** on non-replaced inline elements (`<span>`, `<a>`, `<strong>`). Replaced elements like `<img>` and `<input>` are inline too, but **do** respect `width`/`height`.
- Vertical `margin` and `padding` do not push surrounding elements.
- Examples: `<span>`, `<a>`, `<strong>`, `<em>`, `<img>`, `<input>`, `<label>`, `<button>`

### Inline-Block Elements
- Flow inline like text, but **do** respect `width`, `height`, and all margins/padding.
- Useful for nav items, image grids, etc.

```css
/* Default behaviors */
div   { display: block; }
span  { display: inline; }

/* Change display type */
span  { display: block; }         /* span now acts like a div */
div   { display: inline; }        /* div now flows like text */
li    { display: inline-block; }  /* nav items in a row with spacing control */
```

```html
<!-- Inline elements cannot contain block elements -->
<!-- BAD: -->
<span>
  <div>This is invalid HTML</div>
</span>

<!-- GOOD: -->
<div>
  <span>Inline inside block is fine</span>
</div>
```

> [!important] Interview answer
> "Block elements take the full width and stack vertically — like `div` and `p`. Inline elements flow with text and only take the space they need — like `span` and `a` — but you can't set their width or height. Inline-block is the middle ground: flows inline but respects width and height properties. You can always override the display with CSS."

---

## 4. Semantic HTML and SEO Tags 🟡

> [!tip] Reference
> https://developer.mozilla.org/en-US/curriculum/core/semantic-html/

### What is Semantic HTML?

Semantic HTML means using elements that convey the **meaning and role** of content — not just its appearance. Compare:

```html
<!-- Non-semantic: structure with no meaning -->
<div class="header">
  <div class="nav">...</div>
</div>
<div class="main-content">
  <div class="article">
    <div class="title">My Blog Post</div>
    <div class="text">...</div>
  </div>
</div>
<div class="footer">...</div>

<!-- Semantic: structure with clear meaning -->
<header>
  <nav>...</nav>
</header>
<main>
  <article>
    <h1>My Blog Post</h1>
    <p>...</p>
  </article>
</main>
<footer>...</footer>
```

### Key Semantic Elements

| Element | Purpose |
|---|---|
| `<header>` | Introductory content for a page or section |
| `<nav>` | Primary navigation links |
| `<main>` | The dominant content of the page (only one per page) |
| `<article>` | Self-contained, independently distributable content |
| `<section>` | Thematic grouping of content, usually with a heading |
| `<aside>` | Content tangentially related to the main content (sidebars) |
| `<footer>` | Closing content for a page or section |
| `<figure>` / `<figcaption>` | Image or media with a caption |
| `<time>` | A specific point in time |
| `<address>` | Contact information |
| `<strong>` | Strong importance (bold by default) |
| `<em>` | Stress emphasis (italic by default) |

### Why It Matters

**1. Accessibility**
Screen readers use semantic landmarks to let users jump directly to `<nav>`, `<main>`, or `<aside>` — just like sighted users scan headers visually.

**2. SEO**
Search engines give ranking boosts to keywords in `<h1>`–`<h6>` headings and understand document structure better when semantic tags are used.

**3. Maintainability**
Code is self-documenting. `<nav>` is instantly clearer than `<div class="nav-wrapper-container">`.

```html
<!-- Full semantic page example -->
<header>
  <a href="/" aria-label="Home"><img src="logo.svg" alt="Company Logo" /></a>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/about">About</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>
    <header>
      <h1>Article Title</h1>
      <time datetime="2026-03-21">March 21, 2026</time>
    </header>
    <p>Article content...</p>
    <figure>
      <img src="chart.png" alt="Sales chart showing 20% growth" />
      <figcaption>Figure 1: Sales growth in Q1 2026</figcaption>
    </figure>
  </article>

  <aside>
    <h2>Related Articles</h2>
    <ul>...</ul>
  </aside>
</main>

<footer>
  <address>
    Contact: <a href="mailto:hello@example.com">hello@example.com</a>
  </address>
</footer>
```

> [!important] Interview answer
> "Semantic HTML means using elements that describe the meaning of content, not just its appearance. Instead of divs everywhere, I use `header`, `main`, `nav`, `article`, `section`, `aside`, `footer`. This helps screen readers navigate the page, gives SEO benefits because search engines understand the content hierarchy better, and makes the code more readable for other developers."

---

## 5. Alt Attribute for Images 🟢

### What is the `alt` Attribute?

The `alt` (alternative text) attribute on `<img>` provides a text description of the image. It is required for accessibility and SEO.

```html
<!-- Descriptive alt text — describe what the image shows -->
<img src="dog-running.jpg" alt="A golden retriever running on a beach" />

<!-- Decorative image — empty alt tells screen readers to skip it -->
<img src="decorative-divider.png" alt="" />

<!-- Functional image (icon button) — describe the action, not the image -->
<button>
  <img src="search-icon.svg" alt="Search" />
</button>

<!-- Missing alt — BAD: screen reader reads the filename instead -->
<img src="XJ3k92.jpg" /> <!-- Screen reader: "X J 3 k 9 2 dot jpg" -->
```

### When to Use What

| Scenario | `alt` value |
|---|---|
| Informative image | Describe what it shows: `alt="Chart showing 50% increase in sales"` |
| Decorative image | Empty string: `alt=""` |
| Image is a link/button | Describe the destination/action: `alt="Go to homepage"` |
| Image of text | Write the text: `alt="Sale — 50% off"` |
| Complex image (chart) | Brief description + link to full data table |

### Why It Matters

1. **Accessibility** — Screen readers read the `alt` text to visually impaired users.
2. **SEO** — Search engines index alt text to understand image content.
3. **Broken images** — When an image fails to load, the alt text is displayed in its place.
4. **Compliance** — Required by WCAG 2.1 accessibility guidelines.

> [!important] Interview answer
> "The `alt` attribute provides a text alternative for images. It's essential for accessibility — screen readers read it aloud. It also helps SEO since search engines can't see images. For decorative images that add no information, I use an empty `alt=""` so screen readers skip over them. The rule is: describe the content or purpose, not the visual appearance."

---

## 6. Viewport Meta Tag for Responsive Design 🟡

> [!tip] Reference
> https://www.w3schools.com/css/css_rwd_viewport.asp

### The Viewport Meta Tag

The **viewport** is the visible area of a webpage in the browser window. By default, mobile browsers zoom out and render pages at a desktop-like width (typically 980px), then scale down — making text tiny.

The viewport meta tag fixes this:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

### Parameters Explained

| Parameter | Value | Meaning |
|---|---|---|
| `width` | `device-width` | Set viewport width to the device's screen width |
| `initial-scale` | `1.0` | No initial zoom — 1 CSS pixel = 1 device-independent pixel |
| `maximum-scale` | `1.0` | Prevent user from zooming (avoid — harms accessibility) |
| `user-scalable` | `no` | Disable pinch-to-zoom (avoid — accessibility violation) |

### What Happens Without It

```
Without viewport meta:                With viewport meta:
┌────────────────────────┐            ┌──────────┐
│ [===tiny zoomed out====│            │ Fits the │
│ ========================│            │ screen   │
│ ========================│            │ properly │
│ (mobile zooms out to   │            │          │
│  fit 980px wide page)  │            │          │
└────────────────────────┘            └──────────┘
```

```html
<!-- Always include this in <head> for responsive layouts -->
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsive Page</title>
</head>
```

> [!tip]
> This tag alone doesn't make a site responsive — you still need CSS media queries, flexible layouts (Flexbox/Grid), and fluid sizing. But without it, media queries won't work correctly on mobile devices.

> [!important] Interview answer
> "The viewport meta tag is added to `<head>` to control how a page is scaled on mobile devices. Without it, mobile browsers render pages at 980px width and scale down — everything looks tiny. With `width=device-width, initial-scale=1.0`, the viewport matches the device screen width and there's no initial zoom. It's the prerequisite for CSS media queries to work on mobile."

---

## 7. Data Attributes 🟡

> [!tip] Reference
> https://www.w3schools.com/tags/att_data-.asp

### What are Data Attributes?

Data attributes allow you to store custom, private data directly on HTML elements without using non-standard attributes or hacking `id`/`class`.

**Syntax**: `data-*` — where `*` is any name you choose (lowercase, no spaces).

```html
<!-- Storing product info on elements -->
<div
  class="product-card"
  data-product-id="42"
  data-category="electronics"
  data-price="299.99"
  data-in-stock="true"
>
  Product Name
</div>

<!-- Storing state on interactive elements -->
<button data-action="delete" data-target-id="user-123">
  Delete User
</button>

<!-- Custom tooltip -->
<span data-tooltip="This field is required">?</span>
```

### Accessing Data Attributes in JavaScript

```javascript
const card = document.querySelector('.product-card');

// Read with dataset (camelCase conversion: data-product-id → productId)
console.log(card.dataset.productId);   // "42"
console.log(card.dataset.category);    // "electronics"
console.log(card.dataset.price);       // "299.99" (always a string)

// Write
card.dataset.inStock = "false";

// Delete
delete card.dataset.category;

// Using getAttribute / setAttribute (alternative)
card.getAttribute('data-price');       // "299.99"
card.setAttribute('data-price', '199.99');
```

### Accessing Data Attributes in CSS

```css
/* Select by data attribute */
[data-in-stock="false"] {
  opacity: 0.5;
  pointer-events: none;
}

/* Display data attribute value using content */
[data-tooltip]::after {
  content: attr(data-tooltip);
  /* tooltip styling... */
}
```

### When to Use Data Attributes

- Passing data from server-rendered HTML to JavaScript.
- Storing state for CSS styling without adding/removing classes.
- Custom tooltip or popover libraries.
- Linking UI elements to their data (e.g., a delete button to a record ID).

> [!tip] Data attributes vs. class/id
> Use classes for styling and data attributes for data. Don't overload classes with meaning like `class="product-42"`.

> [!important] Interview answer
> "Data attributes let you embed custom data directly in HTML elements using `data-*` syntax. In JavaScript you access them through `element.dataset` — the attribute name is converted to camelCase automatically. They're great for passing data from backend-rendered HTML to JavaScript, for example storing a user ID on a delete button or product metadata on a card without polluting the class attribute."

---

## CSS

---

## 8. Ways to Connect CSS to HTML 🟢

There are three ways to apply CSS to an HTML document:

### 1. External Stylesheet (Recommended)

```html
<!-- In <head> -->
<link rel="stylesheet" href="styles.css" />
```

- Styles live in a separate `.css` file.
- Can be cached by the browser — fastest for repeated visits.
- Keeps HTML and CSS separated (maintainability).
- One file can style multiple pages.

### 2. Internal (Embedded) Styles

```html
<!-- In <head> -->
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 0;
  }
  h1 {
    color: navy;
  }
</style>
```

- Styles are written inside a `<style>` tag in the HTML file.
- Not cached separately — loaded with the HTML on every request.
- Useful for single-page styles or critical CSS inlining.

### 3. Inline Styles

```html
<p style="color: red; font-size: 16px;">This text is red.</p>
```

- Applied directly on the element via the `style` attribute.
- Highest specificity (overrides external and internal styles).
- Hardest to maintain — avoid for general styling.
- Useful for dynamic styles set via JavaScript.

### Comparison

| Method | Reusability | Maintainability | Performance | Specificity |
|---|---|---|---|---|
| External | High | High | Best (cached) | Normal |
| Internal | Medium | Medium | Good | Normal |
| Inline | None | Poor | Worst | Highest |

> [!important] Interview answer
> "There are three ways: external stylesheets linked with `<link rel='stylesheet'>` — this is the best approach for caching and separation of concerns. Internal styles using a `<style>` tag in the head — useful for page-specific or critical CSS. And inline styles via the `style` attribute — highest specificity, hard to maintain, only good for dynamic styles set with JavaScript."

---

## 9. CSS box-sizing 🟢

### The Box Model

Every HTML element is a box with four areas:

```
┌─────────────────────────────────────┐  ← margin (outside, transparent)
│  ┌───────────────────────────────┐  │
│  │  ┌─────────────────────────┐  │  │  ← border
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │                   │  │  │  │  ← padding
│  │  │  │    CONTENT        │  │  │  │
│  │  │  │  width × height   │  │  │  │
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### `box-sizing` Values

**`content-box`** (browser default — confusing)
- `width` and `height` apply to **content only**.
- Total rendered width = `width` + `padding-left` + `padding-right` + `border-left` + `border-right`.

```css
.box {
  box-sizing: content-box; /* default */
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  /* Actual rendered width = 200 + 20 + 20 + 5 + 5 = 250px */
}
```

**`border-box`** (intuitive — recommended)
- `width` and `height` include **content + padding + border**.
- Total rendered width = exactly `width`.

```css
.box {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  /* Actual rendered width = 200px (content shrinks to fit) */
}
```

### Best Practice: Reset Everything

```css
/* Applied globally at the top of your CSS */
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

This is included in virtually every CSS reset and framework (Bootstrap, Tailwind, etc.) because it makes layout math predictable.

> [!important] Interview answer
> "The CSS `box-sizing` property controls what the `width` and `height` values include. The default `content-box` only counts the content area — padding and border are added on top, which makes sizing unpredictable. `border-box` includes padding and border in the declared width, so a `width: 200px` element is always 200px wide no matter how much padding you add. I always apply `box-sizing: border-box` globally using a `* { }` reset."

---

## 10. Styles Priority — Specificity 🟢

> [!tip] Reference
> https://web.dev/learn/css/specificity

### The Cascade Order (highest to lowest)

1. `!important` declarations
2. Inline styles (`style="..."`)
3. ID selectors (`#id`)
4. Class selectors, attribute selectors, pseudo-classes (`.class`, `[attr]`, `:hover`)
5. Type (element) selectors and pseudo-elements (`div`, `p`, `::before`)
6. Universal selector (`*`) — zero specificity

> [!note]
> This list mixes the cascade with specificity. The full cascade compares, in order: **origin and importance** (user-agent → user → author for normal declarations; `!important` reverses that order), **inline `style`** vs selectors, **cascade layers** (`@layer` — unlayered author styles beat layered ones for normal declarations; reversed for `!important`), then **specificity**, then **source order**. `:where()` always has zero specificity; `:is()`, `:not()` and `:has()` take the specificity of their most specific argument.

### Specificity Score System

Specificity is calculated as a 3-part score: **(A, B, C)**

| Selector type | Column | Points |
|---|---|---|
| ID selectors `#id` | A | 1-0-0 |
| Class `.class`, attribute `[type]`, pseudo-class `:hover` | B | 0-1-0 |
| Element `div`, pseudo-element `::before` | C | 0-0-1 |

**Reading the score**: Compare left to right. A higher A value always beats any B or C value.

```css
/* Specificity: 0-0-1 */
p { color: red; }

/* Specificity: 0-1-0 */
.text { color: blue; }

/* Specificity: 1-0-0 */
#title { color: green; }

/* 0-2-0 wins over 0-1-1 */
.nav .link { color: purple; }   /* 0-2-0 */
div .link   { color: orange; }  /* 0-1-1 */
/* .nav .link wins */

/* Specificity: 1-1-1 */
#nav .item a { color: pink; }
```

```
Selector                  A   B   C   Total
─────────────────────────────────────────────
*                         0   0   0   (0,0,0)
li                        0   0   1   (0,0,1)
ul li                     0   0   2   (0,0,2)
ul.list li                0   1   2   (0,1,2)
#nav                      1   0   0   (1,0,0)
#nav ul.list li           1   1   2   (1,1,2)
style=""                  inline — always beats ID
!important                overrides everything
```

### Tiebreaker: Source Order

When specificity is equal, the **last rule in the source** wins:

```css
p { color: red; }
p { color: blue; } /* This wins — same specificity, later in source */
```

> [!tip] Avoid `!important`
> Using `!important` breaks the natural cascade and makes debugging very hard. Instead, increase specificity by adding a class or restructuring selectors.

> [!important] Interview answer
> "CSS specificity is the algorithm that determines which style rule wins when multiple rules target the same element. It's scored in three columns: IDs are worth (1,0,0), classes/attributes/pseudo-classes are (0,1,0), and type selectors are (0,0,1). You compare left to right, so one ID always beats any number of classes. When specificity is equal, the last declaration in source order wins. Inline styles beat all selectors, and `!important` beats everything — but I avoid `!important` because it breaks the cascade."

---

## 11. CSS Positioning 🟡

> [!tip] Reference
> https://css-tricks.com/almanac/properties/p/position/

### The Five Position Values

#### `static` (default)
- Elements flow in the normal document flow.
- `top`, `right`, `bottom`, `left`, `z-index` have **no effect**.

```css
.box { position: static; } /* default — same as not setting it */
```

#### `relative`
- Element stays in normal flow, but can be offset from its **original position** using `top`/`right`/`bottom`/`left`.
- The space it originally occupied is **preserved** (gap remains).
- Creates a **positioning context** for absolutely positioned children.

```css
.box {
  position: relative;
  top: 20px;   /* moves 20px DOWN from its original position */
  left: 10px;  /* moves 10px RIGHT from its original position */
}
```

#### `absolute`
- Removed from the normal flow (no space reserved).
- Positioned relative to the **nearest positioned ancestor** (`position` not `static`).
- If no positioned ancestor exists, positioned relative to the initial containing block (a viewport-sized rectangle anchored at the top of the document — not the `<html>` element's box).

```css
.parent {
  position: relative; /* establishes positioning context */
}
.child {
  position: absolute;
  top: 0;
  right: 0; /* top-right corner of .parent */
}
```

#### `fixed`
- Removed from normal flow.
- Positioned relative to the **browser viewport** — does not move when page is scrolled.
- Classic use: sticky headers, floating buttons, cookie banners.
- Trap: if an ancestor has `transform`, `perspective` or `filter` (other than `none`), or `contain: paint`, that ancestor becomes the containing block — the "fixed" element is positioned relative to it and scrolls with it.

```css
.sticky-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
}
```

#### `sticky`
- Hybrid of `relative` and `fixed`.
- Behaves as `relative` until it hits a defined scroll threshold, then "sticks" as `fixed`.
- Sticks within its parent container (stops sticking when parent scrolls out of view).

```css
.section-header {
  position: sticky;
  top: 0; /* sticks to top when scrolled to */
}
```

### Visual Summary

```
STATIC / RELATIVE          ABSOLUTE               FIXED
─────────────────          ─────────────          ─────────────────────
[Box 1]                    [Parent ]              Viewport
[Box 2] ← offset           [ [Abs] ]              ┌────────────────────┐
[Box 3]                                           │ [Fixed Header]     │
                           Abs is inside          │                    │
Relative stays             parent, not in         │  Page content...   │
in flow, offset            normal flow            │  (scrolls)         │
is visual only                                    └────────────────────┘
                                                  Header doesn't scroll
```

> [!important] Interview answer
> "Static is the default — elements flow normally. Relative moves an element from its original position without removing it from the flow, and it creates a positioning context for children. Absolute removes the element from the flow and positions it relative to the nearest `position: relative` (or other non-static) ancestor. Fixed also removes from flow but positions relative to the viewport, so it stays visible while scrolling. Sticky is a hybrid — it acts relative until you scroll to it, then sticks like fixed until its parent scrolls out of view."

---

## 12. CSSOM 🟡

> [!tip] Reference
> https://css-tricks.com/an-introduction-and-guide-to-the-css-object-model-cssom/

### What is the CSSOM?

The **CSS Object Model (CSSOM)** is a tree of objects representing all the CSS rules applied to a document — the CSS equivalent of the DOM.

When the browser parses CSS (from stylesheets, `<style>` tags, or inline styles), it builds the CSSOM. The CSSOM is then combined with the DOM to produce the **Render Tree**, which the browser uses to paint the page.

### Browser Rendering Pipeline

```
HTML bytes → Parse → DOM
                        ╲
CSS bytes  → Parse → CSSOM  →  Render Tree  →  Layout  →  Paint  →  Composite
```

1. **Parse HTML** → build the **DOM** (Document Object Model)
2. **Parse CSS** → build the **CSSOM** (CSS Object Model)
3. Combine DOM + CSSOM → **Render Tree** (only visible nodes with computed styles)
4. **Layout** (Reflow) — calculate exact position and size of each node
5. **Paint** — draw pixels
6. **Composite** — layer compositing (GPU)

> [!tip] CSS blocks rendering
> The browser must fully parse all CSS before it can build the CSSOM and proceed to render. This is why CSS is called **render-blocking** and should be loaded in `<head>` — not deferred. (Unlike JS, which can be deferred.)

### Accessing CSSOM via JavaScript

```javascript
// Get computed (final, resolved) styles
const el = document.querySelector('.box');
const styles = window.getComputedStyle(el);
console.log(styles.color);        // "rgb(0, 0, 0)"
console.log(styles.fontSize);     // "16px"
console.log(styles.display);      // "block"

// Access stylesheets
const sheets = document.styleSheets;          // StyleSheetList
const firstSheet = sheets[0];
const rules = firstSheet.cssRules;            // CSSRuleList

// Read a rule
const firstRule = rules[0];
console.log(firstRule.selectorText);          // "body"
console.log(firstRule.style.backgroundColor); // ""

// Modify a rule dynamically
firstRule.style.backgroundColor = 'lightblue';

// Insert a new rule
firstSheet.insertRule('h1 { color: red; }', rules.length);
```

### CSSOM and Performance

Modifying styles via JavaScript (setting `element.style.x`) triggers:
- **Reflow (Layout)** — if geometry changes (width, height, position, padding...)
- **Repaint** — if visual-only properties change (color, background...)
- **Composite only** — if only `transform` or `opacity` change (GPU — fastest)

```javascript
// BAD: layout thrashing — each read after a write forces a synchronous reflow
for (const el of items) {
  const w = container.offsetWidth; // read (forces layout)
  el.style.width = w / 2 + 'px';   // write (invalidates layout)
}

// GOOD: read once, then batch writes (consecutive writes alone are coalesced into one layout)
const w = container.offsetWidth;
for (const el of items) el.style.width = w / 2 + 'px';
// or apply many style changes as one write: el.classList.add('expanded')

// BEST for animation: only transform/opacity (GPU composited)
el.style.transform = 'translateX(100px)'; // no reflow!
```

> [!important] Interview answer
> "The CSSOM is the CSS equivalent of the DOM — a tree of objects representing all CSS rules. The browser parses HTML into the DOM and CSS into the CSSOM, then merges them into a Render Tree to calculate layout and paint the page. CSS is render-blocking — the browser can't render until the CSSOM is built. In JavaScript, `window.getComputedStyle()` lets you read resolved styles, and `document.styleSheets` gives you access to modify stylesheets programmatically. When modifying styles from JS, changes to `transform` and `opacity` are the cheapest because they're handled by the GPU without triggering a reflow."

---

## 13. Adaptive vs Responsive Web Design 🟡

### Responsive Web Design (RWD)

A **fluid** approach — the layout continuously adapts to any screen size using:
- CSS media queries
- Fluid grids (percentages, `fr` units)
- Flexible images (`max-width: 100%`)
- One codebase for all devices

```css
/* One layout that adapts at any width */
.container {
  width: 90%;
  max-width: 1200px;
  margin: 0 auto;
}

/* Media queries for breakpoints */
@media (max-width: 768px) {
  .sidebar {
    display: none;
  }
  .main-content {
    width: 100%;
  }
}

@media (max-width: 480px) {
  body {
    font-size: 14px;
  }
}
```

### Adaptive Web Design (AWD)

A **fixed** approach — the server or JavaScript detects the device type and serves one of several **pre-built fixed-width layouts**:

- Typically 2–6 fixed breakpoint layouts (e.g., 320px, 768px, 1024px, 1600px)
- Each layout is fully designed for its target width
- Can serve different HTML/assets to different devices (performance optimization)
- More complex to build and maintain

```
Responsive:                    Adaptive:
Any width → fluid layout       320px → layout A
                               768px → layout B
<──────────────>               1024px → layout C
Smoothly adapts                Snaps between fixed layouts
```

### Comparison

| | Responsive | Adaptive |
|---|---|---|
| Layout type | Fluid — any width | Fixed — specific widths |
| Implementation | CSS only (media queries) | Multiple fixed layouts |
| Maintenance | Single codebase | Multiple layouts |
| Performance | Same assets for all | Can optimize per device |
| Flexibility | Very high | Limited to defined breakpoints |
| Common use | Most websites | Mobile apps, high-performance sites |

> [!tip]
> Most modern websites use **responsive design**. Adaptive design is chosen when fine-grained control over specific device experiences or performance optimization is needed (e.g., different image sizes per device).

> [!important] Interview answer
> "Responsive design uses fluid layouts with CSS media queries, percentages, and flexible units so the layout continuously adapts to any screen size — it's one codebase that flows. Adaptive design instead serves pre-built fixed layouts for specific device widths, switching between them at breakpoints — more like multiple sites for different devices. Responsive is the industry standard for most web projects because it's simpler to maintain. Adaptive can be preferable when you need to serve different assets or HTML structures per device for performance reasons."

---

## 14. Pseudo-classes and Pseudo-elements 🟡

### Pseudo-classes (`:`)

A pseudo-class selects elements in a **specific state** — no extra markup required.

```css
/* User interaction states */
a:hover   { color: blue; }      /* mouse over */
a:focus   { outline: 2px solid blue; } /* keyboard focus */
a:active  { color: red; }       /* being clicked */
a:visited { color: purple; }    /* already visited */

/* Structural pseudo-classes */
li:first-child        { font-weight: bold; }    /* first child */
li:last-child         { border-bottom: none; }  /* last child */
li:nth-child(2)       { color: red; }           /* 2nd child */
li:nth-child(odd)     { background: #f5f5f5; }  /* alternating rows */
li:nth-child(3n)      { color: green; }         /* every 3rd */
p:first-of-type       { font-size: 1.2em; }     /* first <p> in parent */
input:not(.disabled)  { border: 1px solid #ccc; } /* negation */
input:required        { border-color: red; }    /* form validation */
input:checked         { /* checked checkbox/radio */ }
```

### Pseudo-elements (`::`)

A pseudo-element creates a **virtual element** in the DOM — a sub-part of an element.

```css
/* ::before and ::after — inject content */
.button::before {
  content: "→ ";    /* content is REQUIRED (can be empty "") */
}

.quote::after {
  content: " ❞";
}

/* ::first-line and ::first-letter */
p::first-line   { font-weight: bold; }
p::first-letter { font-size: 2em; float: left; }

/* ::placeholder */
input::placeholder { color: #aaa; font-style: italic; }

/* ::selection */
::selection { background: yellow; color: black; }

/* ::marker — list item bullet/number */
li::marker { color: blue; }
```

### Practical: CSS Triangle with `::before`

```css
/* Creates a tooltip arrow using empty pseudo-element */
.tooltip::after {
  content: "";
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 8px solid transparent;
  border-top-color: #333; /* creates a downward-pointing triangle */
}
```

### Key Difference

| | Pseudo-class | Pseudo-element |
|---|---|---|
| Syntax | Single colon `:hover` | Double colon `::before` |
| Selects | An element in a state | A part of an element |
| Affects DOM? | No | No — rendered boxes only, not DOM nodes (not reachable via `querySelector`) |
| `content` property? | Not applicable | Required for `::before`/`::after` |

> [!tip]
> The double-colon `::` syntax for pseudo-elements was introduced in CSS3 to distinguish them from pseudo-classes. Single colon `:before` still works in browsers for backward compatibility.

> [!important] Interview answer
> "Pseudo-classes select elements in a certain state, like `:hover`, `:focus`, `:nth-child()` — they use a single colon. Pseudo-elements target a virtual sub-part of an element, like `::before`, `::after`, `::first-line` — they use double colon. The key practical use of `::before` and `::after` is injecting decorative content without touching the HTML, like arrows, icons, or overlays. The `content` property is required for them to render."

---

## 15. CSS Units 🟡

### Absolute Unit

| Unit | Description |
|---|---|
| `px` | Pixels — 1px = 1/96th of 1 inch (fixed, does not scale) |

### Relative Units

| Unit | Relative to | Common use |
|---|---|---|
| `em` | Font size of the **current element** | Component-level spacing |
| `rem` | Font size of the **root `<html>` element** | Global typography, spacing |
| `%` | Parent element | Fluid widths |
| `vw` | 1% of **viewport width** | Full-width sections, fluid type |
| `vh` | 1% of **viewport height** | Hero sections, full-screen layouts |
| `vmin` | 1% of the smaller viewport dimension | |
| `vmax` | 1% of the larger viewport dimension | |
| `ch` | Width of the `0` character in current font | Limiting line length |

### `em` vs `rem`

```css
html { font-size: 16px; } /* root = 16px */

.parent {
  font-size: 20px;
}

.parent .child {
  /* em is relative to parent's font-size (20px) */
  font-size: 1.5em;   /* = 20px × 1.5 = 30px */
  padding: 1em;       /* = 30px (relative to THIS element's font-size) */
}

/* rem is always relative to html (16px) */
h1 { font-size: 2rem; }    /* = 16px × 2 = 32px — always */
p  { font-size: 1rem; }    /* = 16px — always */
```

> [!tip] `em` compounds — watch out!
> If you nest elements with `font-size: 1.5em`, the size multiplies: 16 → 24 → 36 → 54px. Use `rem` for font sizes to avoid this.

### `vw` / `vh` in Practice

```css
/* Full-height hero section */
.hero {
  height: 100vh;
  width: 100vw;
}

/* Fluid typography — scales with viewport */
h1 {
  font-size: clamp(1.5rem, 4vw, 3rem);
  /* min: 1.5rem, preferred: 4vw, max: 3rem */
}
```

### Best Practices

```css
/* Font sizes — use rem for consistency */
html { font-size: 62.5%; } /* 1rem = 10px — easy math */
body { font-size: 1.6rem; } /* = 16px */
h1   { font-size: 3.2rem; } /* = 32px */

/* Spacing — rem or em */
.card { padding: 1.5rem; margin-bottom: 2rem; }

/* Layout widths — % or vw */
.container { width: 90%; max-width: 1200px; }

/* Never px for font-size on body — prevents user zoom preference */
```

> [!important] Interview answer
> "CSS units divide into absolute and relative. `px` is the main absolute unit — fixed size regardless of context. `rem` is relative to the root `html` font size — great for consistent, scalable typography and spacing. `em` is relative to the current element's font size — useful for component-level scaling, but it compounds in nested elements. `vw` and `vh` are relative to the viewport — perfect for full-screen layouts or fluid typography with `clamp()`. I default to `rem` for font sizes and spacing, and `%` or `fr` for layouts."

---

## 16. Relative vs Absolute Units 🟢

### Quick Reference

**Absolute units** — fixed, do not scale with context:
- `px` (most common), `pt` (points, for print), `cm`, `mm`, `in`

**Relative units** — scale with something else:
- `em` — relative to current font size
- `rem` — relative to root font size
- `%` — relative to parent
- `vw`, `vh` — relative to viewport
- `ch`, `ex` — relative to font metrics

### When to Use Each

```css
/* ABSOLUTE (px) — use for: */
border: 1px solid #ccc;          /* thin borders */
box-shadow: 0 2px 4px rgba(0,0,0,.1); /* shadow offsets */
outline-width: 2px;              /* fixed outline */

/* RELATIVE (rem) — use for: */
font-size: 1rem;                 /* typography that respects user preferences */
margin: 1.5rem;                  /* spacing that scales with type */
padding: 0.75rem 1.25rem;        /* button padding */

/* RELATIVE (%) — use for: */
width: 100%;                     /* fluid column width */
max-width: 90%;                  /* responsive container */

/* RELATIVE (vw/vh) — use for: */
height: 100vh;                   /* full-height sections */
font-size: clamp(1rem, 2vw, 1.5rem); /* fluid type */
```

> [!important] Interview answer
> "Absolute units like `px` are fixed regardless of context — good for borders, shadows, and things that should never scale. Relative units scale with something: `rem` with the root font size (best for accessible typography), `%` with the parent, `vw`/`vh` with the viewport. The main reason to prefer relative units for font sizes is accessibility — if a user increases their browser's default font size, `px` values ignore that preference, while `rem` values scale accordingly."

---

## 17. CSS Selectors 🟢

### Selector Types

```css
/* 1. Universal selector */
* { box-sizing: border-box; }

/* 2. Type (element) selector */
p { line-height: 1.6; }
h1, h2, h3 { font-family: Georgia, serif; }

/* 3. Class selector */
.card { border-radius: 8px; }
.btn.btn-primary { background: blue; } /* element with both classes */

/* 4. ID selector */
#header { position: sticky; top: 0; }

/* 5. Attribute selectors */
[disabled] { opacity: 0.5; }            /* has attribute */
[type="text"] { border: 1px solid; }    /* exact value */
[href^="https"] { color: green; }       /* starts with */
[href$=".pdf"] { background-image: url(pdf.svg); }  /* ends with */
[class*="icon"] { display: inline-flex; } /* contains */

/* 6. Descendant combinator (space) */
.nav a { text-decoration: none; }       /* any <a> inside .nav */

/* 7. Child combinator (>) */
.list > li { padding: 0.5rem; }         /* direct children only */

/* 8. Adjacent sibling (+) */
h2 + p { margin-top: 0; }              /* <p> immediately after <h2> */

/* 9. General sibling (~) */
h2 ~ p { color: #555; }                /* all <p> siblings after <h2> */

/* 10. Pseudo-class */
a:hover { text-decoration: underline; }
li:nth-child(odd) { background: #f9f9f9; }

/* 11. Pseudo-element */
p::first-line { font-weight: bold; }
.btn::after { content: " →"; }
```

### Specificity of Combinators

Combinators themselves (` `, `>`, `+`, `~`) add **zero specificity** — only the individual selectors they connect contribute.

```css
div p       { color: red; }  /* 0-0-2 */
.parent p   { color: blue; } /* 0-1-1 — wins */
```

> [!important] Interview answer
> "CSS selectors let you target elements in different ways: by type (`div`), class (`.btn`), ID (`#header`), attributes (`[type='text']`), or combinations with combinators. Descendant ` ` selects any nested match, child `>` only direct children, `+` the immediately following sibling, `~` all following siblings. Pseudo-classes target states like `:hover`, pseudo-elements target sub-parts like `::before`. Knowing selectors well means you can write more targeted CSS with less markup."

---

## 18. How to Fix Browser-Specific Styling Issues 🟡

### Why They Happen

Different browsers have different default stylesheets and rendering engines (Blink in Chrome — with V8 as its JS engine, Gecko in Firefox, WebKit in Safari). They may implement CSS specs slightly differently or have bugs.

### Strategy 1: CSS Reset or Normalize

```css
/* CSS Reset — removes all default browser styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Normalize.css approach — preserves useful defaults, fixes bugs */
/* Use https://necolas.github.io/normalize.css/ */
```

### Strategy 2: Vendor Prefixes

Some newer CSS properties require vendor prefixes for older browser versions:

```css
.box {
  /* Always write the standard property last */
  -webkit-user-select: none;   /* Safari, older Chrome */
  -moz-user-select: none;      /* older Firefox */
  -ms-user-select: none;       /* IE/Edge */
  user-select: none;           /* Standard */

  /* Transform (now standard, but for legacy) */
  -webkit-transform: rotate(45deg);
  transform: rotate(45deg);
}
```

### Strategy 3: Feature Detection with `@supports`

```css
/* Apply styles only if the browser supports the feature */
@supports (display: grid) {
  .container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
  }
}

@supports not (display: grid) {
  /* Fallback for browsers without grid */
  .container {
    display: flex;
    flex-wrap: wrap;
  }
}
```

### Strategy 4: PostCSS / Autoprefixer

In build pipelines (Webpack, Vite), **Autoprefixer** automatically adds vendor prefixes based on your target browser list:

```json
// package.json — browserslist config
{
  "browserslist": [
    "> 1%",
    "last 2 versions",
    "not dead"
  ]
}
```

### Strategy 5: Browser-Specific Hacks (Last Resort)

```css
/* Target IE11 */
@media all and (-ms-high-contrast: none) {
  .flex-container { display: -ms-flexbox; }
}

/* Target Safari only */
@supports (-webkit-appearance: none) {
  .input { -webkit-appearance: none; }
}
```

### Strategy 6: Cross-Browser Testing

- **BrowserStack** — test on real devices/browsers
- **caniuse.com** — check CSS property support
- **Browser DevTools** — inspect computed styles per browser

> [!important] Interview answer
> "I approach browser-specific issues in layers. First, I start with a CSS reset or Normalize.css to eliminate default browser style differences. For specific properties, I use vendor prefixes — though in practice Autoprefixer in my build pipeline handles this automatically based on the browser support target. For progressive enhancement, I use `@supports` to apply modern features with graceful fallbacks for older browsers. For checking support before using something, I use caniuse.com. For serious bugs, I test on BrowserStack."

---

## 19. Flexbox vs Grid 🟡

### The Core Difference

```
FLEXBOX — 1-dimensional (a line)     GRID — 2-dimensional (rows AND columns)
─────────────────────────────────    ──────────────────────────────────────
[Item 1][Item 2][Item 3][Item 4]     [  1  ][  2  ][  3  ]
                                     [  4  ][  5  ][  6  ]
Items flow in ONE direction          Items placed in BOTH dimensions
(row OR column)                      simultaneously
```

### Flexbox

Best for: **components** — navigation bars, card rows, centering, button groups.

```css
.flex-container {
  display: flex;
  flex-direction: row;           /* row (default) | row-reverse | column | column-reverse */
  justify-content: space-between; /* main axis alignment */
  align-items: center;           /* cross axis alignment */
  flex-wrap: wrap;               /* allow items to wrap */
  gap: 1rem;                     /* spacing between items */
}

.flex-item {
  flex: 1;                       /* grow: 1, shrink: 1, basis: 0 */
  flex: 0 0 200px;               /* don't grow, don't shrink, always 200px */
  align-self: flex-start;        /* override container's align-items for this item */
}
```

```
justify-content:
flex-start   [A][B][C]___________
center       ___[A][B][C]________
flex-end     __________[A][B][C]
space-between[A]___[B]___[C]
space-around _[A]__[B]__[C]_
space-evenly __[A]_[B]_[C]__
```

### Grid

Best for: **page layouts** — entire page structure, image galleries, dashboards.

```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* 3 equal columns */
  grid-template-rows: auto;
  gap: 1rem;                              /* gap between rows and columns */
}

/* Placing items */
.header {
  grid-column: 1 / -1;    /* span all columns */
}
.sidebar {
  grid-column: 1 / 2;
  grid-row: 2 / 4;        /* span 2 rows */
}
.main {
  grid-column: 2 / -1;
}
```

```css
/* Named grid areas — most readable */
.container {
  display: grid;
  grid-template-areas:
    "header  header  header"
    "sidebar main    main"
    "footer  footer  footer";
  grid-template-columns: 250px 1fr 1fr;
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }
```

```
┌─────────────────────────────┐
│          HEADER             │
├────────┬────────────────────┤
│SIDEBAR │       MAIN         │
│        │                    │
├────────┴────────────────────┤
│          FOOTER             │
└─────────────────────────────┘
```

### When to Use Which

| Use case | Use |
|---|---|
| Center an element vertically + horizontally | Either |
| Navigation bar (horizontal items) | Flexbox |
| Card row that wraps | Flexbox |
| Full page layout (header/sidebar/main/footer) | Grid |
| Image gallery / masonry | Grid |
| Form with labels aligned to inputs | Grid |
| Unknown number of items in a row | Flexbox |
| Items must align across rows | Grid |

> [!tip]
> Flexbox and Grid are not mutually exclusive — use Grid for the page macro-layout and Flexbox for components within each grid area.

> [!important] Interview answer
> "Flexbox is one-dimensional — you align items along a single axis, either a row or a column. It's great for components like navigation bars, card rows, or centering things. Grid is two-dimensional — you define rows AND columns, and can place items precisely anywhere in the grid. It's ideal for page-level layouts. In practice I use both together: Grid for the overall page structure, Flexbox for the components within each section."

---

## 20. CSS Specificity — Practical Task 🟡

### Task: What color is the text?

```html
<div id="box" class="container">
  <p id="text" class="paragraph special">What color am I?</p>
</div>
```

```css
/* Rule A */ p                        { color: black; }       /* 0-0-1 */
/* Rule B */ .paragraph               { color: blue; }        /* 0-1-0 */
/* Rule C */ .container p             { color: green; }       /* 0-1-1 */
/* Rule D */ #box p                   { color: orange; }      /* 1-0-1 */
/* Rule E */ #box .paragraph          { color: purple; }      /* 1-1-0 */
/* Rule F */ #box #text               { color: red; }         /* 2-0-0 */
/* Rule G */ #text.special            { color: pink; }        /* 1-1-0 */
```

### Step-by-Step Analysis

```
Rule A: p                   → (0, 0, 1)
Rule B: .paragraph          → (0, 1, 0)
Rule C: .container p        → (0, 1, 1)  — .container=class, p=element
Rule D: #box p              → (1, 0, 1)  — #box=ID, p=element
Rule E: #box .paragraph     → (1, 1, 0)  — #box=ID, .paragraph=class
Rule F: #box #text          → (2, 0, 0)  — two IDs
Rule G: #text.special       → (1, 1, 0)  — #text=ID, .special=class
```

**Comparing column A (ID count):**
- Rule F wins outright with `A=2`. All others have A=1 or A=0.

**Answer: `color: red`** (Rule F has the highest specificity: `2-0-0`)

### Tiebreaker Example

```css
#text.special { color: pink; }   /* 1-1-0 */
#box .paragraph { color: purple; } /* 1-1-0 */
/* Same specificity! purple wins because it comes LATER in source */
```

> [!tip] Practice tool
> Use [specificity.keegan.st](https://specificity.keegan.st/) to visualize specificity calculations.

> [!important] Interview answer
> "I calculate specificity by counting IDs (column A), classes/attributes/pseudo-classes (column B), and type selectors (column C). Then I compare left to right. In this example, Rule F — `#box #text` — has two IDs, giving it `(2,0,0)`, which beats everything else. When I see specificity problems in real code, I try to resolve them by restructuring selectors rather than adding IDs or `!important`, to keep the CSS maintainable."

---

## 21. CSS Preprocessors — SASS/SCSS 🟡

### What is a CSS Preprocessor?

A preprocessor extends CSS with programming features — variables, nesting, mixins, functions, loops — that get **compiled** down to standard CSS before the browser sees it.

**SASS** has two syntaxes:
- **SCSS** (`.scss`) — CSS-like syntax, uses `{` braces — most popular
- **Sass** (`.sass`) — indentation-based syntax, no braces

### Key SCSS Features

#### 1. Variables

```scss
// Variables with $ prefix
$primary-color: #3498db;
$secondary-color: #2ecc71;
$font-size-base: 16px;
$border-radius: 8px;

.button {
  background-color: $primary-color;
  border-radius: $border-radius;
  font-size: $font-size-base;
}
```

> [!tip] CSS Custom Properties vs SASS variables
> Modern CSS has native custom properties (`--primary: blue`). Prefer CSS variables for values that need to change at runtime (themes, dark mode). Use SASS variables for build-time constants.

#### 2. Nesting

```scss
// SCSS
.nav {
  background: #333;

  ul {
    list-style: none;
    display: flex;
  }

  li {
    padding: 0.5rem;
  }

  a {
    color: white;
    text-decoration: none;

    &:hover {   // & = parent selector (.nav a:hover)
      color: $primary-color;
    }

    &.active {  // .nav a.active
      font-weight: bold;
    }
  }

  // BEM modifier with &
  &--dark {     // .nav--dark
    background: #000;
  }
}
```

Compiles to:
```css
.nav { background: #333; }
.nav ul { list-style: none; display: flex; }
.nav li { padding: 0.5rem; }
.nav a { color: white; text-decoration: none; }
.nav a:hover { color: #3498db; }
.nav a.active { font-weight: bold; }
.nav--dark { background: #000; }
```

#### 3. Mixins

```scss
// Mixin: reusable block of styles (like a function)
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

@mixin respond-to($breakpoint) {
  @if $breakpoint == 'mobile' {
    @media (max-width: 768px) { @content; }
  } @else if $breakpoint == 'desktop' {
    @media (min-width: 1024px) { @content; }
  }
}

.hero {
  @include flex-center;
  height: 100vh;

  @include respond-to('mobile') {
    height: auto;
    padding: 2rem;
  }
}
```

#### 4. Extend / Inheritance

```scss
%button-base {
  display: inline-flex;
  align-items: center;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  border: none;
}

.btn-primary {
  @extend %button-base;
  background: $primary-color;
  color: white;
}

.btn-secondary {
  @extend %button-base;
  background: transparent;
  border: 2px solid $primary-color;
}
```

#### 5. Functions and Loops

```scss
// Built-in functions (sass:color module; global darken()/lighten() and @import are deprecated in Dart Sass)
@use 'sass:color';
$dark: color.adjust($primary-color, $lightness: -10%);
$light: color.scale($primary-color, $lightness: 20%);
$transparent: rgba($primary-color, 0.5);

// Each loop — generate utility classes
$sizes: (sm: 0.5rem, md: 1rem, lg: 2rem, xl: 3rem);

@each $name, $value in $sizes {
  .mt-#{$name} { margin-top: $value; }
  .mb-#{$name} { margin-bottom: $value; }
  .p-#{$name}  { padding: $value; }
}
// Outputs: .mt-sm, .mt-md, .mt-lg, .mt-xl, etc.
```

#### 6. Partials and `@use`

```scss
// _variables.scss
$primary: #3498db;

// _mixins.scss
@mixin flex-center { ... }

// main.scss — imports everything
@use 'variables' as v;
@use 'mixins' as m;

.hero {
  background: v.$primary;
  @include m.flex-center;
}
```

### SCSS vs CSS Modules vs CSS-in-JS

| | SCSS | CSS Modules | CSS-in-JS (styled-components) |
|---|---|---|---|
| Scoping | Global (by default) | Local by default | Local |
| Variables | SASS `$var` + CSS `--var` | CSS `--var` | JS variables |
| Dynamic styles | Limited (build-time only) | Limited | Full JS power |
| Build step | Required | Required | Runtime (or build) |
| Learning curve | Low | Low | Medium |
| Best for | Traditional, large codebases | React components | React with dynamic theming |

> [!important] Interview answer
> "SASS/SCSS is a CSS preprocessor that adds variables, nesting, mixins, and functions, which are compiled to plain CSS at build time. The main benefits are DRY code — with mixins and variables you avoid repetition — and better organization through partials and nesting. SCSS syntax is a superset of CSS so it has zero learning curve for CSS developers. In modern React projects I often use CSS Modules or styled-components instead, but SCSS is still very common in larger traditional codebases and I'm comfortable with it. One important point: for values that need to change at runtime, like dark mode, I still use native CSS custom properties rather than SASS variables, because SASS variables are resolved at build time."
