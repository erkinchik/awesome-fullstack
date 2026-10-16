> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Алгоритмы]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Real Interview Tasks — Frontend Developer

> [!info] About this file
> These are actual tasks given in real frontend developer interviews. Each entry contains the original prompt, what skill is being tested, a full solution, and follow-up questions you should expect.

---

## How to Approach Live Coding Interviews

Before diving into any task, follow this mental framework:

**1. Think out loud — always.**
Interviewers are not just evaluating your final answer. They want to see how you reason. Narrate your thinking: "My first instinct is to use a Map here because lookups are O(1) rather than O(n)..."

**2. Clarify requirements before writing a single line.**
Ask: "Can input be null or empty? Should I handle duplicates? Is this case-sensitive? What should I return if nothing is found?" This shows seniority and prevents wasted effort.

**3. Start with brute force, then optimize.**
Name your first approach: "A naive O(n²) solution would be to use nested loops. Let me write that, then we'll improve it." This demonstrates structured thinking even when you don't immediately see the optimal solution.

**4. Always discuss complexity.**
After writing the solution, proactively say: "This runs in O(n log n) time due to the sort, and uses O(1) additional space." Interviewers expect this.

**5. Test your solution with edge cases out loud.**
Empty array, single element, all duplicates, negative numbers — walk through at least one happy path and one edge case before declaring you're done.

**6. Know when to ask for a hint.**
Sitting in silence for 3 minutes is worse than asking "Am I on the right track thinking about this with a sliding window?" Hints are not a failure; not communicating is.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#1. Help the Traveller (FX Pro) 🟢\|Help the Traveller (FX Pro)]] | 🟢 Easy |
| 2 | [[#2. Write the Debounce Function 🟡\|Write the Debounce Function]] | 🟡 Medium |
| 3 | [[#3. Todo List Code Review 🟡\|Todo List Code Review]] | 🟡 Medium |
| 4 | [[#4. Advanced Todo List Code Review 🔴\|Advanced Todo List Code Review]] | 🔴 Hard |
| 5 | [[#5. First Unique Name (Kylych Interview) 🟡\|First Unique Name]] | 🟡 Medium |
| 6 | [[#6. Find Circular Rotation of an Array (Social Discovery Group) 🟢\|Find Circular Rotation of an Array]] | 🟢 Easy |
| 7 | [[#7. Write a Movie App from Scratch 🔴\|Write a Movie App from Scratch]] | 🔴 Hard |
| 8 | [[#8. Fix the Weather App (Brainrocket) 🟡\|Fix the Weather App]] | 🟡 Medium |
| 9 | [[#9. Write `.reduce()` from Scratch 🟡\|Write `.reduce()` from Scratch]] | 🟡 Medium |
| 10 | [[#10. Write `.get()` from Lodash 🟡\|Write `.get()` from Lodash]] | 🟡 Medium |
| 11 | [[#11. Fix S from SOLID — Code Review 🟡\|Fix S from SOLID — Code Review]] | 🟡 Medium |
| 12 | [[#12. Fix D from SOLID — Code Review 🔴\|Fix D from SOLID — Code Review]] | 🔴 Hard |

---

## 1. Help the Traveller (FX Pro) 🟢

**The interview prompt:**

> "You have a list of cities and the distances between consecutive cities. A traveller wants to visit all cities in order. The cost of travel between two cities is equal to the distance. Write a function that returns the total travel cost. The cities may be given in any order — sort them by distance first, then sum."

```
Input:
[
  { from: "A", to: "B", distance: 10 },
  { from: "C", to: "D", distance: 5 },
  { from: "B", to: "C", distance: 3 }
]

Output: 18
```

**What's being tested:**
- Basic array manipulation (sort + reduce)
- Understanding of `.sort()` comparator
- Ability to transform and aggregate data

> [!tip] Key Insight
> This is a two-step pipeline problem. First sort the legs by distance (or by any meaningful order the prompt implies), then reduce to a sum. Don't overthink it — the interviewer wants to see clean functional-style code, not a complex algorithm.

**Full solution:**

```javascript
/**
 * Calculates total travel cost across all route legs.
 * @param {Array<{from: string, to: string, distance: number}>} routes
 * @returns {number} total distance
 */
function getTotalTravelCost(routes) {
  if (!routes || routes.length === 0) return 0;

  // Step 1: Sort by distance ascending (clarify with interviewer if needed)
  const sorted = [...routes].sort((a, b) => a.distance - b.distance);

  // Step 2: Sum all distances
  const total = sorted.reduce((sum, route) => sum + route.distance, 0);

  return total;
}

// --- Tests ---
const routes = [
  { from: "A", to: "B", distance: 10 },
  { from: "C", to: "D", distance: 5 },
  { from: "B", to: "C", distance: 3 },
];

console.log(getTotalTravelCost(routes));  // 18
console.log(getTotalTravelCost([]));      // 0
console.log(getTotalTravelCost(null));    // 0
```

> [!warning] Common Mistakes
> - Mutating the original array with `.sort()` directly — always spread first: `[...routes].sort(...)`
> - Forgetting to provide an initial value `0` to `.reduce()` — without it, reduce uses the first element as the accumulator, which is an object, not a number
> - Not handling the empty/null case

**Follow-up questions:**
- "What if distances can be negative? How would you handle that?"
- "What if two cities appear multiple times — would you deduplicate?"
- "Can you write this without `.sort()` and `.reduce()`? What would change?"
- "What is the time complexity of your solution?" (Answer: O(n log n) for sort)

---

## 2. Write the Debounce Function 🟡

**The interview prompt:**

> "Implement a `debounce` function. It takes a function `fn` and a delay `ms`. It returns a new function that, when called, waits `ms` milliseconds before executing `fn`. If the returned function is called again before the delay expires, the timer resets. This is used in search inputs to avoid firing on every keystroke."

**What's being tested:**
- Understanding of closures and lexical scope
- `setTimeout` / `clearTimeout` mechanics
- The real-world use case of debounce vs throttle

> [!tip] Key Insight
> The secret is storing the `timerId` in the closure between calls. Each new invocation cancels the previous timer before setting a new one. The inner function must also correctly forward `this` and `arguments` — use a regular function (not arrow) if you need dynamic `this`, or use rest params.

**Full solution:**

```javascript
/**
 * Returns a debounced version of fn.
 * The debounced function delays invoking fn until after `delay` ms
 * have elapsed since the last time it was invoked.
 *
 * @param {Function} fn - Function to debounce
 * @param {number} delay - Milliseconds to wait
 * @returns {Function} debounced function
 */
function debounce(fn, delay) {
  let timerId = null;

  return function (...args) {
    // Cancel the previous pending call
    clearTimeout(timerId);

    // Schedule a new call
    timerId = setTimeout(() => {
      fn.apply(this, args); // preserve `this` context
    }, delay);
  };
}

// --- Usage Example ---
const handleSearch = debounce((query) => {
  console.log("Searching for:", query);
}, 300);

// Simulating fast typing — only the last call fires
handleSearch("h");
handleSearch("he");
handleSearch("hel");
handleSearch("hell");
handleSearch("hello"); // Only this one executes, after 300ms

// --- Extended version with cancel() method ---
function debounceWithCancel(fn, delay) {
  let timerId = null;

  function debounced(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  }

  debounced.cancel = function () {
    clearTimeout(timerId);
    timerId = null;
  };

  return debounced;
}
```

> [!warning] Common Mistakes
> - Using an arrow function inside `setTimeout` without thinking about `this` — arrow functions capture `this` from the enclosing scope, which may not be what you want in all contexts
> - Forgetting `clearTimeout` — without it, you have throttle-like behavior, not debounce
> - Not using rest params (`...args`) — failing to forward arguments means `fn` gets called with nothing

**Follow-up questions:**
- "What's the difference between debounce and throttle?"
  - Debounce: waits for the user to stop. Throttle: fires at most once per interval regardless.
- "How would you add a `leading` option so the function fires immediately on the first call?"
- "How would you add a `.cancel()` method to cancel the pending call?"
- "Where in a React component would you use debounce? What problem does it solve with hooks?" (Hint: `useMemo`/`useCallback` + `useRef` for stable reference)

---

## 3. Todo List Code Review 🟡

**The interview prompt:**

> "Here is a React Todo List component. Review the code and tell me everything that is wrong with it. Explain why each issue is a problem and how you would fix it."

```jsx
// The buggy code shown in the interview
function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: "Buy milk" },
    { id: 2, text: "Walk dog" },
  ]);

  const addTodo = () => {
    todos.push({ id: todos.length + 1, text: "New todo" });
    setTodos(todos);
  };

  const removeTodo = (index) => {
    todos.splice(index, 1);
    setTodos(todos);
  };

  return (
    <div>
      <button onClick={addTodo}>Add</button>
      <ul>
        {todos.map((todo, index) => (
          <li>
            {todo.text}
            <button onClick={removeTodo(index)}>Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

**What's being tested:**
- React fundamentals: immutability, reconciliation, keys
- Understanding of event handler binding
- Performance awareness (useCallback)

> [!tip] Key Insight
> There are exactly 4 bugs here and they represent the 4 most common React mistakes juniors make. Know them cold. The most dangerous one is direct state mutation — React uses reference equality to detect changes, so mutating the existing array and passing the same reference to `setTodos` will often not trigger a re-render.

**Bugs and full corrected solution:**

```jsx
// BUG 1: Missing `key` prop on <li>
// React uses keys to identify which items changed. Without them, reconciliation
// is O(n²) and you'll see stale rendering bugs with dynamic lists.

// BUG 2: Direct state mutation
// todos.push(...) and todos.splice(...) mutate the existing array.
// React compares references — same reference = no re-render.
// Always create a new array.

// BUG 3: onClick={removeTodo(index)} calls the function immediately on render
// It should be onClick={() => removeTodo(index)} — pass a function reference, not a call.

// BUG 4: No useCallback on handlers (performance issue)
// addTodo and removeTodo are recreated on every render, causing child components
// to re-render unnecessarily if they receive these as props.

import React, { useState, useCallback } from "react";

function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: "Buy milk" },
    { id: 2, text: "Walk dog" },
  ]);

  // FIX 2 + 4: Use functional update form + useCallback
  const addTodo = useCallback(() => {
    setTodos((prev) => [
      ...prev,
      { id: Date.now(), text: "New todo" }, // FIX: use Date.now() or uuid for stable IDs
    ]);
  }, []); // no dependencies — setTodos is stable

  const removeTodo = useCallback((id) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
    // FIX: filter by ID, not index — indices shift after removal
  }, []);

  return (
    <div>
      <button onClick={addTodo}>Add</button>
      <ul>
        {todos.map((todo) => (
          <li key={todo.id}> {/* FIX 1: key on each item */}
            {todo.text}
            <button onClick={() => removeTodo(todo.id)}> {/* FIX 3: arrow fn wrapper */}
              Remove
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default TodoList;
```

> [!warning] Common Mistakes
> - Saying "just add a key prop" and missing the mutation bug — interviewers want you to catch all issues
> - Using array index as key — this causes bugs when the list is reordered or items are deleted from the middle
> - Not explaining *why* something is wrong, just saying it is wrong

**Follow-up questions:**
- "Why is using array index as a key a problem? Give me a concrete scenario."
- "What would happen at runtime with `onClick={removeTodo(index)}`? Walk me through it."
- "When would you NOT use `useCallback`?"
- "How would you add optimistic UI updates when removing a todo via API?"

---

## 4. Advanced Todo List Code Review 🔴

**The interview prompt:**

> "This is a more complex Todo application. It works, but a senior engineer has raised concerns in PR review. Identify all architectural and performance problems and rewrite the relevant parts."

```jsx
// Buggy complex version
const App = () => {
  const [todos, setTodos] = useState([]);
  const [filter, setFilter] = useState("all");
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch("/api/todos").then((r) => r.json()).then(setTodos);
  }, [todos]); // re-fetches whenever todos change → infinite loop!

  const filteredTodos = todos.filter((t) =>
    filter === "all" ? true : t.status === filter
  );

  return (
    <div>
      <UserInfo user={user} setUser={setUser} />
      <FilterBar filter={filter} setFilter={setFilter} todos={todos} setTodos={setTodos} />
      <TodoList todos={filteredTodos} setTodos={setTodos} user={user} />
    </div>
  );
};

const TodoItem = ({ todo, setTodos }) => {
  // No React.memo — re-renders on every parent update
  return <li>{todo.text}</li>;
};
```

**What's being tested:**
- Architecture knowledge: prop drilling, component responsibilities
- React.memo, useMemo, and when to apply them
- useEffect dependency arrays and infinite loops
- Memory leaks (missing cleanup)
- State management patterns

> [!tip] Key Insight
> This is a senior-level question. The interviewer wants you to identify systemic issues, not just syntax bugs. Lead with architecture (prop drilling), then performance (missing memoization), then correctness (infinite loop in useEffect), then safety (memory leak + missing error handling).

**Full corrected architecture:**

```jsx
// ============================================================
// PROBLEM 1: Prop Drilling
// setUser, setTodos, user are passed 3 levels deep.
// Solution: React Context or a state management library (Zustand, Redux).
// ============================================================

// todos-context.tsx
import React, { createContext, useContext, useState, useCallback } from "react";

const TodoContext = createContext(null);

export function TodoProvider({ children }) {
  const [todos, setTodos] = useState([]);
  const [user, setUser] = useState(null);

  const addTodo = useCallback((text) => {
    setTodos((prev) => [...prev, { id: Date.now(), text, status: "active" }]);
  }, []);

  const removeTodo = useCallback((id) => {
    setTodos((prev) => prev.filter((t) => t.id !== id));
  }, []);

  return (
    <TodoContext.Provider value={{ todos, user, setUser, addTodo, removeTodo }}>
      {children}
    </TodoContext.Provider>
  );
}

export const useTodos = () => useContext(TodoContext);

// ============================================================
// PROBLEM 2: Infinite loop in useEffect
// [todos] as dependency means: "re-run whenever todos changes"
// But inside the effect we SET todos → which triggers the effect again.
// Fix: empty dependency array [] — fetch once on mount.
// ============================================================

// PROBLEM 3: No cleanup → memory leak
// If the component unmounts before fetch completes, setTodos is called
// on an unmounted component. Fix: AbortController.
// ============================================================

function useFetchTodos() {
  const { } = useTodos();
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController(); // FIX: cleanup mechanism
    setLoading(true);

    fetch("/api/todos", { signal: controller.signal })
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json();
      })
      .then((data) => {
        // setTodos(data); — would come from context
        setLoading(false);
      })
      .catch((err) => {
        if (err.name !== "AbortError") { // don't treat cancellation as an error
          setError(err.message);
          setLoading(false);
        }
      });

    return () => controller.abort(); // CLEANUP on unmount
  }, []); // FIX: empty deps → runs once

  return { loading, error };
}

// ============================================================
// PROBLEM 4: Missing React.memo on TodoItem
// Without memo, every TodoItem re-renders when the parent re-renders,
// even if that specific todo's data didn't change.
// ============================================================

const TodoItem = React.memo(({ todo, onRemove }) => {
  return (
    <li>
      {todo.text}
      <button onClick={() => onRemove(todo.id)}>Remove</button>
    </li>
  );
});
// React.memo does shallow comparison of props.
// onRemove must be stable (useCallback in parent) or memo is useless.

// ============================================================
// PROBLEM 5: filteredTodos computed on every render
// Fix: useMemo so it only recomputes when todos or filter changes.
// ============================================================

function FilteredTodoList({ filter }) {
  const { todos, removeTodo } = useTodos();

  const filteredTodos = useMemo(
    () => todos.filter((t) => filter === "all" || t.status === filter),
    [todos, filter]
  );

  return (
    <ul>
      {filteredTodos.map((todo) => (
        <TodoItem key={todo.id} todo={todo} onRemove={removeTodo} />
      ))}
    </ul>
  );
}
```

> [!warning] Common Mistakes
> - Only finding 1-2 issues and stopping — push yourself to find all 5
> - Reaching for Redux immediately instead of Context — always justify the choice
> - Forgetting that `React.memo` is useless if the callback prop changes on every render

**Follow-up questions:**
- "When would you use Zustand or Redux over React Context?"
- "What is the difference between `useMemo` and `useCallback`?"
- "Walk me through what happens in memory if you don't abort a fetch."
- "How would you test this component? What would you mock?"

---

## 5. First Unique Name (Kylych Interview) 🟡

**The interview prompt:**

> "You are given an array of first names. Some names appear multiple times. Write a function that returns the first name in the array that appears exactly once. If no such name exists, return null."

```
Input:  ["Alice", "Bob", "Alice", "Charlie", "Bob", "David"]
Output: "Charlie"

Input:  ["Alice", "Alice"]
Output: null
```

**What's being tested:**
- Frequency counting with Map
- Single-pass vs two-pass tradeoffs
- Edge case handling

> [!tip] Key Insight
> The naive approach — for each name, scan the rest of the array to count occurrences — is O(n²). The optimal approach uses a Map for O(n) frequency counting, then a second O(n) pass to find the first name with count 1. Total: O(n) time, O(n) space. Always prefer Map over plain object for counting because Map preserves insertion order and handles edge-case keys correctly.

**Full solution:**

```javascript
/**
 * Returns the first name that appears exactly once.
 * @param {string[]} names
 * @returns {string|null}
 */
function firstUniqueName(names) {
  if (!names || names.length === 0) return null;

  // Pass 1: Build frequency map — O(n)
  const frequency = new Map();
  for (const name of names) {
    frequency.set(name, (frequency.get(name) ?? 0) + 1);
  }

  // Pass 2: Find first name with count === 1 — O(n)
  for (const name of names) {
    if (frequency.get(name) === 1) {
      return name;
    }
  }

  return null; // all names appear more than once
}

// --- Tests ---
console.log(firstUniqueName(["Alice", "Bob", "Alice", "Charlie", "Bob", "David"])); // "Charlie"
console.log(firstUniqueName(["Alice", "Alice"]));                                   // null
console.log(firstUniqueName([]));                                                   // null
console.log(firstUniqueName(["Solo"]));                                             // "Solo"
console.log(firstUniqueName(["A", "B", "A", "B"]));                                // null

// --- Alternative: one-pass using Set for "seen twice" tracking ---
function firstUniqueNameOnePass(names) {
  const seen = new Set();
  const duplicates = new Set();

  for (const name of names) {
    if (seen.has(name)) {
      duplicates.add(name);
    } else {
      seen.add(name);
    }
  }

  // Still need to iterate original array to find FIRST unique, preserving order
  return names.find((name) => !duplicates.has(name)) ?? null;
}
```

> [!warning] Common Mistakes
> - Using a plain object `{}` instead of `Map` — technically works here but Map is semantically more correct and avoids prototype key collisions
> - Returning the first key in the Map with count 1 — Map iterates in insertion order, but the first inserted key with count 1 might not be the first in the ORIGINAL array after duplicate resolution
> - Not handling null/undefined input

**Follow-up questions:**
- "What is the time and space complexity?" (O(n) time, O(n) space)
- "Can you do it in a single pass? What is the tradeoff?"
- "What if the names array is very large — say, 10 million entries? How would your approach change?"
- "What if case sensitivity matters? How would you handle 'Alice' vs 'alice'?"

---

## 6. Find Circular Rotation of an Array (Social Discovery Group) 🟢

**The interview prompt:**

> "Given two arrays A and B of the same length, determine if B is a circular rotation of A. A circular rotation means you take some elements from the front of A and move them to the back."

```
A = [1, 2, 3, 4, 5]
B = [3, 4, 5, 1, 2]  → true  (rotated by 2)
B = [2, 1, 3, 4, 5]  → false (not a rotation, it's a swap)
B = [1, 2, 3, 4, 5]  → true  (rotated by 0)
```

**What's being tested:**
- Creative problem solving / pattern recognition
- String manipulation as a search tool
- Ability to reduce a hard-looking problem to a simple one

> [!tip] Key Insight
> The elegant trick: if you concatenate A with itself (A + A), any rotation of A will appear as a contiguous substring in A+A. So the problem reduces to: "is B a substring of A+A?" Convert both to strings and use `.includes()`. This is O(n) with the right string search algorithm (or O(n²) worst case with naive search, which is fine to mention).

**Full solution:**

```javascript
/**
 * Returns true if B is a circular rotation of A.
 * @param {number[]} A
 * @param {number[]} B
 * @returns {boolean}
 */
function isCircularRotation(A, B) {
  // Edge cases
  if (A.length !== B.length) return false;
  if (A.length === 0) return true;

  // THE TRICK: B is a rotation of A iff B is a substring of A+A
  // We use a separator (comma) to avoid false matches between elements
  // e.g., [1,2] vs [12] would collide without separator
  const doubleA = A.join(",") + "," + A.join(",");
  const strB = B.join(",");

  return doubleA.includes(strB);
}

// --- Tests ---
console.log(isCircularRotation([1, 2, 3, 4, 5], [3, 4, 5, 1, 2])); // true
console.log(isCircularRotation([1, 2, 3, 4, 5], [2, 1, 3, 4, 5])); // false
console.log(isCircularRotation([1, 2, 3, 4, 5], [1, 2, 3, 4, 5])); // true (no rotation)
console.log(isCircularRotation([1], [1]));                           // true
console.log(isCircularRotation([], []));                             // true

// --- Brute force version (mention first, then optimize) ---
function isCircularRotationBrute(A, B) {
  if (A.length !== B.length) return false;
  const n = A.length;

  for (let rotation = 0; rotation < n; rotation++) {
    let match = true;
    for (let i = 0; i < n; i++) {
      if (A[(i + rotation) % n] !== B[i]) {
        match = false;
        break;
      }
    }
    if (match) return true;
  }

  return false;
}
// Brute force: O(n²) — always mention this first, then present the O(n) string trick
```

> [!warning] Common Mistakes
> - Joining without a separator — `[1,2]` joined is "12", same as `[12]` joined, causing false positives. Always use a separator.
> - Not checking that lengths are equal first
> - Trying to solve this with complex rotation logic when the string trick is much cleaner

**Follow-up questions:**
- "What is the time complexity of your solution?" (O(n) for join + string search)
- "Why did you use a comma separator when joining?"
- "Could you solve this without converting to strings? Walk me through the brute force."
- "What if the arrays contain strings with commas? How would you make the separator safe?"

---

## 7. Write a Movie App from Scratch 🔴

**The interview prompt:**

> "Build a movie browsing application using React. It should: fetch a list of movies from an API, display them in a grid, show a loading spinner while fetching, show an error message if the request fails, and allow the user to filter movies by searching a title. You have 30-40 minutes."

**What's being tested:**
- React architecture under time pressure
- Data fetching patterns + loading/error states
- Controlled inputs and derived state (search filter)
- Clean component decomposition

> [!tip] Key Insight
> In timed challenges, define your component tree FIRST (30 seconds on paper/whiteboard), then implement top-down. Use a custom hook to isolate data fetching. Filter on the client side with `useMemo`. Do NOT over-engineer — no Redux, no React Query unless you know it cold.

**Full solution:**

```jsx
// ============================================================
// Component Tree (plan this first — say it out loud):
// <App>
//   <SearchBar query={query} onChange={setQuery} />
//   <MovieGrid movies={filteredMovies} loading={loading} error={error} />
//     <MovieCard movie={movie} />
// ============================================================

import React, { useState, useEffect, useMemo, useCallback } from "react";

// ---- Custom hook: data fetching ----
function useMovies(apiUrl) {
  const [movies, setMovies] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    setError(null);

    fetch(apiUrl, { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`Failed to fetch: ${res.status}`);
        return res.json();
      })
      .then((data) => {
        setMovies(data.results ?? data); // handle both {results: [...]} and [...]
        setLoading(false);
      })
      .catch((err) => {
        if (err.name !== "AbortError") {
          setError(err.message);
          setLoading(false);
        }
      });

    return () => controller.abort();
  }, [apiUrl]);

  return { movies, loading, error };
}

// ---- SearchBar component ----
const SearchBar = React.memo(({ query, onChange }) => (
  <input
    type="text"
    placeholder="Search movies..."
    value={query}
    onChange={(e) => onChange(e.target.value)}
    style={{ marginBottom: "1rem", padding: "8px", width: "100%", fontSize: "16px" }}
  />
));

// ---- MovieCard component ----
const MovieCard = React.memo(({ movie }) => (
  <div style={{ border: "1px solid #ccc", borderRadius: "8px", padding: "1rem", margin: "8px" }}>
    <img
      src={movie.poster || "https://via.placeholder.com/150x225?text=No+Image"}
      alt={movie.title}
      style={{ width: "100%", height: "225px", objectFit: "cover" }}
      loading="lazy"
    />
    <h3 style={{ margin: "0.5rem 0 0.25rem" }}>{movie.title}</h3>
    <p style={{ color: "#666", fontSize: "0.9rem" }}>{movie.year}</p>
  </div>
));

// ---- MovieGrid component ----
function MovieGrid({ movies, loading, error }) {
  if (loading) return <p>Loading movies...</p>;
  if (error) return <p style={{ color: "red" }}>Error: {error}</p>;
  if (movies.length === 0) return <p>No movies found.</p>;

  return (
    <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(180px, 1fr))", gap: "16px" }}>
      {movies.map((movie) => (
        <MovieCard key={movie.id} movie={movie} />
      ))}
    </div>
  );
}

// ---- Root App component ----
const API_URL = "https://api.example.com/movies"; // swap for real endpoint, e.g. TMDB

export default function App() {
  const [query, setQuery] = useState("");
  const { movies, loading, error } = useMovies(API_URL);

  // Client-side filter — memoized, only recomputes when movies or query change
  const filteredMovies = useMemo(() => {
    if (!query.trim()) return movies;
    const lower = query.toLowerCase();
    return movies.filter((m) => m.title.toLowerCase().includes(lower));
  }, [movies, query]);

  const handleQueryChange = useCallback((value) => {
    setQuery(value);
  }, []);

  return (
    <div style={{ padding: "2rem", fontFamily: "sans-serif" }}>
      <h1>Movie Browser</h1>
      <SearchBar query={query} onChange={handleQueryChange} />
      <p>{filteredMovies.length} movies found</p>
      <MovieGrid movies={filteredMovies} loading={loading} error={error} />
    </div>
  );
}
```

> [!warning] Common Mistakes
> - Filtering by making a new API call on each keystroke — client-side filter is expected unless told otherwise
> - Forgetting loading and error states — these are always asked about in follow-up
> - Not using `key` on list items
> - Building one giant component instead of decomposing

**Follow-up questions:**
- "How would you add pagination or infinite scroll?"
- "How would you debounce the search to avoid filtering on every keystroke?"
- "How would you test the `useMovies` hook?"
- "If this app had 10,000 movies, what would you do differently?" (virtual list, server-side search)
- "How would you add a movie detail page with routing?"

---

## 8. Fix the Weather App (Brainrocket) 🟡

**The interview prompt:**

> "This weather app fetches data when the user types a city name. Find and fix the bugs — it has a stale closure problem, a missing cleanup, and is missing error handling."

```jsx
// Buggy weather app
function WeatherApp() {
  const [city, setCity] = useState("London");
  const [weather, setWeather] = useState(null);

  useEffect(() => {
    fetch(`/api/weather?city=${city}`)
      .then((r) => r.json())
      .then((data) => setWeather(data));
  }, []); // Bug 1: empty deps → stale closure, never refetches

  const handleChange = (e) => {
    setCity(e.target.value);
    fetch(`/api/weather?city=${e.target.value}`) // Bug 2: duplicated fetch logic, race condition
      .then((r) => r.json())
      .then((data) => setWeather(data));         // Bug 3: no cleanup, memory leak
  };

  return (
    <div>
      <input value={city} onChange={handleChange} />
      {weather && <p>{weather.temp}°C</p>} {/* Bug 4: no loading/error state */}
    </div>
  );
}
```

**What's being tested:**
- Deep understanding of `useEffect` dependency array
- Race conditions in async code
- Cleanup and memory leaks
- UX considerations (loading/error)

> [!tip] Key Insight
> The stale closure and the race condition are the hardest bugs here. The race condition occurs when two fetches are in-flight and the slower one (for an older city) resolves last, overwriting the result of the faster one (for the current city). The fix is `AbortController` — cancel the previous request when a new one starts.

**Full corrected solution:**

```jsx
import React, { useState, useEffect } from "react";

function WeatherApp() {
  const [city, setCity] = useState("London");
  const [weather, setWeather] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  // FIX 1: city in dependency array → re-runs when city changes (no stale closure)
  // FIX 2: All fetch logic lives here — no duplication in event handler
  // FIX 3: AbortController for cleanup (memory leak + race condition fix)
  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    setError(null);

    fetch(`/api/weather?city=${encodeURIComponent(city)}`, { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`City not found: ${res.status}`);
        return res.json();
      })
      .then((data) => {
        setWeather(data);
        setLoading(false);
      })
      .catch((err) => {
        if (err.name !== "AbortError") {
          // AbortError fires on cleanup — ignore it
          setError(err.message);
          setWeather(null);
          setLoading(false);
        }
      });

    // FIX 3: Cancel previous request on re-run (city change or unmount)
    return () => controller.abort();
  }, [city]); // FIX 1: depend on city

  // FIX 2: Handler only updates state — effect handles the fetch
  const handleChange = (e) => {
    setCity(e.target.value);
  };

  return (
    <div>
      <input value={city} onChange={handleChange} placeholder="Enter city..." />
      {loading && <p>Loading weather...</p>}
      {error && <p style={{ color: "red" }}>{error}</p>}
      {weather && !loading && (
        <div>
          <p>{weather.temp}°C in {weather.city}</p>
          <p>{weather.description}</p>
        </div>
      )}
    </div>
  );
}

// BONUS: add debounce to avoid fetching on every keystroke
import { useDebounce } from "./useDebounce"; // custom hook

function WeatherAppDebounced() {
  const [city, setCity] = useState("London");
  const debouncedCity = useDebounce(city, 400); // only fetch after 400ms pause

  // useEffect depends on debouncedCity instead of city
  // ... rest of implementation same as above
}

// useDebounce custom hook
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

> [!warning] Common Mistakes
> - Not realizing that AbortError needs to be swallowed — setting `error` state from an AbortError causes a confusing UX
> - Adding `city` to deps but still having the duplicate fetch in `handleChange` — the handler should ONLY call `setCity`
> - Not encoding the city name with `encodeURIComponent` — city names with spaces will break the URL

**Follow-up questions:**
- "Explain what a race condition is and how exactly `AbortController` prevents it."
- "What would happen if you used a `ref` to track the latest city instead of aborting the fetch?"
- "Why is `encodeURIComponent` important here?"
- "How would you add a 5-minute cache so you don't re-fetch the same city?"

---

## 9. Write `.reduce()` from Scratch 🟡

**The interview prompt:**

> "Implement `Array.prototype.myReduce` — a custom version of the native `.reduce()` method. It should handle: a callback, an optional initial value, reduce without initial value using the first element, throw an error on empty array with no initial value."

**What's being tested:**
- Understanding of how `reduce` actually works internally
- Prototype extension
- Edge case handling
- Callback signature: `(accumulator, currentValue, currentIndex, array)`

> [!tip] Key Insight
> The trickiest part is handling the optional initial value. When no initial value is given: (1) start accumulator at `array[0]`, (2) start iteration from index 1. When initial value is given: start accumulator at `initialValue`, start iteration from index 0. If the array is empty and no initial value was given, `Array.prototype.reduce` throws a `TypeError` — replicate this.

**Full solution:**

```javascript
/**
 * Custom implementation of Array.prototype.reduce
 * Attaches to Array.prototype so it can be called like [].myReduce(...)
 */
Array.prototype.myReduce = function (callback, initialValue) {
  // 'this' refers to the array the method is called on
  const array = this;
  const length = array.length;

  // Validate callback
  if (typeof callback !== "function") {
    throw new TypeError(`${callback} is not a function`);
  }

  let accumulator;
  let startIndex;

  // Determine starting state based on whether initialValue was provided
  const hasInitialValue = arguments.length >= 2;

  if (hasInitialValue) {
    accumulator = initialValue;
    startIndex = 0;
  } else {
    // No initial value: must have at least one element
    if (length === 0) {
      throw new TypeError("Reduce of empty array with no initial value");
    }
    accumulator = array[0];
    startIndex = 1;
  }

  // Main loop
  for (let i = startIndex; i < length; i++) {
    // Skip holes in sparse arrays (mirroring native behavior)
    if (!(i in array)) continue;

    accumulator = callback(accumulator, array[i], i, array);
  }

  return accumulator;
};

// ---- Tests ----

// Basic sum
console.log([1, 2, 3, 4].myReduce((acc, val) => acc + val, 0)); // 10

// Sum without initial value
console.log([1, 2, 3, 4].myReduce((acc, val) => acc + val)); // 10

// Flatten
console.log([[1, 2], [3, 4], [5]].myReduce((acc, val) => acc.concat(val), [])); // [1,2,3,4,5]

// Count occurrences
const words = ["apple", "banana", "apple", "cherry", "banana", "apple"];
const counts = words.myReduce((acc, word) => {
  acc[word] = (acc[word] || 0) + 1;
  return acc;
}, {});
console.log(counts); // { apple: 3, banana: 2, cherry: 1 }

// Edge: empty array with initial value
console.log([].myReduce((acc, val) => acc + val, 0)); // 0

// Edge: empty array without initial value → should throw
try {
  [].myReduce((acc, val) => acc + val);
} catch (e) {
  console.log(e.message); // "Reduce of empty array with no initial value"
}

// Edge: single element without initial value
console.log([42].myReduce((acc, val) => acc + val)); // 42 (callback never called)
```

> [!warning] Common Mistakes
> - Using `initialValue !== undefined` instead of `arguments.length >= 2` to detect presence of initial value — `undefined` is a valid initial value!
> - Forgetting to check for sparse arrays with `i in array`
> - Off-by-one error: when no initial value, start loop at index 1, not 0

**Follow-up questions:**
- "Implement `myMap` and `myFilter` using your `myReduce`."
- "What happens if you call `.reduce()` on a sparse array like `[1,,3]`?"
- "Why is `arguments.length >= 2` safer than checking `initialValue !== undefined`?"
- "Can you implement `myReduce` as a standalone function instead of a prototype method?"

---

## 10. Write `.get()` from Lodash 🟡

**The interview prompt:**

> "Implement Lodash's `_.get(object, path, defaultValue)`. It should safely access deeply nested properties using a string path with dot notation and bracket notation for arrays."

```javascript
const obj = { a: { b: { c: 42 } }, d: [1, 2, 3] };

_.get(obj, "a.b.c")        // 42
_.get(obj, "d[1]")         // 2
_.get(obj, "a.b.x", "N/A") // "N/A" (default, path doesn't exist)
_.get(obj, "a.b.c.d.e")    // undefined (deep miss, no default)
```

**What's being tested:**
- String parsing (split on `.` and `[n]`)
- Recursive or iterative traversal of nested objects
- Null safety at each step
- Default value handling

> [!tip] Key Insight
> The key step is normalizing the path string into an array of keys. The trick is to replace `[n]` bracket notation with `.n` dot notation first, then split on `.`. So `"a[0].b"` becomes `["a", "0", "b"]`. Then reduce over the keys, returning `undefined` the moment a key doesn't exist (or the current value is null/undefined).

**Full solution:**

```javascript
/**
 * Safely get a deeply nested value from an object.
 * @param {object} obj - The source object
 * @param {string|string[]} path - Dot/bracket path or array of keys
 * @param {*} defaultValue - Returned if path doesn't resolve
 * @returns {*}
 */
function get(obj, path, defaultValue = undefined) {
  if (obj == null || path == null) return defaultValue;

  // Normalize path to an array of string keys
  // "a.b[0].c" → ["a", "b", "0", "c"]
  const keys = Array.isArray(path)
    ? path
    : path
        .replace(/\[(\d+)\]/g, ".$1") // convert [n] to .n
        .split(".")
        .filter(Boolean);             // remove empty strings from leading dots

  // Walk the object
  let current = obj;
  for (const key of keys) {
    if (current == null) return defaultValue; // null or undefined — bail out
    current = current[key];
  }

  // If we arrived at undefined, return defaultValue
  return current === undefined ? defaultValue : current;
}

// ---- Tests ----
const obj = {
  a: { b: { c: 42 } },
  d: [10, 20, 30],
  e: null,
};

console.log(get(obj, "a.b.c"));           // 42
console.log(get(obj, "a.b.c.d.e"));       // undefined
console.log(get(obj, "d[1]"));            // 20
console.log(get(obj, "d[5]", "missing")); // "missing"
console.log(get(obj, "e.foo", "none"));   // "none" (null-safe)
console.log(get(obj, "a.b.x", "N/A"));   // "N/A"
console.log(get(null, "a.b"));            // undefined
console.log(get(obj, ["a", "b", "c"]));   // 42 (array path support)
console.log(get(obj, "a.b.c", "def"));   // 42 (default ignored when value found)

// ---- Edge: value is explicitly null (not undefined) ----
const obj2 = { a: { b: null } };
console.log(get(obj2, "a.b", "fallback")); // null (null is a valid value, not defaultValue)
// Note: current !== undefined → null is returned, not defaultValue
```

> [!warning] Common Mistakes
> - Treating `null` as "not found" and returning `defaultValue` — `null` is a valid value; only `undefined` should trigger the default
> - Not handling `[0]` bracket notation — the regex replacement step is easy to forget
> - Not filtering empty strings after split — `".a.b"` splits to `["", "a", "b"]`

**Follow-up questions:**
- "Implement `_.set(object, path, value)` — the inverse operation."
- "What if the path contains a key that is literally the string `'0'` vs the number `0`? How would you handle that?"
- "How would you handle escaped dots in keys, like `'a\\.b.c'` meaning `{a.b: {c: ...}}`?"
- "What is the time and space complexity?" (O(d) time and space where d is path depth)

---

## 11. Fix S from SOLID — Code Review 🟡

**The interview prompt:**

> "Review this `UserService` class. It violates the Single Responsibility Principle. Identify how and refactor it."

```javascript
// Violates SRP: one class does 3 unrelated things
class UserService {
  constructor(db) {
    this.db = db;
  }

  getUser(id) {
    return this.db.query(`SELECT * FROM users WHERE id = ${id}`);
  }

  authenticateUser(username, password) {
    const user = this.db.query(`SELECT * FROM users WHERE username = '${username}'`);
    return user && user.password === hashPassword(password);
  }

  sendWelcomeEmail(user) {
    const smtp = new SMTPClient();
    smtp.send({
      to: user.email,
      subject: "Welcome!",
      body: `Hello ${user.name}`,
    });
  }

  logUserAction(userId, action) {
    console.log(`[${new Date().toISOString()}] User ${userId}: ${action}`);
    this.db.query(`INSERT INTO logs VALUES (${userId}, '${action}')`);
  }
}
```

**What's being tested:**
- Understanding of SOLID principles (specifically S)
- Ability to decompose responsibilities
- Interface design / dependency injection

> [!tip] Key Insight
> A class has a single responsibility when there is only ONE reason for it to change. Ask: "Who would request changes to this class?" If the answer is "the DB team AND the email team AND the security team", the class has too many responsibilities. Split it so each class has one owner.

**Full refactored solution:**

```javascript
// ============================================================
// PROBLEM: UserService handles:
//   1. Data access (querying the DB for users)
//   2. Authentication (password checking)
//   3. Email sending (SMTP logic)
//   4. Logging (DB + console logging)
//
// Each of these has a different reason to change:
//   - DB schema changes → only UserRepository should change
//   - Auth logic changes → only AuthService should change
//   - Email template changes → only EmailService should change
//   - Log format changes → only Logger should change
// ============================================================

// ---- 1. UserRepository: only DB access ----
class UserRepository {
  constructor(db) {
    this.db = db;
  }

  findById(id) {
    // Use parameterized queries to prevent SQL injection
    return this.db.query("SELECT * FROM users WHERE id = ?", [id]);
  }

  findByUsername(username) {
    return this.db.query("SELECT * FROM users WHERE username = ?", [username]);
  }
}

// ---- 2. AuthService: only authentication logic ----
class AuthService {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }

  authenticate(username, password) {
    const user = this.userRepository.findByUsername(username);
    if (!user) return false;
    return user.password === hashPassword(password);
  }
}

// ---- 3. EmailService: only email sending ----
class EmailService {
  constructor(smtpClient) {
    this.smtpClient = smtpClient;
  }

  sendWelcomeEmail(user) {
    return this.smtpClient.send({
      to: user.email,
      subject: "Welcome!",
      body: `Hello ${user.name}, welcome to our platform!`,
    });
  }
}

// ---- 4. Logger: only logging ----
class Logger {
  constructor(db) {
    this.db = db;
  }

  logUserAction(userId, action) {
    const timestamp = new Date().toISOString();
    console.log(`[${timestamp}] User ${userId}: ${action}`);
    this.db.query("INSERT INTO logs (user_id, action, timestamp) VALUES (?, ?, ?)", [
      userId,
      action,
      timestamp,
    ]);
  }
}

// ---- Usage: compose the services where needed ----
class UserRegistrationService {
  constructor(userRepository, emailService, logger) {
    this.userRepository = userRepository;
    this.emailService = emailService;
    this.logger = logger;
  }

  registerUser(userData) {
    const user = this.userRepository.create(userData);
    this.emailService.sendWelcomeEmail(user);
    this.logger.logUserAction(user.id, "registered");
    return user;
  }
}
```

> [!warning] Common Mistakes
> - Creating too many tiny classes — SRP doesn't mean "one method per class". It means "one reason to change"
> - Forgetting to fix the SQL injection vulnerability (string interpolation in queries) — always mention this
> - Not discussing dependency injection — each class receives its dependencies via constructor, making it testable

**Follow-up questions:**
- "How does splitting this into 4 classes make testing easier?"
- "What if AuthService needs to log failed login attempts? Which class should handle that?"
- "What's the difference between SRP and Separation of Concerns?"
- "How would you mock the `EmailService` in a unit test for `UserRegistrationService`?"

---

## 12. Fix D from SOLID — Code Review 🔴

**The interview prompt:**

> "This code violates the Dependency Inversion Principle. Explain the problem and refactor it."

```javascript
// High-level module (business logic) directly depends on low-level module (MySQL)
class OrderService {
  constructor() {
    this.db = new MySQLDatabase(); // tightly coupled to a specific implementation
  }

  createOrder(order) {
    this.db.save(order);
    // ...
  }

  getOrder(id) {
    return this.db.find(id);
  }
}

class MySQLDatabase {
  save(data) { /* MySQL-specific code */ }
  find(id) { /* MySQL-specific code */ }
}
```

**What's being tested:**
- Understanding of DIP: high-level modules should not depend on low-level modules — both should depend on abstractions
- Dependency injection pattern
- How to design for testability and extensibility

> [!tip] Key Insight
> The Dependency Inversion Principle has two rules: (1) High-level modules should not depend on low-level modules — both should depend on abstractions. (2) Abstractions should not depend on details — details should depend on abstractions. The fix is to define an interface (or in JavaScript, a duck-typed contract) and inject the concrete implementation from outside the class.

**Full refactored solution:**

```javascript
// ============================================================
// PROBLEM: OrderService creates MySQLDatabase inside its constructor.
// This means:
//   - You cannot test OrderService without a real MySQL database
//   - You cannot switch to PostgreSQL or MongoDB without editing OrderService
//   - OrderService (business logic) is coupled to an infrastructure detail
//
// DIP FIX: Define an abstraction (interface/contract).
//   Both OrderService and the DB classes depend on the abstraction.
// ============================================================

// ---- The abstraction (interface/contract) ----
// JavaScript has no `interface` keyword, but we can define the contract
// via documentation or use a base class that throws on unimplemented methods.

class DatabaseRepository {
  save(data) {
    throw new Error("save() must be implemented");
  }
  find(id) {
    throw new Error("find() must be implemented");
  }
  delete(id) {
    throw new Error("delete() must be implemented");
  }
}

// ---- Low-level modules implement the abstraction ----

class MySQLDatabase extends DatabaseRepository {
  save(data) {
    console.log("MySQL: saving", data);
    // MySQL-specific implementation
  }
  find(id) {
    console.log("MySQL: finding", id);
    // MySQL-specific implementation
  }
  delete(id) {
    console.log("MySQL: deleting", id);
  }
}

class PostgreSQLDatabase extends DatabaseRepository {
  save(data) {
    console.log("PostgreSQL: saving", data);
  }
  find(id) {
    console.log("PostgreSQL: finding", id);
  }
  delete(id) {
    console.log("PostgreSQL: deleting", id);
  }
}

class InMemoryDatabase extends DatabaseRepository {
  constructor() {
    super();
    this.store = new Map();
  }
  save(data) {
    this.store.set(data.id, data);
  }
  find(id) {
    return this.store.get(id) ?? null;
  }
  delete(id) {
    this.store.delete(id);
  }
}

// ---- High-level module depends on the abstraction, not a concrete class ----

class OrderService {
  // Inject the dependency — OrderService doesn't know or care which DB is used
  constructor(database) {
    if (!(database instanceof DatabaseRepository)) {
      throw new TypeError("database must implement DatabaseRepository");
    }
    this.db = database;
  }

  createOrder(order) {
    this.db.save(order);
    return order;
  }

  getOrder(id) {
    return this.db.find(id);
  }
}

// ---- Production usage ----
const mysqlDb = new MySQLDatabase();
const orderService = new OrderService(mysqlDb);
orderService.createOrder({ id: 1, product: "Laptop", amount: 999 });

// ---- Testing with InMemoryDatabase — no real DB needed ----
const testDb = new InMemoryDatabase();
const testOrderService = new OrderService(testDb);
testOrderService.createOrder({ id: 1, product: "Test item", amount: 10 });
console.log(testOrderService.getOrder(1)); // { id: 1, product: "Test item", amount: 10 }

// ---- TypeScript version with proper interface ----
/*
interface IDatabase {
  save(data: unknown): void;
  find(id: string | number): unknown;
  delete(id: string | number): void;
}

class OrderService {
  constructor(private readonly db: IDatabase) {}

  createOrder(order: Order): Order {
    this.db.save(order);
    return order;
  }
}
*/
```

> [!warning] Common Mistakes
> - Confusing DIP with Dependency Injection — DIP is a principle; DI is a technique used to achieve it. They are related but not identical.
> - Only partially decoupling — creating the database inside a factory function but still inside the class is not DIP
> - Not mentioning testability as the primary practical benefit

**Follow-up questions:**
- "What is the difference between Dependency Inversion and Dependency Injection?"
- "How would you wire these dependencies together in a real application? Have you used an IoC container?"
- "How does this apply in a React context? (Hint: Context API, custom hooks, props)"
- "Walk me through the other SOLID principles briefly — which do you find most practically useful?"
- "What is the Open/Closed Principle and how does it relate to DIP?"

---

> [!summary] Quick Reference
> | # | Task | Difficulty | Core Concept |
> |---|------|------------|--------------|
> | 1 | Help the Traveller | 🟢 Easy | Sort + Reduce |
> | 2 | Debounce | 🟡 Medium | Closures + setTimeout |
> | 3 | Todo Code Review | 🟡 Medium | React fundamentals |
> | 4 | Advanced Todo Review | 🔴 Hard | Architecture + Perf |
> | 5 | First Unique Name | 🟡 Medium | Map + Frequency counting |
> | 6 | Circular Rotation | 🟢 Easy | String substring trick |
> | 7 | Movie App from Scratch | 🔴 Hard | Full React app |
> | 8 | Fix Weather App | 🟡 Medium | useEffect + race conditions |
> | 9 | Write `.reduce()` | 🟡 Medium | Prototype + edge cases |
> | 10 | Write `.get()` | 🟡 Medium | Path parsing + recursion |
> | 11 | Fix S from SOLID | 🟡 Medium | Single Responsibility |
> | 12 | Fix D from SOLID | 🔴 Hard | Dependency Inversion |
