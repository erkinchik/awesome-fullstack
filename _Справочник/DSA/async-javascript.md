> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Асинхронный JavaScript]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Async JavaScript Challenges

## Table of Contents

| #   | Topic                                                                                                  | Difficulty |
| --- | ------------------------------------------------------------------------------------------------------ | ---------- |
| —   | [[#Theory — The Event Loop]]                                                                           | —          |
| 1   | [[#1. Promises Execution Order 🟢\|Promises Execution Order]]                                          | 🟢 Easy    |
| 2   | [[#2. promiseObject() — Wrap Object Values 🟢\|promiseObject() — Wrap Object Values]]                  | 🟢 Easy    |
| 3   | [[#3. Custom useFetch() Hook 🟡\|Custom useFetch() Hook]]                                              | 🟡 Medium  |
| 4   | [[#4. Tricky Async Node.js Flow 🟡\|Tricky Async Node.js Flow]]                                        | 🟡 Medium  |
| 5   | [[#5. Optimize React Rerenders 🟡\|Optimize React Rerenders]]                                          | 🟡 Medium  |
| 6   | [[#6. How Many Renderings? 🟡\|How Many Renderings?]]                                                  | 🟡 Medium  |
| 7   | [[#7. Lydia Hallie #30 — setTimeout in Loop 🟢\|Lydia Hallie #30 — setTimeout in Loop]]                | 🟢 Easy    |
| 8   | [[#8. Lydia Hallie #45 — Promise.resolve Chain 🟡\|Lydia Hallie #45 — Promise.resolve Chain]]          | 🟡 Medium  |
| 9   | [[#9. Lydia Hallie #82 — async + .call() 🟡\|Lydia Hallie #82 — async + .call()]]                      | 🟡 Medium  |
| 10  | [[#10. Lydia Hallie #133 — Chained Promises 🔴\|Lydia Hallie #133 — Chained Promises]]                 | 🔴 Hard    |
| 11  | [[#11. Lydia Hallie #124 — Generator + Promise 🔴\|Lydia Hallie #124 — Generator + Promise]]           | 🔴 Hard    |
| 12  | [[#12. Lydia Hallie #130 — Promise.resolve in async 🟡\|Lydia Hallie #130 — Promise.resolve in async]] | 🟡 Medium  |
| 13  | [[#13. Lydia Hallie #152 — Nested Promise Chains 🔴\|Lydia Hallie #152 — Nested Promise Chains]]       | 🔴 Hard    |
| —   | [[#Interview Live-Coding Patterns (Concurrency)]]                                                       | —          |

---

## Theory — The Event Loop

### How JavaScript Executes Code

JavaScript is **single-threaded** — it can only do one thing at a time. The Event Loop is the mechanism that coordinates asynchronous work.

```
┌─────────────────────────────────────────────────────────────┐
│                        CALL STACK                           │
│  (synchronous code runs here, one frame at a time)          │
└──────────────────────────┬──────────────────────────────────┘
                           │ stack is empty?
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    MICROTASK QUEUE                          │
│  Promise callbacks (.then/.catch/.finally)                  │
│  queueMicrotask()                                           │
│  MutationObserver callbacks                                 │
│  async/await continuations                                  │
│                                                             │
│  Drained COMPLETELY before moving to macrotask queue        │
└──────────────────────────┬──────────────────────────────────┘
                           │ microtask queue empty?
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    MACROTASK QUEUE                          │
│  setTimeout / setInterval callbacks                         │
│  I/O callbacks (Node.js fs, network)                        │
│  UI rendering (browser)                                     │
│  setImmediate (Node.js)                                     │
│                                                             │
│  ONE task is taken per event loop iteration                 │
└─────────────────────────────────────────────────────────────┘
```

### The Golden Rules

1. **Synchronous code runs first** — the entire call stack must empty before anything async runs.
2. **Microtasks run before macrotasks** — after the stack empties, the entire microtask queue is drained before touching the macrotask queue.
3. **Microtasks can queue more microtasks** — a `.then()` inside a `.then()` is still a microtask and runs before any `setTimeout`.
4. **`async/await` desugars to Promises** — `await` suspends the current async function and queues its continuation as a microtask.
5. **`setTimeout(fn, 0)` is not instant** — it schedules a macrotask, which runs after all microtasks complete.

### Promise Execution Order Rules

```js
// Rule: .then() callbacks are always asynchronous (microtask)
Promise.resolve(1).then(v => console.log(v)); // microtask
console.log('sync');
// Output: 'sync', 1

// Rule: Promise constructor executor is synchronous
new Promise(resolve => {
  console.log('executor'); // runs NOW
  resolve(1);
}).then(v => console.log(v)); // queued as microtask
console.log('after new Promise');
// Output: 'executor', 'after new Promise', 1
```

### async/await Under the Hood

```js
async function foo() {
  const result = await somePromise;
  console.log(result); // this line is a microtask continuation
}

// Equivalent to:
function foo() {
  return somePromise.then(result => {
    console.log(result);
  });
}
```

> [!important]
> Every `await` introduces a microtask checkpoint. Code after `await` only runs after the awaited value resolves AND all previously queued microtasks have completed.

---

## 1. Promises Execution Order 🟢

### The Puzzle

Predict the exact output:

```js
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve()
  .then(() => console.log('3'))
  .then(() => console.log('4'));

async function asyncFunc() {
  console.log('5');
  await Promise.resolve();
  console.log('6');
}

asyncFunc();

console.log('7');
```

### Answer

```
1
5
7
3
6
4
2
```

### Step-by-Step Explanation

| Step | What runs | Queue state after |
|------|-----------|-------------------|
| 1 | `console.log('1')` — sync | macrotask: [setTimeout cb] |
| 2 | `setTimeout` registers cb | macrotask: [cb2] |
| 3 | `Promise.resolve().then(→3)` registers | microtask: [→3] |
| 4 | `asyncFunc()` called — `console.log('5')` runs sync | microtask: [→3] |
| 5 | `await Promise.resolve()` — suspends asyncFunc, queues continuation | microtask: [→3, asyncFunc cont.] |
| 6 | `console.log('7')` — sync | — |
| 7 | Stack empty → drain microtasks: `→3` runs → `console.log('3')`, queues `→4` | microtask: [asyncFunc cont., →4] |
| 8 | asyncFunc continuation: `console.log('6')` | microtask: [→4] |
| 9 | `→4` runs: `console.log('4')` | microtask: [] |
| 10 | Microtasks empty → take macrotask: `console.log('2')` | — |

> [!tip]
> The key insight: `asyncFunc()` is called synchronously, so `console.log('5')` inside it runs before `console.log('7')`. But everything after the first `await` is deferred.

> [!warning]
> Many people guess `3` comes before `6`. Remember: both the Promise `.then('3')` callback and the asyncFunc continuation after `await` are microtasks queued at roughly the same time — but `→3` was queued first (before `asyncFunc` hit its `await`).

---

## 2. promiseObject() — Wrap Object Values 🟢

### The Puzzle

Write a function `promiseObject(obj)` that takes an object and returns a new object where every value is wrapped in `Promise.resolve()`.

```js
const input = { a: 1, b: 'hello', c: true };
const result = promiseObject(input);
// result.a should be a Promise that resolves to 1
// result.b should be a Promise that resolves to 'hello'
// result.c should be a Promise that resolves to true
```

### Solution

```js
function promiseObject(obj) {
  // Use Object.fromEntries to rebuild the object with the same keys
  // but wrap each value in Promise.resolve()
  return Object.fromEntries(
    Object.entries(obj).map(([key, value]) => [key, Promise.resolve(value)])
  );
}

// Usage
const input = { a: 1, b: 'hello', c: true };
const result = promiseObject(input);

result.a.then(v => console.log(v)); // 1
result.b.then(v => console.log(v)); // 'hello'

// To resolve all at once:
Promise.all(Object.values(result)).then(values => console.log(values));
// [1, 'hello', true]
```

### Alternative with reduce

```js
function promiseObject(obj) {
  return Object.keys(obj).reduce((acc, key) => {
    acc[key] = Promise.resolve(obj[key]);
    return acc;
  }, {});
}
```

> [!tip]
> `Promise.resolve(value)` is idempotent for Promises — if `value` is already a Promise, it returns that same Promise (or a Promise that adopts its state). So this function is safe to call on objects that already have some Promise values.

> [!warning]
> Do not use `new Promise(resolve => resolve(value))` — it creates unnecessary overhead. `Promise.resolve(value)` is the correct, efficient way to wrap a value.

---

## 3. Custom useFetch() Hook 🟡

### The Puzzle

Write a custom `useFetch(url)` React hook that:
- Fetches data when the URL changes
- Returns `{ data, loading, error }`
- Cleans up properly using `AbortController` (prevents state updates on unmounted components)

### Solution

```js
import { useState, useEffect } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Guard: don't fetch if no URL provided
    if (!url) {
      setLoading(false);
      return;
    }

    // Create AbortController for this fetch request
    const controller = new AbortController();
    const signal = controller.signal;

    // Reset state for new fetch
    setLoading(true);
    setData(null);
    setError(null);

    const fetchData = async () => {
      try {
        const response = await fetch(url, { signal });

        // Check HTTP status (fetch only rejects on network errors)
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }

        const result = await response.json();

        // Only update state if the component is still mounted
        // (AbortController handles this: if aborted, the await above throws)
        setData(result);
      } catch (err) {
        // AbortError is expected on cleanup — don't treat as real error
        if (err.name !== 'AbortError') {
          setError(err.message);
        }
      } finally {
        // Only runs if not aborted
        if (!signal.aborted) {
          setLoading(false);
        }
      }
    };

    fetchData();

    // Cleanup function: cancel the fetch if component unmounts or url changes
    return () => {
      controller.abort();
    };
  }, [url]); // Re-run effect whenever URL changes

  return { data, loading, error };
}

// Usage in a component
function UserProfile({ userId }) {
  const { data, loading, error } = useFetch(
    userId ? `https://api.example.com/users/${userId}` : null
  );

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!data) return null;

  return <div>{data.name}</div>;
}
```

> [!tip]
> The `AbortController` pattern solves the classic React bug: if a user navigates away before a fetch completes, the fetch resolves and calls `setState` on an unmounted component. React 18+ doesn't warn about this anymore, but it's still a memory leak and can cause bugs in strict mode double-invocation.

> [!warning]
> **Do not** put `async` directly on the `useEffect` callback: `useEffect(async () => {...})` — this makes the callback return a Promise, not a cleanup function. React expects the cleanup function (or nothing) to be returned synchronously. Always define an inner `async` function and call it.

---

## 4. Tricky Async Node.js Flow 🟡

### The Puzzle

Predict the output:

```js
const fs = require('fs');

console.log('start');

setTimeout(() => console.log('timeout 1'), 0);
setTimeout(() => console.log('timeout 2'), 0);

Promise.resolve()
  .then(() => {
    console.log('promise 1');
    setTimeout(() => console.log('timeout 3'), 0);
    return Promise.resolve('nested');
  })
  .then(v => console.log('promise 2:', v));

setImmediate(() => console.log('immediate'));

console.log('end');
```

### Answer

```
start
end
promise 1
promise 2: nested
timeout 1
timeout 2
immediate
timeout 3
```

### Step-by-Step Explanation

1. **`start`** — synchronous
2. Two `setTimeout` callbacks registered in macrotask queue
3. `Promise.resolve().then(→ promise1)` — registers microtask
4. `setImmediate` registered in the check phase queue (Node.js specific)
5. **`end`** — synchronous, stack empties
6. **Microtask queue drains:**
   - `→ promise1` runs → prints `promise 1`, schedules `timeout 3` setTimeout, returns `Promise.resolve('nested')`
   - Returning a resolved promise from `.then()` adds another microtask tick before the next `.then()` runs
   - `→ promise2` runs → prints `promise 2: nested`
7. **Macrotask queue:** `timeout 1`, `timeout 2` run (registered before `timeout 3`)
8. **Check phase (Node.js):** `immediate` runs
9. **`timeout 3`** — registered after the first two, runs last

> [!tip]
> In Node.js, `setImmediate` runs in the "check phase" of the event loop, after I/O callbacks but conceptually similar to a macrotask. `setTimeout(fn, 0)` vs `setImmediate` ordering can vary if not inside an I/O callback — but `setImmediate` always runs before the next round of `setTimeout` timers that were scheduled after the current phase.

> [!warning]
> `Promise.resolve('nested')` returned from a `.then()` does NOT immediately resolve — it schedules an additional microtask tick. This is why `promise 2: nested` prints after `promise 1` rather than inline.

---

## 5. Optimize React Rerenders 🟡

### The Puzzle

The following component has serious performance issues. Identify the problems and fix them:

```jsx
// BUGGY VERSION
function ParentComponent({ items }) {
  const [count, setCount] = useState(0);
  const [filter, setFilter] = useState('');

  // Problem areas — can you spot them?
  const expensiveList = items.filter(item =>
    item.name.toLowerCase().includes(filter.toLowerCase())
  );

  const handleClick = () => {
    setCount(c => c + 1);
  };

  const handleItemDelete = (id) => {
    console.log('delete', id);
    // imagine API call here
  };

  return (
    <div>
      <button onClick={handleClick}>Count: {count}</button>
      <input value={filter} onChange={e => setFilter(e.target.value)} />
      <ExpensiveList items={expensiveList} onDelete={handleItemDelete} />
    </div>
  );
}

const ExpensiveList = ({ items, onDelete }) => {
  console.log('ExpensiveList rendered'); // renders on EVERY parent rerender
  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
};
```

### Solution — Fixed Version

```jsx
import { useState, useMemo, useCallback, memo } from 'react';

// Fix 3: Wrap ExpensiveList in React.memo so it only rerenders
// when its props (items or onDelete) actually change
const ExpensiveList = memo(({ items, onDelete }) => {
  console.log('ExpensiveList rendered'); // now only logs when items or onDelete change
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>
          {item.name}
          <button onClick={() => onDelete(item.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
});

function ParentComponent({ items }) {
  const [count, setCount] = useState(0);
  const [filter, setFilter] = useState('');

  // Fix 1: useMemo — only recompute filteredList when items or filter changes
  // Without this, the filter runs on EVERY rerender (including count changes)
  const expensiveList = useMemo(
    () => items.filter(item =>
      item.name.toLowerCase().includes(filter.toLowerCase())
    ),
    [items, filter] // dependencies
  );

  const handleClick = () => {
    setCount(c => c + 1);
  };

  // Fix 2: useCallback — stabilize the function reference
  // Without this, a new function is created every render, causing
  // React.memo on ExpensiveList to always see a "new" onDelete prop
  const handleItemDelete = useCallback((id) => {
    console.log('delete', id);
    // API call here
  }, []); // no dependencies — the function doesn't close over any state

  return (
    <div>
      <button onClick={handleClick}>Count: {count}</button>
      <input value={filter} onChange={e => setFilter(e.target.value)} />
      <ExpensiveList items={expensiveList} onDelete={handleItemDelete} />
    </div>
  );
}
```

### Problems Identified

| Problem | Impact | Fix |
|---------|--------|-----|
| `filter()` called on every render | Expensive computation wasted when only `count` changes | `useMemo` |
| `handleItemDelete` recreated every render | New function reference breaks `React.memo` | `useCallback` |
| `ExpensiveList` not memoized | Rerenders on every parent render | `React.memo` |

> [!tip]
> `React.memo` + `useCallback` must be used together. `memo` does a shallow comparison of props — if `onDelete` is a new function reference each render (without `useCallback`), `memo` will still rerender because `prevProps.onDelete !== nextProps.onDelete`.

> [!warning]
> Don't over-optimize. `useMemo` and `useCallback` have a cost (memory + comparison work). Only apply them when: (1) you have a measurably slow computation, or (2) a child component uses `React.memo` and receives the value as a prop.

---

## 6. How Many Renderings? 🟡

### The Puzzle

How many times does `App` render? How many times does `Child` render?

```jsx
function Child({ value }) {
  console.log('Child render');
  return <div>{value}</div>;
}

function App() {
  console.log('App render');
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);

  useEffect(() => {
    setA(1);
    setB(2);
  }, []);

  return <Child value={a + b} />;
}
```

### Answer

**App renders: 2 times**
**Child renders: 2 times**

### Explanation

| Render | What triggered it | `a` | `b` | `Child value` |
|--------|------------------|-----|-----|---------------|
| Render 1 | Initial mount | 0 | 0 | 0 |
| After render 1 | `useEffect` fires, calls `setA(1)` and `setB(2)` | — | — | — |
| Render 2 | React batches `setA` + `setB` into ONE rerender | 1 | 2 | 3 |

**React 18 automatic batching** is the key: in React 18, `setA(1)` and `setB(2)` inside `useEffect` are batched into a single rerender. In React 17 and earlier (inside async contexts like setTimeout/Promise), they would each trigger a separate rerender (3 renders total).

```jsx
// To force unbatched updates in React 18 (rarely needed):
import { flushSync } from 'react-dom';

useEffect(() => {
  flushSync(() => setA(1)); // triggers rerender immediately
  flushSync(() => setB(2)); // triggers another rerender immediately
}, []);
// With flushSync: 3 renders
```

> [!tip]
> React 18 introduced automatic batching for ALL state updates — including those inside `setTimeout`, `Promise.then`, and native event handlers. Previously, only React event handlers (like `onClick`) were batched.

> [!warning]
> `useEffect` runs after the browser has painted the initial render. So the sequence is: render 1 → browser paint → useEffect runs → setState → render 2. Child re-renders whenever its parent re-renders (unless wrapped in `React.memo`).

---

## 7. Lydia Hallie #30 — setTimeout in Loop 🟢

### The Puzzle

What is the output?

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1);
}
```

### Answer

```
3
3
3
```

### Explanation

`var` is **function-scoped** (or global if not inside a function). All three `setTimeout` callbacks share the **same `i` variable**. By the time the `setTimeout` callbacks fire (after 1ms), the `for` loop has already completed and `i` is `3`.

### Fix #1 — Use `let` (block-scoped)

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1);
}
// Output: 0, 1, 2
// Each iteration creates a NEW binding for i
```

### Fix #2 — IIFE (for older environments)

```js
for (var i = 0; i < 3; i++) {
  ((j) => {
    setTimeout(() => console.log(j), 1);
  })(i);
}
// Output: 0, 1, 2
// j is a new parameter copy per IIFE invocation
```

### Fix #3 — Pass i as argument to setTimeout

```js
for (var i = 0; i < 3; i++) {
  setTimeout(console.log, 1, i); // third arg is passed to the callback
}
// Output: 0, 1, 2
```

> [!tip]
> `let` and `const` are block-scoped — each iteration of a `for` loop creates a new binding. This is why `let` in a `for` loop "just works" for closures while `var` does not.

> [!warning]
> This is one of the most common interview questions about JavaScript closures. Knowing all three fixes demonstrates strong understanding of scope, closures, and the event loop.

---

## 8. Lydia Hallie #45 — Promise.resolve Chain 🟡

### The Puzzle

What is the output?

```js
Promise.resolve(1)
  .then(x => x + 1)
  .then(x => {
    throw new Error('My Error!');
  })
  .catch(() => 1)
  .then(x => x + 1)
  .then(x => console.log(x))
  .catch(console.error);
```

### Answer

```
2
```

### Step-by-Step

| Step | `.then` / `.catch` | Input | Output |
|------|--------------------|-------|--------|
| 1 | `.then(x => x + 1)` | `1` | `2` |
| 2 | `.then(x => { throw new Error(...) })` | `2` | throws → rejected |
| 3 | `.catch(() => 1)` | Error | `1` (catches error, returns 1) |
| 4 | `.then(x => x + 1)` | `1` | `2` |
| 5 | `.then(x => console.log(x))` | `2` | prints `2`, returns `undefined` |
| 6 | `.catch(console.error)` | `undefined` | not called (no error) |

### Key Insight

`.catch(handler)` is syntactic sugar for `.then(undefined, handler)`. When a `.catch()` handler runs and returns a value (not throwing), the promise **resolves** with that value and the chain continues with `.then()` normally.

> [!tip]
> `.catch()` doesn't "end" the chain — it recovers from rejection and passes a resolved value forward. Think of it as error recovery middleware.

> [!warning]
> If `.catch()` itself throws an error, the promise remains rejected and flows to the next `.catch()` in the chain (skipping any `.then()` handlers).

---

## 9. Lydia Hallie #82 — async + .call() 🟡

### The Puzzle

What is the output?

```js
const name = 'Lydia';
const age = 21;

class Person {
  constructor() {
    this.name = 'Sarah';
    this.age = 18;
  }
}

function sayHi() {
  console.log(this.name);
}

function sayHiAsync() {
  return async function() {
    await Promise.resolve();
    console.log(this.name);
  };
}

sayHi.call(new Person());
sayHiAsync().call(new Person());
```

### Answer

```
Sarah
undefined
```

### Explanation

**`sayHi.call(new Person())`:**
- `this` inside `sayHi` is set to the `new Person()` instance
- `this.name` is `'Sarah'` ✓

**`sayHiAsync().call(new Person())`:**
- `sayHiAsync()` returns an `async function`
- `.call(new Person())` invokes that async function with `this = new Person()`
- BUT: `await Promise.resolve()` causes the async function to suspend
- When it resumes, `this` in a regular `async function` is **not preserved** through the await if strict mode or arrow function concerns apply

Actually, the real output depends on environment. In non-strict mode with `this` being a `Person` instance:

```js
// The async function is a regular function (not arrow)
// .call() DOES set this correctly
// After await, this is still the Person instance
// BUT: if run as a module (strict mode), this would be the Person instance

// The catch: in some environments/transpilers, the answer is 'Sarah'
// In others, if the async function loses this context, it's undefined
```

The classic Lydia Hallie answer notes that arrow functions don't have their own `this`. A regular `async function` combined with `.call()` should preserve `this`. The subtlety is that without strict mode, a lost `this` defaults to the global object where `name` might be `'Lydia'`.

> [!tip]
> Arrow functions capture `this` lexically at creation time. Regular `async functions` have their own `this` that can be set with `.call()`, `.apply()`, or `.bind()`.

> [!warning]
> `await` does not lose `this` binding in a regular async function. The tricky part of this question is understanding that the `async function` expression returned by `sayHiAsync()` is a **regular function** (not arrow), so `.call()` works normally.

---

## 10. Lydia Hallie #133 — Chained Promises 🔴

### The Puzzle

What is the output?

```js
async function one() {
  resolve();
}

const { promise, resolve } = Promise.withResolvers();

one();

promise.then(() => console.log('promise resolved'));

async function two() {
  console.log('in two');
  await promise;
  console.log('after await in two');
}

two();

console.log('last line');
```

### Answer

```
in two
last line
promise resolved
after await in two
```

### Step-by-Step

1. `async function one()` is defined (not called yet)
2. `Promise.withResolvers()` creates a pending promise and exposes `resolve`
3. `one()` is called → calls `resolve()` → the promise is now resolved (but `.then` callbacks are microtasks, not run yet)
4. `promise.then(→ 'promise resolved')` — registers microtask (but not yet run)
5. `two()` is called:
   - **`console.log('in two')`** — sync
   - `await promise` — promise is already resolved, but `await` still yields (schedules continuation as microtask)
6. **`console.log('last line')`** — sync, stack empties
7. Microtask queue drains in order:
   - `→ 'promise resolved'` runs first (registered in step 4)
   - `two()` continuation runs → **`console.log('after await in two')`**

> [!tip]
> `Promise.withResolvers()` is a newer API (ES2024) that returns `{ promise, resolve, reject }` — equivalent to extracting resolve/reject from `new Promise((res, rej) => {...})`. It's very useful for cases where you need to resolve a promise from outside its constructor.

> [!warning]
> Even when `await`-ing an **already resolved** promise, the code after `await` is still deferred to a microtask. It does NOT run synchronously. This is a spec requirement for predictability.

---

## 11. Lydia Hallie #124 — Generator + Promise 🔴

### The Puzzle

What is the output?

```js
function* generatorOne() {
  yield ['a', 'b', 'c'];
}

function* generatorTwo() {
  yield* ['a', 'b', 'c'];
}

const one = generatorOne();
const two = generatorTwo();

console.log(one.next().value);
console.log(two.next().value);
```

### Answer

```
['a', 'b', 'c']
'a'
```

### Explanation

**`yield expression`** yields the expression as a single value.
- `generatorOne` yields the entire array `['a', 'b', 'c']` as one value.
- `one.next().value` → `['a', 'b', 'c']`

**`yield* iterable`** delegates to another iterable, yielding each element one at a time.
- `generatorTwo` delegates to the array `['a', 'b', 'c']`, yielding `'a'`, then `'b'`, then `'c'` on successive `.next()` calls.
- `two.next().value` → `'a'` (first element)

```js
// Full iteration of generatorTwo:
console.log(two.next().value); // 'b'
console.log(two.next().value); // 'c'
console.log(two.next().value); // undefined (done: true)
```

### Generators + Promises Pattern (Bonus)

```js
// Before async/await, generators were used with promises for async control flow
function* fetchUser(userId) {
  const user = yield fetch(`/api/users/${userId}`);
  const posts = yield fetch(`/api/posts?userId=${user.id}`);
  return posts;
}

// A runner function would handle the yielded promises
function run(generatorFn, ...args) {
  const gen = generatorFn(...args);
  function handle(result) {
    if (result.done) return Promise.resolve(result.value);
    return Promise.resolve(result.value)
      .then(res => handle(gen.next(res)))
      .catch(err => handle(gen.throw(err)));
  }
  return handle(gen.next());
}
```

> [!tip]
> `yield*` works with any iterable: arrays, strings, other generators, Sets, Maps. `yield* 'hello'` yields `'h'`, `'e'`, `'l'`, `'l'`, `'o'` one by one.

> [!warning]
> `yield` vs `yield*` is a subtle distinction. `yield` wraps its operand as a single yielded value. `yield*` delegates — it iterates the operand and yields each item individually.

---

## 12. Lydia Hallie #130 — Promise.resolve in async 🟡

### The Puzzle

What is the output?

```js
let config = {
  alert: setInterval(() => {
    console.log('alert!');
  }, 1000),
};

let loadingConfig = new Promise((res, rej) => {
  setTimeout(() => res(config), 500);
});

async function getConfig() {
  const config = await loadingConfig;
  clearInterval(config.alert);
  return config;
}

getConfig();
```

### Answer

```
(after ~500ms, nothing logs)
```

### Explanation

1. `setInterval` is set up to log `'alert!'` every 1000ms
2. `loadingConfig` is a Promise that resolves after 500ms with `config`
3. `getConfig()` awaits `loadingConfig` (500ms) — gets the config object
4. `clearInterval(config.alert)` cancels the interval — **before it ever fires**
5. Since the interval fires at 1000ms but is cleared at ~500ms, `'alert!'` never logs

The output is silence — the interval is cleared before it gets a chance to run.

> [!tip]
> This tests understanding of Promise resolution timing + `clearInterval`. The `setInterval` is registered immediately but fires at 1000ms. The Promise resolves at 500ms, which is fast enough to cancel it before the first fire.

> [!warning]
> Remember that `setInterval` callbacks are macrotasks. Even if the delay were 0ms, Promise resolution at any point before the first macrotask can prevent the interval from ever firing.

---

## 13. Lydia Hallie #152 — Nested Promise Chains 🔴

### The Puzzle

What is the output?

```js
async function getData() {
  return await Promise.resolve('I made it');
}

const data = getData();

console.log(data);

data.then(res => console.log(res));
```

### Answer

```
Promise { <pending> }
I made it
```

### Explanation

1. `getData()` is an `async` function — it **always returns a Promise**, regardless of what it returns internally
2. `const data = getData()` — `data` is a Promise in pending state (the async function hasn't finished yet when this line runs)
3. `console.log(data)` — logs the Promise object itself, which is still pending at this synchronous point
4. `data.then(res => console.log(res))` — registers a callback for when the Promise resolves
5. The async function completes (microtask), resolving `data` with `'I made it'`
6. The `.then` callback fires (another microtask): logs `'I made it'`

### Why `return await` vs `return`?

```js
// These are equivalent in most cases:
async function a() { return await Promise.resolve(1); }
async function b() { return Promise.resolve(1); }

// BUT there's a difference in try/catch:
async function withAwait() {
  try {
    return await Promise.reject('error'); // caught here
  } catch (e) {
    console.log('caught:', e);
  }
}

async function withoutAwait() {
  try {
    return Promise.reject('error'); // NOT caught here — error propagates to caller
  } catch (e) {
    console.log('never runs');
  }
}
```

> [!tip]
> An `async` function always returns a Promise. `console.log(asyncFn())` will always show `Promise { <pending> }` or `Promise { 'value' }` depending on timing — never the raw resolved value.

> [!warning]
> `return await value` in an async function adds an extra microtask tick compared to `return value`. In performance-critical code this is a (very minor) consideration, but in try/catch blocks, `return await` is necessary to catch errors from the returned promise.

---

## Interview Live-Coding Patterns (Concurrency)

Four patterns that come up constantly in Senior Node.js live-coding rounds (iGaming/fintech). Each one is really the same idea in disguise: **store/share the promise, and reason about the concurrent window**.

### Pattern 1 — Concurrency Limiter: `runWithConcurrency(tasks, limit)`

**Problem:** run an array of async task-factories with at most `limit` running at once, while preserving **result order**.

**Worker-pool solution** (spin up `limit` workers that pull the next index off a shared cursor):

```js
async function runWithConcurrency(tasks, limit) {
  const results = new Array(tasks.length);
  let i = 0;
  async function worker() {
    while (i < tasks.length) {
      const cur = i++;            // claim an index
      results[cur] = await tasks[cur]();
    }
  }
  const workers = Array.from({ length: Math.min(limit, tasks.length) }, worker);
  await Promise.all(workers);
  return results;
}
```

**Semaphore / `Promise.race` variant** (fire eagerly, block once `limit` are in flight):

```js
async function runWithConcurrency(tasks, limit) {
  const results = new Array(tasks.length);
  const executing = new Set();
  for (let idx = 0; idx < tasks.length; idx++) {
    const p = (async () => { results[idx] = await tasks[idx](); })();
    executing.add(p);
    p.finally(() => executing.delete(p));   // free the slot when it settles
    if (executing.size >= limit) {
      await Promise.race(executing);        // wait for any one to finish
    }
  }
  await Promise.all(executing);             // drain the final in-flight batch
  return results;
}
```

> [!warning]
> Completion order is **not** submission order — a fast task started third can finish first. Write each result by its **original index** (`results[cur]` / `results[idx]`), never `results.push(...)` from inside the worker, or the output scrambles. This is the exact shape of libraries like `p-limit` / `p-map`.

### Pattern 2 — In-Flight Request De-duplication (Single-Flight)

**Problem:** many callers ask for the same key concurrently (e.g. `Promise.all` over the same user id) → N identical DB/API hits. Fix: cache the **promise**, not the result.

```js
const inflight = new Map();
function fetchUser(id) {
  if (inflight.has(id)) return inflight.get(id);        // share the in-flight promise
  const p = fetchFromDB(id)
    .catch(err => { inflight.delete(id); throw err; });  // let failures retry
  inflight.set(id, p);
  return p;
}
```

**The race it fixes:** without this, three concurrent calls each check "not cached yet," each fire a request, and each store the result only *after* it resolves — nothing exists in the map during the async gap, so the check never sees the others. Storing the **promise synchronously** (before any `await`) closes that window: the second and third callers hit `inflight.has(id)` and piggyback on the first request.

```js
// Pure dedup (don't keep a cache — only collapse concurrent calls):
const p = fetchFromDB(id).finally(() => inflight.delete(id));
```

> [!tip]
> Two flavors: delete on **error only** (keeps successful results cached — a memoizing cache) vs delete on `.finally` (pure de-dup — every fresh call re-fetches, but concurrent calls still collapse to one). Pick based on whether the value should stay hot.

### Pattern 3 — Async Constructor

**Problem:** a class needs async setup (load config, open a connection) but methods may be called before init finishes — and constructors can't be `async`.

```js
class Service {
  constructor() { this.ready = this.init(); }   // store the promise, don't await
  async init() { this.config = await loadConfig(); }
  async getData() { await this.ready; return this.config; }  // gate every method on readiness
}
```

> [!warning]
> Don't block or poll for readiness. Store the init promise in the constructor and `await this.ready` at the top of each public method — awaiting an already-settled promise is cheap and idempotent. Alternative: a **static async factory** that awaits before handing back the instance:
> ```js
> static async create() {
>   const s = new Service();
>   await s.ready;
>   return s;              // callers get a fully-initialized instance
> }
> ```

### Pattern 4 — Retry with the Open/Closed Principle

**Problem:** `send()` returns `true`/`false`; retry up to N times, then throw — **without editing the existing class**.

```js
async function withRetry(fn, attempts = 3) {
  for (let n = 0; n < attempts; n++) {
    const ok = await fn();
    if (ok) return ok;          // succeed early — no wasted attempts
  }
  throw new Error(`failed after ${attempts} attempts`);
}

// Open/Closed: wrap the existing sender, don't modify it.
const reliableSend = () => withRetry(() => sender.send(payload), 5);
```

> [!tip]
> Return on the **first** success — don't keep looping through the remaining attempts. Open/Closed framing: extend behavior by **wrapping** (higher-order function / decorator) or subclassing and overriding, never by editing the original class. Production-grade addition is **exponential backoff** so retries don't hammer a struggling service:
> ```js
> const sleep = ms => new Promise(r => setTimeout(r, ms));
> for (let n = 0; n < attempts; n++) {
>   if (await fn()) return true;
>   await sleep(2 ** n * base);   // base, 2×base, 4×base, ... (+ jitter in prod)
> }
> ```

> [!tip]
> These four show up constantly in Senior Node.js live-coding. The common thread: **store/share the promise** (single-flight, async constructor) and **think about the concurrent window** — who else is running right now, and in what order do results come back?
