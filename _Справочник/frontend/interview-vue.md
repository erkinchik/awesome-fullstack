> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Vue]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Vue.js Interview Prep

> [!important]
> This file covers Vue.js core concepts, reactivity, performance patterns, and modern Vue 3 features — everything you need for a frontend interview focused on Vue.js.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#1. Vue.js Reactivity System — How It Works Under the Hood 🔴\|Vue.js Reactivity System]] | 🔴 Hard |
| 2 | [[#2. computed vs watch 🟡\|computed vs watch]] | 🟡 Medium |
| 3 | [[#3. v-model with Custom Components in Vue 3 🟡\|v-model with Custom Components]] | 🟡 Medium |
| 4 | [[#4. Dynamic Component Loading (Lazy Loading) 🟡\|Dynamic Component Loading]] | 🟡 Medium |
| 5 | [[#5. SSR in Vue.js 🟡\|SSR in Vue.js]] | 🟡 Medium |
| 6 | [[#6. v-if vs v-show 🟢\|v-if vs v-show]] | 🟢 Easy |
| 7 | [[#7. Global State Management Without Vuex/Pinia (provide/inject) 🟡\|Global State Management (provide/inject)]] | 🟡 Medium |
| 8 | [[#8. Optimizing Performance for Large Lists (v-virtual-scroll, v-memo) 🔴\|Optimizing Performance for Large Lists]] | 🔴 Hard |
| 9 | [[#9. Suspense in Vue 3 🟡\|Suspense in Vue 3]] | 🟡 Medium |
| 10 | [[#10. ref vs shallowRef in Vue 3 🟡\|ref vs shallowRef]] | 🟡 Medium |
| 11 | [[#11. Teleport in Vue.js 🟡\|Teleport in Vue.js]] | 🟡 Medium |
| — | [[#Bonus: Vue 2 vs Vue 3 Key Differences\|Bonus: Vue 2 vs Vue 3]] | — |
| — | [[#Bonus: Options API vs Composition API Comparison\|Bonus: Options API vs Composition API]] | — |
| — | [[#Bonus: Vue Lifecycle Hooks Reference Table\|Bonus: Vue Lifecycle Hooks]] | — |
| — | [[#Bonus: Pinia vs Vuex Basics\|Bonus: Pinia vs Vuex]] | — |

---

## 1. Vue.js Reactivity System — How It Works Under the Hood 🔴

> [!tip] Reference
> https://ru.vuejs.org/guide/extras/reactivity-in-depth

### Vue 2: Object.defineProperty

Vue 2 used `Object.defineProperty` to make each property of a data object reactive by wrapping it with a getter/setter pair.

```js
// How Vue 2 reactivity worked (simplified)
function defineReactive(obj, key, value) {
  const dep = new Dep()  // Dependency tracker

  Object.defineProperty(obj, key, {
    get() {
      dep.depend()   // Track who is reading this property
      return value
    },
    set(newValue) {
      value = newValue
      dep.notify()   // Notify all watchers to re-render
    }
  })
}
```

**Vue 2 Limitations:**
- Cannot detect property **addition** or **deletion** → required `Vue.set(obj, 'newKey', val)`
- Cannot detect index-based array mutation (`arr[0] = 'x'`) → required `Vue.set(arr, 0, 'x')`
- Cannot detect `arr.length = 0` → use `arr.splice(0)`

### Vue 3: ES6 Proxy

Vue 3 replaces `Object.defineProperty` with ES6 `Proxy`, which intercepts all operations on an object — including property addition, deletion, and array index access.

```js
// How Vue 3 reactivity works (simplified)
function reactive(target) {
  return new Proxy(target, {
    get(target, key, receiver) {
      track(target, key)   // Register dependency
      return Reflect.get(target, key, receiver)
    },
    set(target, key, value, receiver) {
      const result = Reflect.set(target, key, value, receiver)
      trigger(target, key) // Notify dependents
      return result
    },
    deleteProperty(target, key) {
      const result = Reflect.deleteProperty(target, key)
      trigger(target, key)
      return result
    }
  })
}
```

### The Dependency Tracking System

Vue 3 uses a **WeakMap-based dependency graph**:

```
WeakMap<object, Map<key, Set<effect>>>

reactiveObj (WeakMap key)
  └── "count" (Map key)
        └── Set of effects (watchers/computed/renders)
              ├── renderEffect (the component re-render function)
              └── watchEffect callback
```

```js
// track() — called in getter
function track(target, key) {
  if (activeEffect) {
    let depsMap = targetMap.get(target)
    if (!depsMap) targetMap.set(target, (depsMap = new Map()))
    let dep = depsMap.get(key)
    if (!dep) depsMap.set(key, (dep = new Set()))
    dep.add(activeEffect)  // Link current effect to this property
  }
}

// trigger() — called in setter
function trigger(target, key) {
  const depsMap = targetMap.get(target)
  if (!depsMap) return
  const dep = depsMap.get(key)
  dep?.forEach(effect => effect())  // Re-run all dependent effects
}
```

### ref vs reactive internals

```js
// ref wraps primitives in an object with a .value getter/setter
const count = ref(0)
// Internally: { get value() { track(); return _value }, set value(v) { _value = v; trigger() } }

// reactive returns a Proxy of the object
const state = reactive({ count: 0 })
// Internally: new Proxy({ count: 0 }, handler)

// ref with object: internally uses reactive() for the object
const obj = ref({ a: 1 })
// obj.value is a reactive() Proxy
```

> [!important]
> The key upgrade from Vue 2 to Vue 3: `Proxy` intercepts the entire object at once, while `Object.defineProperty` required walking every property recursively at initialization. This is why Vue 3 can detect new properties and array index mutations natively.

> [!tip] Interview Answer Template
> "Vue 2 used `Object.defineProperty` to wrap each property with a getter/setter. This worked but couldn't detect property addition or deletion, requiring `Vue.set()` workarounds. Vue 3 replaced this with ES6 `Proxy`, which intercepts all operations on an object transparently. Vue 3 maintains a WeakMap-based dependency graph: when a reactive property is read, the current effect (render function, computed, watcher) is recorded as a subscriber. When the property is written, all subscribers are re-triggered. This is lazy — objects aren't deeply proxied until their nested properties are accessed."

---

## 2. computed vs watch 🟡

### Core Difference

| | `computed` | `watch` |
|--|-----------|---------|
| **Purpose** | Derive a value from reactive state | React to state changes with side effects |
| **Returns** | A reactive ref (read-only by default) | Nothing (executes side effects) |
| **Caching** | Yes — re-evaluates only when dependencies change | No caching |
| **Async** | Should be synchronous | Supports async |
| **Use for** | Transformed/filtered data | API calls, localStorage, DOM updates |

### computed

```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([
  { name: 'Apple', price: 1.5, qty: 3 },
  { name: 'Banana', price: 0.5, qty: 10 },
])
const filter = ref('')

// Computed: derived, cached, updates only when items or filter change
const filteredItems = computed(() =>
  items.value.filter(i =>
    i.name.toLowerCase().includes(filter.value.toLowerCase())
  )
)

const totalCost = computed(() =>
  items.value.reduce((sum, i) => sum + i.price * i.qty, 0)
)

// Writable computed (getter + setter)
const firstName = ref('John')
const lastName = ref('Doe')

const fullName = computed({
  get() { return `${firstName.value} ${lastName.value}` },
  set(value) {
    const [first, last] = value.split(' ')
    firstName.value = first
    lastName.value = last
  }
})
</script>
```

### watch

```vue
<script setup>
import { ref, watch, watchEffect } from 'vue'

const userId = ref(1)
const user = ref(null)

// watch — explicit source, runs on change
watch(userId, async (newId, oldId) => {
  console.log(`Changed from ${oldId} to ${newId}`)
  user.value = await fetchUser(newId)
}, {
  immediate: true,  // Run immediately on mount
  deep: true,       // Watch nested object changes
  once: true,       // Only run once
})

// Watch multiple sources
const a = ref(0)
const b = ref(0)
watch([a, b], ([newA, newB], [oldA, oldB]) => {
  console.log(`a: ${oldA}→${newA}, b: ${oldB}→${newB}`)
})

// Watch a getter (reactive object property)
const state = reactive({ count: 0 })
watch(() => state.count, (newCount) => {
  console.log('count changed to', newCount)
})

// watchEffect — auto-tracks dependencies (no explicit source)
watchEffect(async () => {
  // Automatically re-runs when userId.value changes
  user.value = await fetchUser(userId.value)
})
</script>
```

> [!warning]
> Avoid side effects in `computed`. They should be pure — only reading reactive state and returning a value. Put API calls, logging, and DOM manipulation in `watch` or `watchEffect`.

> [!tip]
> Use `watchEffect` when you don't need the old value and want automatic dependency tracking. Use `watch` when you need explicit control over which value triggers the effect, or need the previous value.

> [!tip] Interview Answer Template
> "Use `computed` when you're deriving a new value from existing state — it's cached and only recalculates when dependencies change. Use `watch` when you need to perform side effects in response to state changes, like API calls or writing to localStorage. `watchEffect` is a convenience variant that auto-tracks its dependencies without specifying them explicitly."

---

## 3. v-model with Custom Components in Vue 3 🟡

### How v-model works

`v-model` is syntax sugar for binding a value prop and listening for an update event.

```vue
<!-- This: -->
<MyInput v-model="username" />

<!-- Is equivalent to: -->
<MyInput :modelValue="username" @update:modelValue="username = $event" />
```

### Implementing v-model in a component

```vue
<!-- MyInput.vue -->
<script setup>
// Option 1: defineProps + defineEmits (explicit)
const props = defineProps({
  modelValue: String,
})
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <input
    :value="modelValue"
    @input="emit('update:modelValue', $event.target.value)"
  />
</template>
```

```vue
<!-- Option 2: defineModel() — Vue 3.4+ shorthand -->
<script setup>
const model = defineModel()         // Two-way binding, type inferred
// const model = defineModel({ type: String, default: '' })
</script>

<template>
  <input v-model="model" />         <!-- Works! defineModel returns a writable ref -->
</template>
```

### Multiple v-model bindings

```vue
<!-- Parent -->
<UserForm
  v-model:firstName="user.firstName"
  v-model:lastName="user.lastName"
/>
```

```vue
<!-- UserForm.vue -->
<script setup>
const firstName = defineModel('firstName', { type: String })
const lastName = defineModel('lastName', { type: String })
</script>

<template>
  <input v-model="firstName" placeholder="First name" />
  <input v-model="lastName" placeholder="Last name" />
</template>
```

### v-model modifiers

```vue
<!-- Parent: pass a custom modifier -->
<MyInput v-model.trim.uppercase="text" />
```

```vue
<!-- MyInput.vue: handle modifiers -->
<script setup>
const [model, modifiers] = defineModel({
  set(value) {
    let result = value
    if (modifiers.trim) result = result.trim()
    if (modifiers.uppercase) result = result.toUpperCase()
    return result
  }
})
</script>

<template>
  <input v-model="model" />
</template>
```

> [!important]
> Vue 3 changed the default v-model prop/event names. Vue 2 used `value` + `input`. Vue 3 uses `modelValue` + `update:modelValue`. This is a common source of migration bugs.

> [!tip] Interview Answer Template
> "In Vue 3, `v-model` on a component desugars to `:modelValue` + `@update:modelValue`. To make a component support `v-model`, accept a `modelValue` prop and emit `update:modelValue`. With Vue 3.4+, `defineModel()` macro makes this a one-liner. You can also have multiple `v-model` bindings using named models like `v-model:firstName`."

---

## 4. Dynamic Component Loading (Lazy Loading) 🟡

### defineAsyncComponent

```vue
<script setup>
import { defineAsyncComponent } from 'vue'
import Spinner from './Spinner.vue'
import ErrorDisplay from './ErrorDisplay.vue'

// Basic — component JS loads when first rendered
const HeavyChart = defineAsyncComponent(() =>
  import('./HeavyChart.vue')
)

// With options — loading state, error handling, timeouts
const AsyncModal = defineAsyncComponent({
  loader: () => import('./Modal.vue'),
  loadingComponent: Spinner,      // A component (imported eagerly), not a loader — shown while loading
  errorComponent: ErrorDisplay,   // A component, not a loader — shown on failure
  delay: 200,           // Wait 200ms before showing loading component
  timeout: 10000,       // Error after 10s
  suspensible: true,    // Works with <Suspense> (default: true)
  onError(error, retry, fail, attempts) {
    if (attempts <= 3) retry()  // Retry up to 3 times
    else fail()
  },
})
</script>

<template>
  <!-- Component JS is fetched when v-if becomes true -->
  <HeavyChart v-if="showChart" />

  <!-- Combine with Suspense for coordinated loading -->
  <Suspense>
    <AsyncModal v-if="showModal" />
    <template #fallback>
      <p>Loading...</p>
    </template>
  </Suspense>
</template>
```

### Dynamic `<component :is>`

```vue
<script setup>
import { ref, defineAsyncComponent } from 'vue'

const tabs = {
  overview: defineAsyncComponent(() => import('./OverviewTab.vue')),
  stats:    defineAsyncComponent(() => import('./StatsTab.vue')),
  settings: defineAsyncComponent(() => import('./SettingsTab.vue')),
}

const activeTab = ref('overview')
</script>

<template>
  <div class="tabs">
    <button
      v-for="(_, name) in tabs"
      :key="name"
      @click="activeTab = name"
    >
      {{ name }}
    </button>
  </div>

  <!-- Renders the active tab's component; lazy loads on first activation -->
  <KeepAlive>
    <component :is="tabs[activeTab]" />
  </KeepAlive>
</template>
```

> [!tip]
> Wrap `<component :is>` in `<KeepAlive>` to cache tab instances — users won't lose their scroll position or local state when switching tabs.

> [!tip] Interview Answer Template
> "Lazy loading in Vue uses `defineAsyncComponent()`, which takes an import function and returns a component that only loads its JS bundle when first rendered. You can configure a loading component, error component, timeout, and retry logic. Pair it with `<Suspense>` for coordinated loading states, or with `<KeepAlive>` and `<component :is>` for tab-style switching with cached instances."

---

## 5. SSR in Vue.js 🟡

### What is Vue SSR

Server Side Rendering in Vue means running Vue on a Node.js server to generate HTML strings, sending the full HTML to the browser, then "hydrating" — Vue takes over the server-rendered DOM and makes it reactive.

### Nuxt.js (recommended approach)

Nuxt is the Vue meta-framework for SSR, similar to Next.js for React.

```
pages/
  index.vue      → / (SSR by default)
  blog/
    [slug].vue   → /blog/:slug

server/
  api/
    posts.get.js → GET /api/posts

composables/     → Auto-imported composables
components/      → Auto-imported components
```

```vue
<!-- pages/blog/[slug].vue — Nuxt SSR page -->
<script setup>
const route = useRoute()

// useFetch: runs on server during SSR, on client during navigation
const { data: post, error } = await useFetch(`/api/posts/${route.params.slug}`)

// useAsyncData: more control, deduplicated across SSR + client hydration
const { data: related } = await useAsyncData(
  `related-${route.params.slug}`,
  () => $fetch('/api/posts/related', { query: { slug: route.params.slug } })
)

// SEO metadata
useSeoMeta({
  title: post.value?.title,
  description: post.value?.excerpt,
})
</script>

<template>
  <article v-if="post">
    <h1>{{ post.title }}</h1>
    <div v-html="post.content" />
  </article>
</template>
```

### Manual SSR with @vue/server-renderer

```js
// server.js
import { createSSRApp } from 'vue'
import { renderToString } from '@vue/server-renderer'
import App from './App.vue'

// Express handler
app.get('*', async (req, res) => {
  const app = createSSRApp(App)

  // Inject initial state into the app
  app.provide('initialData', await fetchDataForRoute(req.url))

  const html = await renderToString(app)

  res.send(`
    <!DOCTYPE html>
    <html>
      <head><title>My App</title></head>
      <body>
        <div id="app">${html}</div>
        <script src="/bundle.js"><\/script>
      </body>
    </html>
  `)
})
```

```js
// client.js — hydration (takes over server-rendered DOM)
import { createSSRApp } from 'vue'
import App from './App.vue'

const app = createSSRApp(App)  // createSSRApp, not createApp — enables hydration
app.mount('#app')
```

### SSR-specific considerations

```vue
<script setup>
// onMounted runs only on client — safe for browser APIs
onMounted(() => {
  console.log(window.location.href)  // OK — only runs in browser
})

// Avoid direct window/document access in setup() — it runs on server too
// BAD:
const width = window.innerWidth  // ReferenceError on server

// GOOD:
const width = ref(0)
onMounted(() => { width.value = window.innerWidth })
</script>
```

> [!warning]
> Code in `<script setup>` (outside lifecycle hooks) runs on both server and client. Never access `window`, `document`, or `localStorage` at the top level — wrap them in `onMounted` or check `typeof window !== 'undefined'`.

> [!tip] Interview Answer Template
> "Vue SSR runs Vue on a Node.js server, renders the component tree to an HTML string, and sends it to the browser. The client then hydrates — Vue takes over the server-rendered DOM without re-rendering it. In practice you'd use Nuxt.js, which handles routing, data fetching (`useFetch`, `useAsyncData`), and the SSR/hydration lifecycle automatically. The main gotcha is that `setup()` runs on both server and client, so browser APIs must be accessed only inside `onMounted`."

---

## 6. v-if vs v-show 🟢

> [!tip] Reference
> https://ru.vuejs.org/guide/essentials/conditional

### Core Difference

| | `v-if` | `v-show` |
|--|--------|---------|
| **DOM presence** | Removed/added to DOM | Always in DOM |
| **CSS** | No toggle | Toggles `display: none` |
| **Initial cost** | None if false | Renders immediately |
| **Toggle cost** | High (destroy/recreate) | Cheap (CSS only) |
| **Works with `<template>`** | Yes | No |
| **Works with `v-else`** | Yes | No |
| **Lifecycle hooks** | Triggered on each mount/unmount | Not triggered on toggle |

```vue
<template>
  <!-- v-if: component is destroyed and recreated on toggle -->
  <ExpensiveComponent v-if="isVisible" />

  <!-- v-show: component stays mounted, just hidden -->
  <FrequentlyToggledModal v-show="isOpen" />

  <!-- v-if + v-else -->
  <AdminPanel v-if="user.isAdmin" />
  <GuestPanel v-else />

  <!-- v-if + v-else-if + v-else -->
  <div v-if="status === 'loading'">Loading...</div>
  <div v-else-if="status === 'error'">Error!</div>
  <div v-else>Content</div>

  <!-- v-if on <template> — no extra DOM node -->
  <template v-if="showDetails">
    <dt>Author</dt>
    <dd>{{ post.author }}</dd>
  </template>
</template>
```

### When to use which

```
Is the condition expected to change frequently?
├── Yes (toggle on every user click, frequent updates) → v-show
└── No (feature flag, auth check, one-time condition) → v-if

Does the hidden component have expensive initialization?
├── Yes (map, chart, complex form) → v-show (stays initialized)
└── No → v-if (simpler, lower initial memory)
```

> [!tip] Interview Answer Template
> "Both conditionally render elements, but differently. `v-if` truly adds/removes the element from the DOM — high toggle cost but zero initial cost when false, good for infrequent conditions. `v-show` always renders the element but toggles `display: none` — cheap to toggle, but always pays the initial render cost. Use `v-show` for frequently toggled UI like dropdowns or modals; use `v-if` for conditions that rarely change like auth checks or feature flags."

---

## 7. Global State Management Without Vuex/Pinia (provide/inject) 🟡

### provide / inject basics

`provide` makes a value available to all descendants in the component tree. `inject` reads that value from any descendant.

```vue
<!-- App.vue or a parent component — provider -->
<script setup>
import { ref, provide, readonly } from 'vue'

const theme = ref('light')
const user = ref(null)

// Provide readonly to prevent mutation from children
provide('theme', readonly(theme))

// Provide a setter alongside the value for controlled mutation
provide('setTheme', (newTheme) => { theme.value = newTheme })

provide('user', readonly(user))
</script>
```

```vue
<!-- DeepChildComponent.vue — consumer (any depth) -->
<script setup>
import { inject } from 'vue'

const theme = inject('theme')           // Will be reactive ref
const setTheme = inject('setTheme')
const user = inject('user', null)        // Second arg = default if not provided

function toggleTheme() {
  setTheme(theme.value === 'light' ? 'dark' : 'light')
}
</script>
```

### Composable-based global state (Vue 3 pattern)

```js
// composables/useGlobalState.js
import { ref, readonly } from 'vue'

// Module-level state — shared across all component instances
const user = ref(null)
const cart = ref([])

export function useGlobalState() {
  function login(userData) {
    user.value = userData
  }

  function logout() {
    user.value = null
    cart.value = []
  }

  function addToCart(item) {
    cart.value.push(item)
  }

  return {
    user: readonly(user),
    cart: readonly(cart),
    login,
    logout,
    addToCart,
  }
}
```

```vue
<!-- Any component -->
<script setup>
import { useGlobalState } from '@/composables/useGlobalState'

const { user, cart, login } = useGlobalState()
// user and cart are reactive — components auto-update
</script>
```

> [!important]
> Module-level refs (outside the composable function) are singletons — shared across all components. Refs created inside the function are per-component. The singleton pattern above is what makes this a global state solution.

> [!warning]
> For complex apps, prefer Pinia over manual global state. Pinia provides devtools integration, SSR support, TypeScript inference, and plugin support out of the box.

> [!tip] Interview Answer Template
> "For small apps or specific use cases, Vue 3 has two patterns for global state without a store library. `provide/inject` creates a tree-scoped channel: a parent provides a value and any descendant can inject it — useful for theme, locale, or auth context. For truly global state, module-level reactive refs in a composable act as singletons: any component calling the composable gets the same shared reactive state. For production apps I'd reach for Pinia, but these patterns are great for lightweight cases."

---

## 8. Optimizing Performance for Large Lists (v-virtual-scroll, v-memo) 🔴

### The problem

Rendering a list of 10,000 items creates 10,000 DOM nodes — slow initial render, slow scroll, high memory usage.

### v-virtual-scroll (Vuetify)

Virtual scrolling renders only the items currently visible in the viewport.

```vue
<!-- With Vuetify's v-virtual-scroll -->
<template>
  <v-virtual-scroll
    :items="allItems"
    :item-height="56"
    height="600"
  >
    <template #default="{ item }">
      <v-list-item :title="item.name" :subtitle="item.email">
        <template #append>
          <v-btn @click="select(item)">Select</v-btn>
        </template>
      </v-list-item>
    </template>
  </v-virtual-scroll>
</template>

<script setup>
const allItems = ref(Array.from({ length: 10000 }, (_, i) => ({
  id: i,
  name: `User ${i}`,
  email: `user${i}@example.com`,
})))
</script>
```

### Manual virtual scroll implementation

```vue
<script setup>
import { ref, computed } from 'vue'

const ITEM_HEIGHT = 50
const VISIBLE_COUNT = 20
const BUFFER = 5

const scrollTop = ref(0)
const containerRef = ref(null)

const items = ref(/* 10000 items */)

const visibleItems = computed(() => {
  const start = Math.max(0, Math.floor(scrollTop.value / ITEM_HEIGHT) - BUFFER)
  const end = Math.min(items.value.length, start + VISIBLE_COUNT + BUFFER * 2)
  return items.value.slice(start, end).map((item, i) => ({
    ...item,
    _top: (start + i) * ITEM_HEIGHT,
  }))
})

const totalHeight = computed(() => items.value.length * ITEM_HEIGHT)

function onScroll(e) {
  scrollTop.value = e.target.scrollTop
}
</script>

<template>
  <div
    ref="containerRef"
    style="height: 600px; overflow-y: auto; position: relative"
    @scroll="onScroll"
  >
    <!-- Spacer to maintain correct scroll height -->
    <div :style="{ height: totalHeight + 'px', position: 'relative' }">
      <div
        v-for="item in visibleItems"
        :key="item.id"
        :style="{ position: 'absolute', top: item._top + 'px', width: '100%' }"
        style="height: 50px"
      >
        {{ item.name }}
      </div>
    </div>
  </div>
</template>
```

### v-memo

`v-memo` skips re-rendering a subtree if the given dependency array hasn't changed. Think of it as `React.memo` but as a directive.

```vue
<template>
  <!-- Only re-render this item if id or selected changes -->
  <div
    v-for="item in list"
    :key="item.id"
    v-memo="[item.id, item.selected]"
  >
    <ExpensiveRow :data="item" />
  </div>
</template>
```

```vue
<!-- Common pattern: v-memo with v-for for large, complex lists -->
<script setup>
const selectedId = ref(null)

// Without v-memo: all 1000 rows re-render when selectedId changes
// With v-memo: only the 2 affected rows re-render (deselected + newly selected)
</script>

<template>
  <div v-for="item in items" :key="item.id" v-memo="[item.id === selectedId]">
    <ComplexListRow :item="item" :selected="item.id === selectedId" />
  </div>
</template>
```

> [!warning]
> `v-memo` with `v-for` requires keeping `v-memo` and `v-for` on the same element. Do not put `v-memo` on a parent of the `v-for` element.

### Other list optimization techniques

```vue
<script setup>
import { shallowRef, shallowReactive } from 'vue'

// shallowRef for large arrays — only watches the array reference, not contents
// Pair with explicit reassignment to trigger updates
const bigList = shallowRef([...data])

function addItem(item) {
  bigList.value = [...bigList.value, item]  // Reassign to trigger reactivity
}

// shallowReactive for lists — items are NOT made deeply reactive
const items = shallowReactive([...data])
</script>
```

> [!tip] Interview Answer Template
> "For large lists, I use two main strategies. Virtual scrolling (via Vuetify's `v-virtual-scroll` or a manual implementation) renders only visible items — turning 10,000 DOM nodes into ~20. `v-memo` is Vue 3's memoization directive: it skips diffing a subtree if the specified dependencies haven't changed, which is very efficient for long lists where only a few items change at a time. For the reactive data itself, `shallowRef` avoids deep reactivity on large arrays, reducing observer overhead."

---

## 9. Suspense in Vue 3 🟡

### What it is

`<Suspense>` is a built-in Vue 3 component that coordinates loading states for async components and async `setup()`. It displays a `#fallback` slot while async operations complete, then renders the `#default` slot.

### With async setup()

```vue
<!-- AsyncUserCard.vue — has async setup() -->
<script setup>
// Any top-level await makes this an async component
const user = await fetch('/api/user').then(r => r.json())
const posts = await fetch('/api/posts').then(r => r.json())
</script>

<template>
  <div>
    <h2>{{ user.name }}</h2>
    <p>{{ posts.length }} posts</p>
  </div>
</template>
```

```vue
<!-- Parent.vue — wraps async component in Suspense -->
<template>
  <Suspense>
    <!-- Default slot: shown when resolved -->
    <template #default>
      <AsyncUserCard />
    </template>

    <!-- Fallback slot: shown while loading -->
    <template #fallback>
      <div class="skeleton">Loading user...</div>
    </template>
  </Suspense>
</template>
```

### Error handling with Suspense

```vue
<!-- Parent.vue -->
<script setup>
import { ref, onErrorCaptured } from 'vue'

const error = ref(null)

onErrorCaptured((err) => {
  error.value = err
  return false  // Prevent error from propagating further
})
</script>

<template>
  <div v-if="error" class="error">
    {{ error.message }}
  </div>

  <Suspense v-else @pending="onPending" @resolve="onResolve" @fallback="onFallback">
    <template #default>
      <AsyncDashboard />
    </template>
    <template #fallback>
      <Spinner />
    </template>
  </Suspense>
</template>
```

### Nested Suspense

```vue
<template>
  <Suspense>
    <template #default>
      <!-- Outer resolves when AsyncHeader is ready -->
      <AsyncHeader />

      <!-- Inner Suspense — independent loading for the main content -->
      <Suspense>
        <template #default>
          <AsyncMainContent />
        </template>
        <template #fallback>
          <ContentSkeleton />
        </template>
      </Suspense>
    </template>
    <template #fallback>
      <PageSkeleton />
    </template>
  </Suspense>
</template>
```

> [!important]
> `<Suspense>` is still officially experimental in Vue 3, though it's widely used. The API is considered stable, but there may be edge cases. For production use, consider also handling errors via `onErrorCaptured` since `<Suspense>` itself doesn't catch async errors.

> [!tip] Interview Answer Template
> "`<Suspense>` in Vue 3 coordinates async loading for components with async `setup()`. While awaited promises resolve, `<Suspense>` shows the `#fallback` slot — a loading skeleton or spinner. Once all async setup is complete, it switches to the `#default` slot. You can nest `<Suspense>` components for granular loading states, and handle errors with `onErrorCaptured` on the parent."

---

## 10. ref vs shallowRef in Vue 3 🟡

### ref — deep reactivity

`ref()` creates a deeply reactive reference. If the value is an object, Vue recursively wraps it in a `reactive()` Proxy, making every nested property reactive.

```js
import { ref, watch } from 'vue'

const user = ref({
  name: 'Alice',
  address: {
    city: 'Paris',
    zip: '75001',
  }
})

// All of these trigger watchers:
user.value.name = 'Bob'              // ✓ Triggers
user.value.address.city = 'Lyon'    // ✓ Triggers (deeply reactive)
user.value.address.zip = '69001'    // ✓ Triggers

watch(user, () => console.log('changed'), { deep: true })
```

### shallowRef — surface reactivity only

`shallowRef()` makes only the `.value` itself reactive — not the object it holds. Nested property mutations do NOT trigger updates.

```js
import { shallowRef, triggerRef } from 'vue'

const bigList = shallowRef([...initialData])  // 10,000 items

// This triggers reactivity — reassigning .value
bigList.value = [...bigList.value, newItem]   // ✓ Triggers

// This does NOT trigger reactivity — mutating nested content
bigList.value.push(newItem)   // ✗ Does NOT trigger update

// Force trigger after manual mutation
bigList.value.push(newItem)
triggerRef(bigList)            // Manually trigger update
```

### Performance comparison

```js
// ref — deep proxy overhead on large objects
const deepState = ref({
  users: largeArray,        // All 10,000 objects proxied
  products: anotherBigArray,
})

// shallowRef — zero overhead for nested data
const shallowState = shallowRef({
  users: largeArray,        // NOT proxied — reads are direct object access
  products: anotherBigArray,
})
// Trigger update by reassigning:
shallowState.value = { ...shallowState.value, users: updatedUsers }
```

### When to use each

| Scenario | Use |
|----------|-----|
| Small reactive objects, form data | `ref` |
| Large arrays (1000+ items) | `shallowRef` |
| Frequently replaced objects | `shallowRef` |
| External data that should be read-only internally | `shallowRef` + `readonly` |
| Deep mutation needed | `ref` or `reactive` |

```js
// shallowRef pattern for table data
const tableData = shallowRef([])
const loading = ref(false)

async function fetchData() {
  loading.value = true
  const result = await api.getTableData()
  tableData.value = result  // Reassign triggers update
  loading.value = false
}
```

> [!tip] Interview Answer Template
> "`ref` creates a deeply reactive reference — if the value is an object, Vue proxies all nested properties, which is convenient but adds overhead for large datasets. `shallowRef` only watches the `.value` reference itself; nested mutations don't trigger updates. This makes `shallowRef` much faster for large arrays or frequently replaced objects, because Vue doesn't traverse the entire structure. The tradeoff is you must reassign `.value` (or call `triggerRef`) instead of mutating in place."

---

## 11. Teleport in Vue.js 🟡

### What it is

`<Teleport>` moves a component's rendered DOM to a different location in the document — outside the component's normal DOM tree — while keeping it part of the Vue component tree logically.

### Why it's needed

Modals, tooltips, and dropdowns positioned with `position: fixed` or `position: absolute` can be broken by parent elements with `overflow: hidden`, `transform`, or `z-index` stacking contexts. Teleporting them to `<body>` avoids these issues.

```vue
<!-- Modal.vue -->
<script setup>
const props = defineProps({ isOpen: Boolean })
const emit = defineEmits(['close'])
</script>

<template>
  <!-- Teleport renders the modal directly inside <body>,
       even though this component is nested deep in the tree -->
  <Teleport to="body">
    <div v-if="isOpen" class="modal-overlay" @click.self="emit('close')">
      <div class="modal-content">
        <slot />
        <button @click="emit('close')">Close</button>
      </div>
    </div>
  </Teleport>
</template>
```

```vue
<!-- DeepChild.vue — used deep in a nested layout with overflow: hidden -->
<template>
  <div class="card" style="overflow: hidden; position: relative;">
    <p>Card content</p>
    <!-- Without Teleport: tooltip would be clipped by overflow: hidden -->
    <!-- With Teleport: tooltip renders in <body>, never clipped -->
    <Teleport to="body">
      <div class="tooltip" v-show="showTooltip">Tooltip text</div>
    </Teleport>
    <button @mouseenter="showTooltip = true" @mouseleave="showTooltip = false">
      Hover me
    </button>
  </div>
</template>
```

### Teleport to custom targets

```vue
<template>
  <!-- Teleport to a specific existing element -->
  <Teleport to="#modals-container">
    <MyModal />
  </Teleport>

  <!-- Teleport to CSS selector -->
  <Teleport to=".portal-target">
    <Notification />
  </Teleport>

  <!-- Disable teleport (renders inline, useful during testing) -->
  <Teleport to="body" :disabled="isTesting">
    <Modal />
  </Teleport>
</template>
```

### Multiple teleports to same target

```vue
<!-- Multiple teleports to the same target render in order -->
<Teleport to="#notifications">
  <div>First notification</div>  <!-- Renders first -->
</Teleport>

<Teleport to="#notifications">
  <div>Second notification</div> <!-- Renders second (appended) -->
</Teleport>
```

> [!important]
> The teleport target must exist in the DOM before the `<Teleport>` is mounted. If teleporting to `body`, it's always safe. For custom targets, ensure the element exists (e.g., in `index.html`), or — since Vue 3.5 — add the `defer` prop (`<Teleport defer to="#late-div">`) to resolve the target after the rest of the app has mounted in the same tick.

> [!tip] Interview Answer Template
> "`<Teleport>` lets you render a component's output at a different DOM location — typically `<body>` — while keeping it logically part of the Vue component tree. Component-emitted events, props, slots and provide/inject follow the Vue hierarchy; native DOM events, however, bubble through the teleported element's real DOM location (e.g. `<body>`), not through the parent's DOM. The primary use case is modals, tooltips, and dropdowns that break visually when rendered inside containers with `overflow: hidden` or `transform` applied. It's Vue's equivalent of React portals."

---

## Bonus: Vue 2 vs Vue 3 Key Differences

| Feature | Vue 2 | Vue 3 |
|---------|-------|-------|
| **Reactivity** | `Object.defineProperty` | ES6 `Proxy` |
| **New property detection** | `Vue.set()` required | Automatic |
| **API style** | Options API primary | Composition API primary (Options still supported) |
| **Component setup** | `data()`, `methods`, `computed` | `setup()` / `<script setup>` |
| **TypeScript** | Limited support | First-class TS support |
| **Multiple root elements** | Not allowed (single root) | Allowed (Fragments) |
| **Async components** | `() => import(...)` | `defineAsyncComponent()` |
| **Teleport** | Not available (`portal-vue` library) | Built-in `<Teleport>` |
| **Suspense** | Not available | Built-in `<Suspense>` |
| **v-model** | `:value` + `@input` | `:modelValue` + `@update:modelValue` |
| **Multiple v-model** | `.sync` modifier (deprecated) | Named v-model (`v-model:prop`) |
| **Filters** | `\| filterName` | Removed (use methods/computed) |
| **$children** | Available | Removed |
| **Global API** | `Vue.component()`, `Vue.use()` | `app.component()`, `app.use()` |
| **Lifecycle hooks** | `beforeDestroy`, `destroyed` | `beforeUnmount`, `unmounted` |
| **Emits declaration** | Not required | `defineEmits()` recommended |
| **Performance** | Slower diffing | Optimized compiler (hoisting, patch flags) |

---

## Bonus: Options API vs Composition API Comparison

```vue
<!-- Options API — Vue 2 style, still valid in Vue 3 -->
<script>
export default {
  name: 'UserCard',
  props: { userId: Number },
  data() {
    return {
      user: null,
      loading: true,
    }
  },
  computed: {
    displayName() {
      return this.user ? `${this.user.firstName} ${this.user.lastName}` : ''
    }
  },
  watch: {
    userId: {
      immediate: true,
      async handler(id) {
        this.loading = true
        this.user = await fetchUser(id)
        this.loading = false
      }
    }
  },
  methods: {
    async refresh() {
      this.user = await fetchUser(this.userId)
    }
  },
  mounted() {
    console.log('mounted')
  },
}
</script>
```

```vue
<!-- Composition API — Vue 3 modern style -->
<script setup>
import { ref, computed, watch, onMounted } from 'vue'

const props = defineProps({ userId: Number })

const user = ref(null)
const loading = ref(true)

const displayName = computed(() =>
  user.value ? `${user.value.firstName} ${user.value.lastName}` : ''
)

async function refresh() {
  user.value = await fetchUser(props.userId)
}

watch(() => props.userId, async (id) => {
  loading.value = true
  user.value = await fetchUser(id)
  loading.value = false
}, { immediate: true })

onMounted(() => {
  console.log('mounted')
})
</script>
```

### Key Differences

| Aspect | Options API | Composition API |
|--------|------------|----------------|
| **Organization** | By option type (data, methods, computed) | By feature/concern |
| **Logic reuse** | Mixins (fragile, namespace conflicts) | Composables (clean, explicit) |
| **TypeScript** | Limited inference | Full inference |
| **Code size** | More boilerplate | Less boilerplate |
| **`this` access** | Everywhere | Not needed |
| **Readability** | Familiar to beginners | Better for complex components |
| **Tree shaking** | Less efficient | Better (only import what you use) |

> [!tip]
> Options API is NOT deprecated and works perfectly in Vue 3. Choose Composition API for new projects because of better TypeScript support and composable reuse patterns.

---

## Bonus: Vue Lifecycle Hooks Reference Table

| Hook | When it runs | Common use |
|------|-------------|-----------|
| `setup()` | Before everything — no DOM yet | Reactive state, composables |
| `onBeforeMount` | Before component is mounted to DOM | Rarely used |
| `onMounted` | After component is in DOM | DOM access, init third-party libs |
| `onBeforeUpdate` | Before DOM re-render | Read DOM before update |
| `onUpdated` | After DOM re-render | Access updated DOM |
| `onBeforeUnmount` | Before component is destroyed | Cleanup setup |
| `onUnmounted` | After component is destroyed | Cancel timers, subscriptions |
| `onErrorCaptured` | When child throws an error | Error boundaries |
| `onActivated` | When KeepAlive component activates | Resume timers, refresh data |
| `onDeactivated` | When KeepAlive component deactivates | Pause timers |
| `onServerPrefetch` | SSR only — before render | Server-side data fetching |

```vue
<script setup>
import {
  onBeforeMount, onMounted,
  onBeforeUpdate, onUpdated,
  onBeforeUnmount, onUnmounted,
  onErrorCaptured, onActivated, onDeactivated
} from 'vue'

onMounted(() => {
  // DOM is available — initialize maps, charts, third-party libraries
  const map = new MapLibrary(mapContainer.value)
})

onBeforeUnmount(() => {
  // Clean up before removal — clear intervals, remove event listeners
  clearInterval(pollingInterval)
  window.removeEventListener('resize', handleResize)
})

onErrorCaptured((err, instance, info) => {
  console.error(`Error in ${info}:`, err)
  return false // Prevent propagation
})
</script>
```

### Vue 2 vs Vue 3 Lifecycle Hook Names

| Vue 2 | Vue 3 (Composition) | Vue 3 (Options) |
|-------|---------------------|-----------------|
| `beforeCreate` | (use `setup()`) | `beforeCreate` |
| `created` | (use `setup()`) | `created` |
| `beforeMount` | `onBeforeMount` | `beforeMount` |
| `mounted` | `onMounted` | `mounted` |
| `beforeUpdate` | `onBeforeUpdate` | `beforeUpdate` |
| `updated` | `onUpdated` | `updated` |
| `beforeDestroy` | `onBeforeUnmount` | `beforeUnmount` |
| `destroyed` | `onUnmounted` | `unmounted` |

---

## Bonus: Pinia vs Vuex Basics

### Pinia (Vue 3, recommended)

```js
// stores/useUserStore.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // State
  const user = ref(null)
  const isLoggedIn = computed(() => user.value !== null)

  // Actions (async OK)
  async function login(credentials) {
    user.value = await authApi.login(credentials)
  }

  function logout() {
    user.value = null
  }

  return { user, isLoggedIn, login, logout }
})
```

```vue
<script setup>
import { useUserStore } from '@/stores/useUserStore'
import { storeToRefs } from 'pinia'

const store = useUserStore()

// storeToRefs preserves reactivity when destructuring
const { user, isLoggedIn } = storeToRefs(store)

// Actions can be destructured directly (no storeToRefs needed for functions)
const { login, logout } = store
</script>
```

### Vuex 4 (legacy, Vue 2/3)

```js
// store/index.js
import { createStore } from 'vuex'

export default createStore({
  state: {
    user: null,
  },
  getters: {
    isLoggedIn: state => state.user !== null,
  },
  mutations: {
    SET_USER(state, user) {
      state.user = user
    },
  },
  actions: {
    async login({ commit }, credentials) {
      const user = await authApi.login(credentials)
      commit('SET_USER', user)
    },
  },
  modules: {
    cart: cartModule,
  }
})
```

### Pinia vs Vuex Comparison

| Feature | Pinia | Vuex 4 |
|---------|-------|--------|
| **TypeScript** | First-class | Requires manual typing |
| **Mutations** | No (actions do everything) | Required for state changes |
| **Devtools** | Full support | Full support |
| **Code style** | Composition API style | Options style |
| **Modules** | Multiple stores (flat) | Namespaced modules (nested) |
| **Bundle size** | ~1.5kb (per Pinia docs) | Larger |
| **SSR** | Built-in support | Manual setup |
| **Plugins** | Simple plugin API | Plugin API |
| **Official status** | Official (recommended) | Maintained but superseded |

> [!important]
> Pinia is the officially recommended state management library for Vue 3. Vuex is still maintained but new projects should use Pinia. The Vue team considers Pinia the successor to Vuex.

> [!tip] Interview Answer Template
> "Pinia is the official Vue 3 state manager — it drops Vuex's mutation/action split and just uses actions for all state changes. Each store is defined with `defineStore()` and can use either the Options or Composition API style. Pinia has first-class TypeScript support, no need for `this`, and is very lightweight. Vuex 4 still works in Vue 3, but all new projects should use Pinia."
