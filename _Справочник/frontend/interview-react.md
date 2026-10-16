> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 React]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# React.js & Redux — Interview Preparation

> **Last updated:** 2026-03-21
> **Topics:** React Hooks, Component Patterns, Performance, Reconciliation, Redux Architecture

---

## Table of Contents

### React.js

| # | Topic | Difficulty |
|---|-------|------------|
| — | [[#React Hooks Reference Table\|React Hooks Reference Table]] | — |
| — | [[#Lifecycle Diagram — Hooks vs Class Components\|Lifecycle Diagram]] | — |
| 1 | [[#1. Rules of Hooks 🟡\|Rules of Hooks]] | 🟡 Medium |
| 2 | [[#2. What Happens if You Call Hooks Conditionally? 🔴\|Hooks Called Conditionally]] | 🔴 Hard |
| 3 | [[#3. useLayoutEffect 🔴\|useLayoutEffect]] | 🔴 Hard |
| 4 | [[#4. Advanced React Hooks 🔴\|Advanced React Hooks]] | 🔴 Hard |
| 5 | [[#5. Class Component Lifecycle 🟡\|Class Component Lifecycle]] | 🟡 Medium |
| 6 | [[#6. useRef vs useState 🟡\|useRef vs useState]] | 🟡 Medium |
| 7 | [[#7. HOC — Higher Order Components 🟡\|HOC — Higher Order Components]] | 🟡 Medium |
| 8 | [[#8. Controlled vs Uncontrolled Components 🟢\|Controlled vs Uncontrolled Components]] | 🟢 Easy |
| 9 | [[#9. Virtual DOM 🔴\|Virtual DOM]] | 🔴 Hard |
| 10 | [[#10. React Reconciliation 🔴\|React Reconciliation]] | 🔴 Hard |
| 11 | [[#11. Lazy Loading 🟡\|Lazy Loading]] | 🟡 Medium |
| 12 | [[#12. React Application Setup 🟡\|React Application Setup]] | 🟡 Medium |
| 13 | [[#13. JSX 🟡\|JSX]] | 🟡 Medium |
| 14 | [[#14. useMemo 🟡\|useMemo]] | 🟡 Medium |
| 15 | [[#15. useCallback 🟡\|useCallback]] | 🟡 Medium |
| 16 | [[#16. memo() 🔴\|memo()]] | 🔴 Hard |
| 17 | [[#17. useEffect 🟡\|useEffect]] | 🟡 Medium |
| 18 | [[#18. React.Fragment 🟢\|React.Fragment]] | 🟢 Easy |
| 19 | [[#19. useContext and Prop Drilling 🟡\|useContext and Prop Drilling]] | 🟡 Medium |
| 20 | [[#20. Memory Leaks in React 🔴\|Memory Leaks in React]] | 🔴 Hard |
| 21 | [[#21. React v19 Changes 🔴\|React v19 Changes]] | 🔴 Hard |
| 22 | [[#22. renderToStaticMarkup and renderToNodeStream — SSR 🔴\|renderToStaticMarkup / renderToNodeStream]] | 🔴 Hard |

### Redux

| # | Topic | Difficulty |
|---|-------|------------|
| — | [[#Redux Data Flow Diagram\|Redux Data Flow Diagram]] | — |
| 23 | [[#23. State Manager Purpose 🟢\|State Manager Purpose]] | 🟢 Easy |
| 24 | [[#24. State Manager Pros and Cons 🟡\|State Manager Pros and Cons]] | 🟡 Medium |
| 25 | [[#25. Redux Flow 🟡\|Redux Flow]] | 🟡 Medium |
| 26 | [[#26. Flux Pattern 🟡\|Flux Pattern]] | 🟡 Medium |
| 27 | [[#27. Store 🟢\|Store]] | 🟢 Easy |
| 28 | [[#28. Reducers 🟡\|Reducers]] | 🟡 Medium |
| 29 | [[#29. Selectors 🟢\|Selectors]] | 🟢 Easy |
| 30 | [[#30. Actions and Action Creators 🟢\|Actions and Action Creators]] | 🟢 Easy |

---

## React Hooks Reference Table

| Hook | Purpose | When to Use |
|------|---------|-------------|
| `useState` | Local component state | Any mutable state value |
| `useEffect` | Side effects after render | API calls, subscriptions, timers |
| `useLayoutEffect` | Side effects before paint | DOM measurements, synchronous mutations |
| `useRef` | Mutable ref, DOM access | DOM nodes, persisting values without re-render |
| `useMemo` | Memoize computed value | Expensive calculations, stable object references |
| `useCallback` | Memoize function reference | Passing callbacks to memoized children |
| `useContext` | Consume React context | Avoid prop drilling for global-ish state |
| `useReducer` | Complex state logic | State machines, multiple sub-values |
| `useId` | Generate stable unique ID | Accessibility attributes, form labels |
| `useTransition` | Mark updates as non-urgent | Deferring slow renders |
| `useDeferredValue` | Defer re-render of a value | Keeping UI responsive during slow updates |
| `useImperativeHandle` | Customize ref exposed to parent | Custom focus, scroll, animation APIs |
| `useDebugValue` | Custom Hook debugger label | Custom Hooks shown in DevTools |

---

## Lifecycle Diagram — Hooks vs Class Components

```
MOUNTING
┌─────────────────────────────────────────────────────────────────┐
│  Class Component          │  Functional Component (Hooks)       │
│─────────────────────────────────────────────────────────────────│
│  constructor()            │  useState() / useReducer() init     │
│  render()                 │  Function body executes (render)    │
│  [DOM update]             │  [DOM update]                       │
│  componentDidMount()      │  useLayoutEffect() ← sync, blocks  │
│                           │  [Browser paint]                    │
│                           │  useEffect()      ← async, after   │
└─────────────────────────────────────────────────────────────────┘

UPDATING (state or props change)
┌─────────────────────────────────────────────────────────────────┐
│  shouldComponentUpdate()  │  React.memo / useMemo check         │
│  render()                 │  Function body re-executes          │
│  [DOM update]             │  [DOM update]                       │
│  componentDidUpdate()     │  useLayoutEffect() cleanup + setup  │
│                           │  [Browser paint]                    │
│                           │  useEffect() cleanup + setup        │
└─────────────────────────────────────────────────────────────────┘

UNMOUNTING
┌─────────────────────────────────────────────────────────────────┐
│  componentWillUnmount()   │  useLayoutEffect() cleanup          │
│                           │  useEffect() cleanup                │
└─────────────────────────────────────────────────────────────────┘
```

> [!tip] Key Timing Difference
> `useLayoutEffect` fires **synchronously after DOM mutations but before the browser paints**. `useEffect` usually fires **asynchronously after the browser has painted** (after a discrete user interaction like a click it may run before paint). This is why `useLayoutEffect` can cause visual flicker if misused.

---

## 1. Rules of Hooks 🟡

> [!info] Reference
> https://react.dev/reference/rules/rules-of-hooks

### Core Answer

React Hooks have two inviolable rules that exist because React relies on the **call order** of hooks to associate internal state with each hook call.

**Rule 1 — Only Call Hooks at the Top Level**
Never call hooks inside loops, conditions, or nested functions. Always call them at the top level of your React function so that hooks are called in the same order on every render.

**Rule 2 — Only Call Hooks from React Functions**
Only call hooks from React function components or custom hooks — never from regular JavaScript functions, class components, or event handlers.

```tsx
// ✅ CORRECT — top level, unconditional
function SearchResults({ query }: { query: string }) {
  const [results, setResults] = useState<string[]>([]);
  const debouncedQuery = useDebounced(query, 300); // custom hook

  useEffect(() => {
    fetchResults(debouncedQuery).then(setResults);
  }, [debouncedQuery]);

  return <ul>{results.map(r => <li key={r}>{r}</li>)}</ul>;
}

// ❌ WRONG — hook inside condition
function BadComponent({ isLoggedIn }: { isLoggedIn: boolean }) {
  if (isLoggedIn) {
    const [user, setUser] = useState(null); // Breaks hook ordering!
  }
}
```

> [!warning] Why This Rule Exists
> React tracks hooks by their **call index**. On each render, React expects hook #1 to be `useState`, hook #2 to be `useEffect`, etc. If you skip a hook call (via a condition), all subsequent hooks shift by one index — React assigns them the wrong state. This causes silent, hard-to-debug bugs.

### Interview Answer Template
> "The two rules of hooks ensure React can correctly match hook calls to their internal state between renders. Since React uses the call order as the implicit key, any conditional or loop-based hook call would corrupt that mapping. The `eslint-plugin-react-hooks` enforces these rules automatically."

---

## 2. What Happens if You Call Hooks Conditionally? 🔴

### Core Answer

Calling hooks conditionally violates the Rules of Hooks and causes **hook order corruption** — React will assign the wrong state to the wrong hook call, leading to unpredictable, hard-to-debug bugs.

```tsx
// ❌ DANGEROUS — conditional hook call
function ProfilePage({ userId }: { userId: string | null }) {
  if (!userId) return <Login />;

  // On first render userId is null  → useState is hook #1, skipped
  // On second render userId is set → useState is hook #1, but React
  // expected a different hook here. State is now mismatched!
  const [profile, setProfile] = useState(null);

  useEffect(() => {
    fetchProfile(userId).then(setProfile);
  }, [userId]);

  return <div>{profile?.name}</div>;
}

// ✅ CORRECT — condition inside the component body, hooks always called
function ProfilePage({ userId }: { userId: string | null }) {
  const [profile, setProfile] = useState(null);

  useEffect(() => {
    if (!userId) return; // guard inside the hook
    fetchProfile(userId).then(setProfile);
  }, [userId]);

  if (!userId) return <Login />;
  return <div>{profile?.name}</div>;
}
```

> [!danger] What Actually Breaks
> React internally stores hook state in a linked list per fiber. Each call to a hook advances an internal cursor. If you conditionally skip a hook, the cursor is off by one for every subsequent hook — causing `useState` to return another hook's value, `useEffect` to run with wrong dependencies, etc.

> [!tip] ESLint
> `eslint-plugin-react-hooks` (included in CRA/Vite defaults) will catch and error on conditional hook calls at build time.

### Interview Answer Template
> "Calling hooks conditionally corrupts React's internal hook-state linked list. React maps hooks to state by their call order, so skipping one shifts all subsequent hooks to the wrong slot. The fix is to always call the hook unconditionally and put the condition inside the hook's body."

---

## 3. useLayoutEffect 🔴

> [!info] Reference
> https://react.dev/reference/react/useLayoutEffect

### Core Answer

`useLayoutEffect` is identical to `useEffect` in API, but fires **synchronously after the DOM is mutated and before the browser paints**. Use it when you need to read layout information or make synchronous DOM mutations that must be visible in the same frame.

```tsx
// API — identical to useEffect
useLayoutEffect(setup, dependencies?)
```

```tsx
// Classic use case: measure DOM element before paint to avoid flicker
function Tooltip({ text, targetRef }: { text: string; targetRef: React.RefObject<HTMLElement> }) {
  const [position, setPosition] = useState({ top: 0, left: 0 });
  const tooltipRef = useRef<HTMLDivElement>(null);

  useLayoutEffect(() => {
    if (!targetRef.current || !tooltipRef.current) return;
    const targetRect = targetRef.current.getBoundingClientRect();
    const tooltipRect = tooltipRef.current.getBoundingClientRect();

    // Calculate position synchronously before browser paint
    setPosition({
      top: targetRect.bottom + 8,
      left: targetRect.left + (targetRect.width - tooltipRect.width) / 2,
    });
  }, [targetRef]);

  return (
    <div
      ref={tooltipRef}
      style={{ position: 'fixed', top: position.top, left: position.left }}
    >
      {text}
    </div>
  );
}
```

### useEffect vs useLayoutEffect

| | `useEffect` | `useLayoutEffect` |
|---|---|---|
| **Timing** | Usually after browser paint (async) | Before browser paint (sync) |
| **Blocks paint?** | No | Yes |
| **Use for** | Data fetching, subscriptions | DOM measurements, preventing flicker |
| **SSR** | Safe (skipped on server) | Warns on server — use carefully |
| **Performance** | Better (non-blocking) | Worse (can delay paint) |

> [!warning] SSR Warning
> `useLayoutEffect` produces a React warning when run on the server because the browser layout phase doesn't exist. Use `useEffect` for SSR-compatible code, or suppress with a `typeof window !== 'undefined'` guard.

> [!tip] Default to useEffect
> Start with `useEffect`. Only switch to `useLayoutEffect` if you see a visible flicker caused by layout reads triggering a state update.

### Interview Answer Template
> "useLayoutEffect fires synchronously after React mutates the DOM but before the browser paints. This makes it ideal for reading layout measurements and immediately adjusting the DOM to prevent a visible flicker. The tradeoff is it blocks the paint, so it should only replace useEffect when flicker is an actual problem."

---

## 4. Advanced React Hooks 🔴

### useCallback

Caches a function reference between renders. Only recreates the function when its dependencies change.

```tsx
const cachedFn = useCallback(fn, dependencies)
```

```tsx
// Without useCallback: handleSave is a new function reference on every render
// → MemoizedForm re-renders even if props haven't changed
function Parent({ productId }: { productId: string }) {
  const handleSave = useCallback(
    (data: FormData) => {
      saveProduct(productId, data);
    },
    [productId] // only recreate when productId changes
  );

  return <MemoizedForm onSave={handleSave} />;
}
```

### useMemo

Caches the **result** of a computation. Re-runs only when dependencies change.

```tsx
const cachedValue = useMemo(calculateValue, dependencies)
```

```tsx
function ProductList({ products, filter }: { products: Product[]; filter: string }) {
  // Expensive filter — only recalculates when products or filter changes
  const filteredProducts = useMemo(
    () => products.filter(p => p.category === filter && p.inStock),
    [products, filter]
  );

  return <ul>{filteredProducts.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

### useLayoutEffect

See [[#3. useLayoutEffect 🔴]] above.

### useReducer

An alternative to `useState` for complex state logic or state with multiple sub-values.

```tsx
const [state, dispatch] = useReducer(reducer, initialArg, init?)
```

```tsx
type State = { count: number; step: number };
type Action = { type: 'increment' } | { type: 'decrement' } | { type: 'setStep'; payload: number };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment': return { ...state, count: state.count + state.step };
    case 'decrement': return { ...state, count: state.count - state.step };
    case 'setStep':   return { ...state, step: action.payload };
    default: return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0, step: 1 });

  return (
    <>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <span>{state.count}</span>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <input
        type="number"
        value={state.step}
        onChange={e => dispatch({ type: 'setStep', payload: Number(e.target.value) })}
      />
    </>
  );
}
```

### useImperativeHandle

Customizes the ref value exposed to parent components when using `forwardRef`.

```tsx
useImperativeHandle(ref, createHandle, dependencies?)
```

```tsx
interface FancyInputHandle {
  focus: () => void;
  clear: () => void;
}

const FancyInput = forwardRef<FancyInputHandle, { placeholder?: string }>(
  ({ placeholder }, ref) => {
    const inputRef = useRef<HTMLInputElement>(null);

    useImperativeHandle(ref, () => ({
      focus: () => inputRef.current?.focus(),
      clear: () => {
        if (inputRef.current) inputRef.current.value = '';
      },
    }), []);

    return <input ref={inputRef} placeholder={placeholder} />;
  }
);

// Parent usage
function Form() {
  const inputRef = useRef<FancyInputHandle>(null);
  return (
    <>
      <FancyInput ref={inputRef} placeholder="Type here" />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
      <button onClick={() => inputRef.current?.clear()}>Clear</button>
    </>
  );
}
```

### useId

Generates a stable unique ID that is consistent between server and client renders.

```tsx
const id = useId()
```

```tsx
function EmailField() {
  const id = useId(); // e.g. ":r3:"
  return (
    <div>
      <label htmlFor={id}>Email</label>
      <input id={id} type="email" />
    </div>
  );
}
// Safe to render multiple instances — each gets a unique id
```

### useTransition

Marks state updates as non-urgent, keeping the UI responsive while slow renders process.

```tsx
const [isPending, startTransition] = useTransition()
```

```tsx
function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<string[]>([]);
  const [isPending, startTransition] = useTransition();

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    setQuery(e.target.value); // urgent: update input immediately

    startTransition(() => {
      // non-urgent: expensive search can yield to other updates
      setResults(expensiveSearch(e.target.value));
    });
  }

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <ResultsList results={results} />
    </>
  );
}
```

> [!tip] useTransition vs useDeferredValue
> Use `useTransition` when you control the state update (wrap the `setState` call). Use `useDeferredValue` when you receive a value as a prop and can't control when it updates.

---

## 5. Class Component Lifecycle 🟡

> [!info] Reference
> https://www.w3schools.com/react/react_lifecycle.asp

### Core Answer

Class components have explicit lifecycle methods that map to three phases:

```
Mounting → Updating → Unmounting
```

```tsx
import { Component, ErrorInfo } from 'react';

interface Props { userId: string; }
interface State { user: User | null; error: string | null; }

class UserProfile extends Component<Props, State> {
  state: State = { user: null, error: null };

  // ── MOUNTING ────────────────────────────────────────────────────

  // Called before first render. Sets initial state.
  // Avoid side effects here (use componentDidMount)
  constructor(props: Props) {
    super(props);
    // this.state = { ... } — prefer class field syntax above
  }

  // Called after component is mounted to the DOM.
  // Safe to make API calls, set up subscriptions, access DOM.
  componentDidMount() {
    this.fetchUser(this.props.userId);
  }

  // ── UPDATING ────────────────────────────────────────────────────

  // Called before re-render. Return false to skip re-render (optimization).
  // Replace with React.PureComponent or React.memo for simple cases.
  shouldComponentUpdate(nextProps: Props, nextState: State): boolean {
    return nextProps.userId !== this.props.userId || nextState.user !== this.state.user;
  }

  // Called after every update (not the initial render).
  // Compare prevProps/prevState to avoid infinite loops.
  componentDidUpdate(prevProps: Props, prevState: State) {
    if (prevProps.userId !== this.props.userId) {
      this.fetchUser(this.props.userId);
    }
  }

  // ── UNMOUNTING ──────────────────────────────────────────────────

  // Cleanup: cancel API calls, clear timers, remove listeners.
  componentWillUnmount() {
    this.abortController?.abort();
  }

  // ── ERROR BOUNDARY ──────────────────────────────────────────────

  // Only in class components — catch render errors in child tree
  static getDerivedStateFromError(error: Error): Partial<State> {
    return { error: error.message };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    logErrorToService(error, info);
  }

  // ── RENDER ──────────────────────────────────────────────────────

  // Pure function — must return JSX, string, null, etc. No side effects.
  render() {
    const { user, error } = this.state;
    if (error) return <div>Error: {error}</div>;
    if (!user) return <div>Loading...</div>;
    return <div>{user.name}</div>;
  }

  private abortController?: AbortController;

  private async fetchUser(id: string) {
    this.abortController = new AbortController();
    try {
      const user = await getUser(id, { signal: this.abortController.signal });
      this.setState({ user });
    } catch (e) {
      if (e instanceof Error && e.name !== 'AbortError') {
        this.setState({ error: e.message });
      }
    }
  }
}
```

### Lifecycle → Hooks Equivalents

| Class Lifecycle | Hooks Equivalent |
|---|---|
| `constructor` | `useState` / `useReducer` initial value |
| `componentDidMount` | `useEffect(() => {...}, [])` |
| `componentDidUpdate` | `useEffect(() => {...}, [deps])` |
| `componentWillUnmount` | `useEffect` cleanup return function |
| `shouldComponentUpdate` | `React.memo` / `useMemo` |
| `getDerivedStateFromError` | No hook equivalent — must use class |
| `componentDidCatch` | No hook equivalent — must use class |

> [!warning] Error Boundaries
> Error boundaries (`getDerivedStateFromError` + `componentDidCatch`) **cannot be implemented with hooks** (still true in React 19). You need a class component as an error boundary wrapper, or the `react-error-boundary` library (which wraps such a class and exposes `<ErrorBoundary>` and its own `useErrorBoundary` hook). React itself has no `useErrorBoundary` hook.

---

## 6. useRef vs useState 🟡

### Core Answer

Both `useRef` and `useState` persist values across renders, but they differ fundamentally in one way: **`useState` triggers a re-render when updated; `useRef` does not**.

```tsx
// useState: value change → re-render
const [count, setCount] = useState(0);

// useRef: value change → NO re-render
const countRef = useRef(0);
```

### When to Use Each

| | `useState` | `useRef` |
|---|---|---|
| **Re-renders on change?** | Yes | No |
| **Use for** | Displayed data, UI state | DOM refs, timers, previous values |
| **Mutable?** | Via setter only | Directly: `ref.current = x` |
| **Readable in render?** | Yes | Yes (but value may be stale) |

```tsx
function StopwatchExample() {
  const [time, setTime] = useState(0);        // triggers re-render → displayed
  const intervalRef = useRef<number | null>(null); // no re-render → internal

  function start() {
    if (intervalRef.current !== null) return;
    intervalRef.current = window.setInterval(() => {
      setTime(t => t + 1); // update display → triggers re-render
    }, 1000);
  }

  function stop() {
    if (intervalRef.current === null) return;
    clearInterval(intervalRef.current);
    intervalRef.current = null; // mutation — no re-render needed
  }

  return (
    <>
      <p>Time: {time}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </>
  );
}
```

```tsx
// Classic ref use case: DOM access
function AutoFocusInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    inputRef.current?.focus(); // direct DOM access
  }, []);

  return <input ref={inputRef} />;
}
```

```tsx
// Tracking previous value without triggering re-renders
function usePrevious<T>(value: T): T | undefined {
  const prevRef = useRef<T | undefined>(undefined); // React 19 types require an initial value
  useEffect(() => {
    prevRef.current = value; // runs after render, stores for next render
  });
  return prevRef.current;
}
```

> [!tip] Key Insight
> If the value needs to appear in the UI → `useState`. If the value is infrastructure (timers, DOM nodes, previous values, abort controllers) → `useRef`.

---

## 7. HOC — Higher Order Components 🟡

### Core Answer

A Higher Order Component is a **function that takes a component and returns a new enhanced component**. It's a pattern for reusing component logic, similar to higher-order functions in JavaScript.

```tsx
// Signature: HOC wraps a component and adds behavior
function withSomething<P extends object>(WrappedComponent: React.ComponentType<P>) {
  return function EnhancedComponent(props: P) {
    // add logic, state, or additional props here
    return <WrappedComponent {...props} />;
  };
}
```

```tsx
// HOC: adds authentication guard
interface WithAuthProps {
  redirectTo?: string;
}

function withAuth<P extends object>(WrappedComponent: React.ComponentType<P>) {
  return function AuthGuard(props: P & WithAuthProps) {
    const { redirectTo = '/login', ...rest } = props as WithAuthProps & P;
    const { isAuthenticated } = useAuth();

    if (!isAuthenticated) {
      return <Navigate to={redirectTo} replace />;
    }

    return <WrappedComponent {...(rest as P)} />;
  };
}

// HOC: adds loading/error states for data fetching
function withData<T, P extends { data: T }>(
  WrappedComponent: React.ComponentType<P>,
  fetchFn: () => Promise<T>
) {
  return function DataLoader(props: Omit<P, 'data'>) {
    const [data, setData] = useState<T | null>(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
      setLoading(true);
      fetchFn()
        .then(setData)
        .catch(e => setError(e.message))
        .finally(() => setLoading(false));
    }, []);

    if (loading) return <Spinner />;
    if (error) return <ErrorMessage message={error} />;
    if (!data) return null;
    return <WrappedComponent {...(props as P)} data={data} />;
  };
}

// Usage
const ProtectedDashboard = withAuth(Dashboard);
const UserListWithData = withData(UserList, fetchUsers);
```

> [!warning] HOC Pitfalls
> - **Display name**: Set `EnhancedComponent.displayName` for DevTools readability
> - **Refs don't pass through**: Use `forwardRef` if the child needs a ref
> - **Prop conflicts**: HOC-injected props can collide with component props
> - **Nesting hell**: Multiple HOCs compose in confusing right-to-left order

> [!tip] HOCs vs Custom Hooks
> Custom Hooks have largely replaced HOCs in modern React. HOCs are still used for cross-cutting concerns that need to wrap JSX (like error boundaries) or when working with class components.

---

## 8. Controlled vs Uncontrolled Components 🟢

### Core Answer

**Controlled component**: React state is the single source of truth. Every state change goes through `onChange` → `setState`.

**Uncontrolled component**: The DOM manages its own state. React reads it via `ref` when needed.

```tsx
// ── CONTROLLED ──────────────────────────────────────────────────
function ControlledForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    submitForm({ name, email }); // always has latest values in state
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={e => setName(e.target.value)} />
      <input value={email} onChange={e => setEmail(e.target.value)} />
      <button type="submit">Submit</button>
    </form>
  );
}

// ── UNCONTROLLED ────────────────────────────────────────────────
function UncontrolledForm() {
  const nameRef = useRef<HTMLInputElement>(null);
  const emailRef = useRef<HTMLInputElement>(null);

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    submitForm({
      name: nameRef.current?.value ?? '',
      email: emailRef.current?.value ?? '',
    }); // read from DOM on demand
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />
      <input ref={emailRef} defaultValue="" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

| | Controlled | Uncontrolled |
|---|---|---|
| **Source of truth** | React state | DOM |
| **Value access** | Always current via state | Via ref on demand |
| **Validation** | Real-time (on change) | On submit |
| **Instant field reset** | `setState('')` | `ref.current.value = ''` |
| **Preferred for** | Most forms | File inputs, quick migrations |

> [!tip] File Inputs
> `<input type="file">` is always uncontrolled — you can't set its value programmatically. Always use a `ref` with file inputs.

---

## 9. Virtual DOM 🔴

### Core Answer

The Virtual DOM (VDOM) is a **lightweight in-memory representation of the real DOM** — a tree of plain JavaScript objects describing what the UI should look like. React uses it to compute the minimum set of actual DOM mutations needed after a state change.

```
State Change → New VDOM tree → Diff with previous VDOM → Patch real DOM
```

```tsx
// What JSX compiles to — this is a VDOM node (plain object)
const element = React.createElement('div', { className: 'box' },
  React.createElement('h1', null, 'Hello'),
  React.createElement('p', null, 'World')
);

// The resulting object:
// {
//   type: 'div',
//   props: {
//     className: 'box',
//     children: [
//       { type: 'h1', props: { children: 'Hello' } },
//       { type: 'p',  props: { children: 'World' } }
//     ]
//   }
// }
```

### The VDOM Lifecycle

```
1. setState() / props change triggered
2. React calls your component function → gets new JSX/VDOM
3. React diffs new VDOM vs previous VDOM (Reconciliation)
4. React computes minimal set of DOM mutations (the "patch")
5. React applies patch to real DOM in a single batch
6. Browser repaints only changed areas
```

> [!info] Why VDOM?
> Direct DOM manipulation is expensive because the DOM is a complex C++ object. JavaScript comparisons are cheap. By batching and minimizing real DOM operations, React avoids unnecessary reflow/repaint cycles.

> [!tip] VDOM is not always faster
> The VDOM adds overhead. Libraries like Svelte compile away the VDOM entirely and update the DOM directly. VDOM's advantage is **developer ergonomics** (declarative UI) plus **good-enough performance** via batching.

---

## 10. React Reconciliation 🔴

### Core Answer

Reconciliation is React's algorithm for deciding **how to update the DOM** when the component tree changes. It compares the new VDOM tree with the previous one and produces the minimal set of DOM mutations.

### The Diffing Algorithm — Key Heuristics

**Heuristic 1: Different element types → destroy and rebuild subtree**

```tsx
// Before: <div> → After: <section>
// React unmounts div and ALL its children, then mounts new section subtree
// Even if children are identical — no reuse across type changes
<div>
  <Counter />
</div>
// → becomes →
<section>
  <Counter /> {/* Counter's state is RESET — new instance */}
</section>
```

**Heuristic 2: Same element type → update props in place**

```tsx
// Before → After
<div className="before" title="old" />
// →
<div className="after" title="old" />
// React only updates className — efficient in-place update
```

**Heuristic 3: Keys identify elements in lists**

```tsx
// ❌ Without keys — React updates by index
// Adding to front causes all items to be updated, not shifted
<ul>
  {items.map(item => <li>{item.name}</li>)}
</ul>

// ✅ With stable keys — React moves/reuses existing DOM nodes
<ul>
  {items.map(item => <li key={item.id}>{item.name}</li>)}
</ul>
```

```tsx
// Why index as key is bad:
const [items, setItems] = useState(['A', 'B', 'C']);

// If we prepend 'Z', index keys see:
// key=0: Z (was A) — React thinks same component, updates content
// key=1: A (was B) — updates content
// key=2: B (was C) — updates content
// key=3: C (new)   — mounts new

// With stable IDs:
// React sees key='z' is new → insert at position 0
// key='a','b','c' unchanged → no DOM mutations
```

### Fiber Reconciler

React 16+ uses the **Fiber** architecture, which makes reconciliation interruptible:

```
Old stack reconciler: synchronous, non-interruptible, one long task
Fiber reconciler:     work split into units, can pause/resume/abort
                      → enables concurrent features: useTransition, Suspense
```

> [!info] Concurrent Features
> With React 18+ concurrent features (opted into per update via `startTransition`, `useDeferredValue`, Suspense — there is no global "Concurrent Mode"), React can interrupt low-priority renders to handle high-priority updates (user input). The reconciler runs in the background and commits atomically when complete.

### Interview Answer Template
> "Reconciliation is React's O(n) algorithm for computing DOM updates. It uses three heuristics: different element types force a full subtree rebuild; same types update in-place; and keys allow efficient list diffing. React 16 introduced the Fiber architecture, making reconciliation interruptible and enabling the concurrent features of React 18+ like startTransition."

---

## 11. Lazy Loading 🟡

> [!info] Reference
> https://react.dev/reference/react/lazy

### Core Answer

`React.lazy()` enables **code splitting** — loading component code only when it's first rendered, reducing the initial bundle size.

```tsx
const LazyComponent = React.lazy(() => import('./HeavyComponent'))
```

```tsx
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

// Code for these pages is NOT in the initial bundle
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings  = lazy(() => import('./pages/Settings'));
const Analytics = lazy(() => import('./pages/Analytics'));

function App() {
  return (
    // Suspense is required — renders fallback while chunk loads
    <Suspense fallback={<PageSkeleton />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings"  element={<Settings />} />
        <Route path="/analytics" element={<Analytics />} />
      </Routes>
    </Suspense>
  );
}
```

```tsx
// Named exports require a default re-export wrapper
// HeavyChart.tsx
export function HeavyChart() { /* ... */ }

// lazy-wrapper.ts
export { HeavyChart as default } from './HeavyChart';

// Usage
const LazyChart = lazy(() => import('./lazy-wrapper'));
```

> [!tip] Error Boundaries with Lazy
> Wrap lazy-loaded components with an Error Boundary to handle chunk load failures (e.g., network issues during deployment):
> ```tsx
> <ErrorBoundary fallback={<ErrorPage />}>
>   <Suspense fallback={<Spinner />}>
>     <LazyPage />
>   </Suspense>
> </ErrorBoundary>
> ```

---

## 12. React Application Setup 🟡

### Core Answer

Modern React apps are typically bootstrapped with **Vite** (preferred) or Create React App (legacy).

```bash
# Vite (recommended — fast HMR, modern defaults)
npm create vite@latest my-app -- --template react-ts
cd my-app && npm install && npm run dev

# Next.js (SSR/SSG)
npx create-next-app@latest my-app --typescript

# Create React App (legacy, slower)
npx create-react-app my-app --template typescript
```

### Entry Point Structure

```tsx
// main.tsx — application entry
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { Provider } from 'react-redux';
import { store } from './store';
import App from './App';
import './index.css';

const root = createRoot(document.getElementById('root')!);

root.render(
  <StrictMode>          {/* enables extra checks in development */}
    <Provider store={store}>
      <App />
    </Provider>
  </StrictMode>
);
```

> [!info] StrictMode Effects
> In development, `StrictMode` double-invokes render functions and `useEffect` setup+cleanup to surface bugs. It has no effect in production.

### Essential Config Files

```
my-app/
├── src/
│   ├── main.tsx          # entry point
│   ├── App.tsx           # root component
│   ├── components/       # shared UI
│   ├── features/         # feature-sliced modules
│   ├── hooks/            # custom hooks
│   ├── store/            # Redux store
│   └── types/            # TypeScript types
├── index.html            # Vite entry HTML
├── vite.config.ts        # build config
├── tsconfig.json         # TypeScript config
└── package.json
```

---

## 13. JSX 🟡

### Core Answer

JSX (JavaScript XML) is a **syntax extension** that lets you write HTML-like markup in JavaScript. Babel/TypeScript transpiles it to `React.createElement()` calls.

```tsx
// JSX
const element = <h1 className="title">Hello, {name}!</h1>;

// Compiled output (React 17+ automatic runtime — no import needed)
import { jsx as _jsx } from 'react/jsx-runtime';
const element = _jsx('h1', { className: 'title', children: `Hello, ${name}!` });
```

### Key JSX Rules

```tsx
// 1. Must return a single root element (or Fragment)
// ❌
return <h1>Title</h1><p>Body</p>
// ✅
return <><h1>Title</h1><p>Body</p></>

// 2. All tags must be closed
// ❌
return <img src="photo.jpg">
// ✅
return <img src="photo.jpg" />

// 3. camelCase attributes
// ❌ class, onclick, tabindex
// ✅ className, onClick, tabIndex

// 4. Expressions in curly braces
const isAdmin = true;
return <button disabled={!isAdmin}>Delete</button>;

// 5. Inline styles as objects
return <div style={{ color: 'red', fontSize: '16px' }}>Text</div>;

// 6. Conditional rendering
return (
  <div>
    {isLoggedIn ? <UserMenu /> : <LoginButton />}
    {error && <ErrorBanner message={error} />}
  </div>
);

// 7. Lists need keys
return (
  <ul>
    {users.map(user => <li key={user.id}>{user.name}</li>)}
  </ul>
);
```

---

## 14. useMemo 🟡

> [!info] Reference
> https://react.dev/reference/react/useMemo

### Core Answer

`useMemo` caches the **result** of a calculation between renders. It only recomputes when its dependencies change.

```tsx
const cachedValue = useMemo(calculateValue, dependencies)
```

### When to Use

```tsx
// ✅ 1. Expensive computation
function DataTable({ rows, sortKey, filter }: TableProps) {
  const processedData = useMemo(() => {
    return rows
      .filter(row => row[filter.key] === filter.value)
      .sort((a, b) => a[sortKey] < b[sortKey] ? -1 : 1);
  }, [rows, sortKey, filter]); // Only reprocess when these change

  return <Table data={processedData} />;
}

// ✅ 2. Stable object reference for memo() child
function Parent({ userId }: { userId: string }) {
  const config = useMemo(
    () => ({ userId, theme: 'dark', lang: 'en' }),
    [userId] // new object ONLY when userId changes
  );

  return <MemoizedChild config={config} />; // won't re-render from config
}

// ✅ 3. Stable dependency for useEffect
function ChatRoom({ roomId }: { roomId: string }) {
  const connectionConfig = useMemo(
    () => ({ url: 'wss://server.com', roomId }),
    [roomId]
  );

  useEffect(() => {
    const ws = new WebSocket(connectionConfig.url);
    return () => ws.close();
  }, [connectionConfig]); // stable reference prevents reconnect every render
}
```

### useMemo vs useCallback

```tsx
// useMemo — memoizes the RESULT (any value)
const sortedList = useMemo(() => sort(list), [list]);

// useCallback — memoizes a FUNCTION (equivalent to useMemo returning a fn)
const handleClick = useCallback(() => doSomething(id), [id]);

// These are equivalent:
const fn1 = useCallback(() => doSomething(id), [id]);
const fn2 = useMemo(() => () => doSomething(id), [id]);
```

> [!warning] Don't Overuse
> `useMemo` adds overhead (memory + comparison logic). Only use it when profiling shows a performance problem, or when you need a stable reference for `memo()` or `useEffect`.

---

## 15. useCallback 🟡

> [!info] Reference
> https://react.dev/reference/react/useCallback

### Core Answer

`useCallback` caches a **function reference** between renders. The same function object is returned unless dependencies change.

```tsx
const cachedFn = useCallback(fn, dependencies)
```

### Primary Use Cases

```tsx
// ✅ 1. Prevent unnecessary re-renders of memo() children
const MemoizedButton = memo(function Button({
  onClick,
  children,
}: {
  onClick: () => void;
  children: React.ReactNode;
}) {
  console.log('Button rendered');
  return <button onClick={onClick}>{children}</button>;
});

function ShoppingCart({ cartId }: { cartId: string }) {
  const handleCheckout = useCallback(() => {
    processCheckout(cartId);
  }, [cartId]); // stable unless cartId changes

  return <MemoizedButton onClick={handleCheckout}>Checkout</MemoizedButton>;
  //      ^ won't re-render just because ShoppingCart re-renders
}

// ✅ 2. Stable function dependency for useEffect
function useWebSocket(url: string) {
  const [messages, setMessages] = useState<string[]>([]);

  const handleMessage = useCallback((event: MessageEvent) => {
    setMessages(prev => [...prev, event.data]);
  }, []); // stable — no deps needed (uses setState updater)

  useEffect(() => {
    const ws = new WebSocket(url);
    ws.addEventListener('message', handleMessage);
    return () => ws.removeEventListener('message', handleMessage);
  }, [url, handleMessage]); // handleMessage is stable, no spurious reconnects

  return messages;
}

// ✅ 3. Custom hooks exposing stable callbacks
function useModal() {
  const [isOpen, setIsOpen] = useState(false);

  const open  = useCallback(() => setIsOpen(true),  []);
  const close = useCallback(() => setIsOpen(false), []);
  const toggle = useCallback(() => setIsOpen(v => !v), []);

  return { isOpen, open, close, toggle };
}
```

> [!tip] Using State Updater Functions to Reduce Dependencies
> ```tsx
> // ❌ todos in dependency array → new function every time todos changes
> const addTodo = useCallback((text: string) => {
>   setTodos([...todos, { id: Date.now(), text }]);
> }, [todos]);
>
> // ✅ updater function → empty dependency array, always stable
> const addTodo = useCallback((text: string) => {
>   setTodos(prev => [...prev, { id: Date.now(), text }]);
> }, []);
> ```

---

## 16. memo() 🔴

> [!info] Reference
> https://react.dev/reference/react/memo

### Core Answer

`React.memo` is a higher-order component that **memoizes a component's output**. React skips re-rendering the component if its props haven't changed (shallow equality by default).

```tsx
const MemoizedComponent = memo(Component, arePropsEqual?)
```

### How Props Comparison Works

React uses `Object.is()` for each prop — this means **objects and functions fail equality by default** because they're different references each render:

```tsx
Object.is(42, 42)           // true  ✓
Object.is('hello', 'hello') // true  ✓
Object.is({}, {})           // false ✗ — different objects
Object.is([], [])           // false ✗ — different arrays
Object.is(() => {}, () => {}) // false ✗ — different functions
```

### Correct Usage

```tsx
// ✅ Memo is effective with primitive props
const UserBadge = memo(function UserBadge({
  id,
  name,
  role,
  isActive,
  onSelect,
}: {
  id: string;
  name: string;
  role: string;
  isActive: boolean;
  onSelect: (id: string) => void;
}) {
  console.log('UserBadge rendered');
  return (
    <span className={isActive ? 'badge active' : 'badge'} onClick={() => onSelect(id)}>
      {name} ({role})
    </span>
  );
});

// ✅ Make object/function props stable with useMemo/useCallback
function UserList({ users }: { users: User[] }) {
  const handleSelect = useCallback((id: string) => {
    selectUser(id);
  }, []); // stable function reference

  return (
    <>
      {users.map(user => (
        // UserBadge won't re-render if user primitives and handleSelect are stable
        <UserBadge
          key={user.id}
          id={user.id}
          name={user.name}
          role={user.role}
          isActive={user.isActive}
          onSelect={handleSelect}
        />
      ))}
    </>
  );
}
```

### Custom Comparison Function

```tsx
interface ChartProps {
  dataPoints: Array<{ x: number; y: number }>;
  title: string;
}

// Custom comparison — only re-render if data actually changed
const Chart = memo(
  function Chart({ dataPoints, title }: ChartProps) {
    return <svg>{/* expensive SVG rendering */}</svg>;
  },
  (prevProps, nextProps) => {
    if (prevProps.title !== nextProps.title) return false;
    if (prevProps.dataPoints.length !== nextProps.dataPoints.length) return false;
    return prevProps.dataPoints.every(
      (point, i) =>
        point.x === nextProps.dataPoints[i].x &&
        point.y === nextProps.dataPoints[i].y
    );
    // true = props equal = skip re-render
    // false = props differ = re-render
  }
);
```

> [!warning] memo() Does NOT Prevent All Re-renders
> A memoized component **still re-renders** when:
> - Its **own state** changes (`useState`, `useReducer`)
> - A **context** it consumes changes (`useContext`)
> Only prop changes are skipped.

> [!danger] Custom Comparison Pitfall
> You must compare **every prop** in the custom function. Forgetting one (especially callbacks) leads to stale closures — the component skips re-rendering but uses outdated event handlers.

### Interview Answer Template
> "React.memo wraps a component and skips re-rendering if all props pass a shallow equality check using Object.is(). Since objects and functions are new references each render, they fail this check — so memo only truly helps with primitive props or when you stabilize references with useMemo and useCallback. Memo doesn't prevent state or context changes from triggering re-renders."

---

## 17. useEffect 🟡

> [!info] Reference
> https://react.dev/reference/react/useEffect

### Core Answer

`useEffect` synchronizes a component with external systems by running side effects after rendering. It usually runs after the browser has painted; when the render was caused by a discrete user interaction (e.g. a click), React may run it before paint.

```tsx
useEffect(setup, dependencies?)
```

### Dependency Array Patterns

```tsx
// No array → runs after EVERY render
useEffect(() => { document.title = 'App'; });

// Empty array → runs once on mount only (in dev StrictMode: setup → cleanup → setup)
useEffect(() => { fetchInitialData(); }, []);

// With deps → runs when any dep changes
useEffect(() => { fetchUser(userId); }, [userId]);
```

### Cleanup Function

```tsx
function ChatRoom({ roomId }: { roomId: string }) {
  useEffect(() => {
    // SETUP: runs after render
    const socket = new WebSocket(`wss://chat.app/rooms/${roomId}`);
    socket.onmessage = handleMessage;

    // CLEANUP: runs before next effect + on unmount
    return () => {
      socket.close();
    };
  }, [roomId]); // reconnect when roomId changes
}
```

### Common Patterns

```tsx
// Data fetching with race condition prevention
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    let cancelled = false; // prevent setting state after unmount

    async function load() {
      const data = await fetchUser(userId);
      if (!cancelled) setUser(data);
    }

    load();
    return () => { cancelled = true; };
  }, [userId]);

  return user ? <div>{user.name}</div> : <Spinner />;
}

// Event listener with cleanup
useEffect(() => {
  const handler = (e: KeyboardEvent) => {
    if (e.key === 'Escape') closeModal();
  };
  window.addEventListener('keydown', handler);
  return () => window.removeEventListener('keydown', handler);
}, [closeModal]); // closeModal should be stable (useCallback)
```

### Execution Timeline

```
Mount:
  render → DOM update → [browser paint] → useEffect setup

Update (deps changed):
  render → DOM update → [browser paint] → cleanup(old) → setup(new)

Unmount:
  cleanup runs one final time
```

> [!warning] When NOT to Use useEffect
> - Transforming data for rendering → compute during render
> - Handling user events → use event handlers
> - Fetching on every render → use React Query / SWR
> - Syncing between React states → derive state instead

---

## 18. React.Fragment 🟢

### Core Answer

`React.Fragment` lets you group multiple elements without adding an extra DOM node. Essential for returning sibling elements without a wrapper `<div>`.

```tsx
// Long form — supports key prop (useful in lists)
<React.Fragment key={item.id}>
  <dt>{item.term}</dt>
  <dd>{item.description}</dd>
</React.Fragment>

// Short form — more common, no key support
<>
  <h1>Title</h1>
  <p>Paragraph</p>
</>
```

```tsx
// Real-world use: table rows (adding <div> would break table structure)
function TableRows({ data }: { data: Row[] }) {
  return (
    <>
      {data.map(row => (
        <React.Fragment key={row.id}>
          <tr>
            <td>{row.name}</td>
            <td>{row.value}</td>
          </tr>
          {row.hasDetails && (
            <tr className="details-row">
              <td colSpan={2}>{row.details}</td>
            </tr>
          )}
        </React.Fragment>
      ))}
    </>
  );
}
```

> [!tip] Why Not Just Wrap in a `<div>`?
> Extra `<div>` wrappers can break CSS layouts (flexbox, grid, table structures) and bloat the DOM. Fragments produce no DOM output at all.

---

## 19. useContext and Prop Drilling 🟡

> [!info] Reference
> https://react.dev/learn/passing-data-deeply-with-context

### Core Answer

**Prop drilling** is passing props through multiple intermediate components that don't need them, just to reach a deeply nested component. `useContext` solves this by making values available anywhere in the component tree without explicit prop passing.

```tsx
// ── PROP DRILLING PROBLEM ───────────────────────────────────────
function App() {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  return <Layout theme={theme} setTheme={setTheme} />;
}

function Layout({ theme, setTheme }: ThemeProps) {
  return <Sidebar theme={theme} setTheme={setTheme} />; // just passing through
}

function Sidebar({ theme, setTheme }: ThemeProps) {
  return <ThemeToggle theme={theme} setTheme={setTheme} />; // finally used here
}
```

```tsx
// ── CONTEXT SOLUTION ────────────────────────────────────────────

// 1. Define context type and create context
interface ThemeContextType {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

const ThemeContext = createContext<ThemeContextType | null>(null);

// 2. Custom hook for type-safe access with null guard
function useTheme(): ThemeContextType {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within ThemeProvider');
  return ctx;
}

// 3. Provider component
function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  const value = useMemo(
    () => ({ theme, setTheme }),
    [theme] // memoize to prevent unnecessary consumer re-renders
  );

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

// 4. Consume anywhere without prop drilling
function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Switch to {theme === 'light' ? 'dark' : 'light'} mode
    </button>
  );
}

// 5. Wrap the tree
function App() {
  return (
    <ThemeProvider>
      <Layout /> {/* no theme props needed anywhere */}
    </ThemeProvider>
  );
}
```

> [!warning] Context Re-render Caveat
> Every component consuming a context re-renders when the context value changes. Memoize the value object (see step 3) or split contexts by update frequency to avoid unnecessary renders.

> [!tip] Context vs Redux
> Context is great for **low-frequency global values** (theme, locale, auth). For **high-frequency state updates** (e.g., real-time data), use Redux or Zustand — they have optimized subscription mechanisms that prevent unnecessary re-renders.

---

## 20. Memory Leaks in React 🔴

### Core Answer

Memory leaks in React occur when a component is unmounted but something still holds a reference to its state or callbacks, preventing garbage collection.

### Common Causes and Fixes

```tsx
// ── 1. ASYNC OPERATION AFTER UNMOUNT ────────────────────────────

// ❌ Leak: sets state after component unmounts
useEffect(() => {
  fetchUser(id).then(user => {
    setUser(user); // component may be gone by now → React warning
  });
}, [id]);

// ✅ Fix: cancel with AbortController
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/users/${id}`, { signal: controller.signal })
    .then(r => r.json())
    .then(user => setUser(user))
    .catch(e => { if (e.name !== 'AbortError') setError(e.message); });

  return () => controller.abort(); // cancel on unmount
}, [id]);

// ── 2. EVENT LISTENERS NOT REMOVED ──────────────────────────────

// ❌ Leak: adds listener on every render, never removes
useEffect(() => {
  window.addEventListener('resize', handleResize);
  // no return! listener piles up and keeps component callback alive
});

// ✅ Fix: cleanup in return
useEffect(() => {
  window.addEventListener('resize', handleResize);
  return () => window.removeEventListener('resize', handleResize);
}, [handleResize]);

// ── 3. TIMERS NOT CLEARED ────────────────────────────────────────

// ❌ Leak: interval keeps running after unmount
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  // missing clearInterval!
}, []);

// ✅ Fix: clear on cleanup
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);

// ── 4. OBSERVABLE / SUBSCRIPTION LEAKS ──────────────────────────

// ✅ Always unsubscribe
useEffect(() => {
  const subscription = observable$.subscribe(handler);
  return () => subscription.unsubscribe();
}, []);

// ── 5. CLOSURE CAPTURING STALE REFERENCES ────────────────────────

// ❌ Closure keeps reference to entire component scope alive
const handleClick = () => {
  hugeDataStructure; // referenced in closure → not GC'd
};

// ✅ Only capture what you need
const handleClick = useCallback(() => {
  processItem(itemId); // only captures primitive id
}, [itemId]);
```

### Detection Tools

```
React DevTools Profiler → look for unnecessary re-mounts
Chrome DevTools → Memory tab → heap snapshots → look for Detached DOM trees
React strict mode → double-invokes effects → surfaces cleanup bugs early
```

> [!tip] The Golden Rule
> Every `useEffect` that sets up a subscription, timer, or listener **must** return a cleanup function that tears it down. Think of setup and cleanup as a pair.

---

## 21. React v19 Changes 🔴

> [!info] Reference
> https://react.dev/blog/2024/12/05/react-19

### Core Answer

React 19 (stable December 2024) introduced several major features that change how you handle forms, actions, transitions, and document metadata.

### Actions — Async Functions in Transitions

```tsx
// React 19: functions passed to transitions are called "Actions"
// They handle pending states, errors, and optimistic updates automatically

function UpdateProfile() {
  const [error, setError] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    startTransition(async () => {
      // async work inside transition — isPending automatically managed
      const error = await updateProfile(formData);
      if (error) setError(error);
    });
  }

  return (
    <form onSubmit={handleSubmit}>
      {error && <p>{error}</p>}
      <button disabled={isPending}>
        {isPending ? 'Saving...' : 'Save'}
      </button>
    </form>
  );
}
```

### New Hooks in React 19

```tsx
// useActionState — manages async action state
import { useActionState } from 'react';

async function submitAction(prevState: State, formData: FormData): Promise<State> {
  const name = formData.get('name') as string;
  const error = await updateUser({ name });
  if (error) return { error };
  return { success: true };
}

function Form() {
  const [state, formAction, isPending] = useActionState(submitAction, { error: null });

  return (
    <form action={formAction}>
      <input name="name" />
      {state.error && <p>{state.error}</p>}
      <button disabled={isPending}>Submit</button>
    </form>
  );
}

// useFormStatus — reads parent <form> submission status
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Submitting...' : 'Submit'}</button>;
}

// useOptimistic — optimistic UI updates
import { useOptimistic } from 'react';

function MessageList({ messages }: { messages: Message[] }) {
  const [optimisticMessages, addOptimistic] = useOptimistic(
    messages,
    (state, newMessage: Message) => [...state, newMessage]
  );

  async function send(text: string) {
    const tempMsg = { id: 'temp', text, pending: true };
    addOptimistic(tempMsg); // show immediately
    await sendMessage(text); // then confirm with server
  }

  return (
    <>
      {optimisticMessages.map(m => (
        <div key={m.id} style={{ opacity: m.pending ? 0.5 : 1 }}>{m.text}</div>
      ))}
    </>
  );
}
```

### Native Document Metadata

```tsx
// React 19: <title>, <meta>, <link> in components — hoisted to <head> automatically
function BlogPost({ post }: { post: Post }) {
  return (
    <article>
      <title>{post.title}</title>          {/* hoisted to <head> */}
      <meta name="description" content={post.summary} />
      <link rel="canonical" href={post.url} />
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
// No more react-helmet or next/head needed for basic metadata
```

### React Compiler (Experimental → Stable Prep)

React Compiler v1.0 is stable (October 2025); it is a build-time plugin (Babel, with integrations for Vite/Next.js), not part of the React runtime.

```tsx
// React Compiler (babel plugin) automatically memoizes components and values
// No need for manual useMemo/useCallback in most cases

// Before compiler:
function ProductCard({ product }: { product: Product }) {
  const price = useMemo(
    () => formatCurrency(product.price),
    [product.price]
  );
  const handleBuy = useCallback(() => addToCart(product.id), [product.id]);

  return <div onClick={handleBuy}>{price}</div>;
}

// With compiler — equivalent, but written simply:
function ProductCard({ product }: { product: Product }) {
  const price = formatCurrency(product.price);
  const handleBuy = () => addToCart(product.id);
  return <div onClick={handleBuy}>{price}</div>;
}
```

### Other Notable Changes

| Feature | Change |
|---|---|
| `ref` as prop | No more `forwardRef` needed — `ref` is a regular prop in React 19 |
| `use()` hook | Read promises and context in render: `const user = use(userPromise)` |
| Error reporting | Improved error messages with full stack traces |
| Hydration | Better error recovery — partial hydration instead of full re-render |
| `Context.Provider` | Can write `<ThemeContext>` instead of `<ThemeContext.Provider>` |

```tsx
// ref as prop — no forwardRef needed in React 19
function Input({ ref, ...props }: React.InputHTMLAttributes<HTMLInputElement> & {
  ref?: React.Ref<HTMLInputElement>;
}) {
  return <input ref={ref} {...props} />;
}

// use() — read async data during render (with Suspense)
function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise); // suspends until resolved
  return <div>{user.name}</div>;
}
```

---

## 22. renderToStaticMarkup and renderToNodeStream — SSR 🔴

### Core Answer

React provides server-side rendering (SSR) APIs to generate HTML on the server, enabling faster initial loads and better SEO.

### renderToStaticMarkup

Renders a React tree to a static HTML string **without hydration markers** (no `<!--$-->` Suspense boundary comments, no `<!-- -->` text separators). Use for truly static content that React will not hydrate.

```tsx
import { renderToStaticMarkup } from 'react-dom/server';

// Email template — no interactivity needed
const emailHtml = renderToStaticMarkup(
  <EmailTemplate
    recipientName="Alice"
    orderTotal={99.99}
    items={orderItems}
  />
);

// Pure HTML string — no React runtime overhead
console.log(emailHtml);
// → <div><h1>Hello Alice!</h1><p>Your order total: $99.99</p>...</div>

// HTTP response
res.setHeader('Content-Type', 'text/html');
res.send(`<!DOCTYPE html>${emailHtml}`);
```

### renderToString vs renderToStaticMarkup

| | `renderToString` | `renderToStaticMarkup` |
|---|---|---|
| Hydration markers | Yes (comment markers like `<!--$-->`; `data-reactroot` is no longer emitted) | No |
| Can hydrate client-side | Yes | No (breaks hydration) |
| Output size | Slightly larger | Smaller |
| Use for | SSR apps | Static HTML (emails, PDFs) |

### renderToNodeStream (Legacy) and renderToPipeableStream (Modern)

`renderToNodeStream` was deprecated in React 18 and removed in React 19. The modern equivalent is `renderToPipeableStream` (Node.js) or `renderToReadableStream` (Edge/Deno).

```tsx
import { renderToPipeableStream } from 'react-dom/server';

// Modern SSR with streaming — sends HTML in chunks as it renders
function handleRequest(req: Request, res: Response) {
  const { pipe, abort } = renderToPipeableStream(
    <App />,
    {
      bootstrapScripts: ['/client.js'], // hydration script

      onShellReady() {
        // Initial HTML shell ready — start streaming
        res.setHeader('Content-Type', 'text/html');
        res.statusCode = 200;
        pipe(res); // streams HTML chunks to client
      },

      onShellError(error) {
        // Shell (above Suspense boundaries) failed
        res.statusCode = 500;
        res.send('<h1>Server Error</h1>');
      },

      onError(error) {
        console.error(error);
      },
    }
  );

  // Abort if client disconnects
  req.on('close', () => abort());
}

// Client hydration
import { hydrateRoot } from 'react-dom/client';
hydrateRoot(document.getElementById('root')!, <App />);
```

### Streaming with Suspense

```tsx
// Server sends HTML in chunks — Suspense boundaries become streaming points
function App() {
  return (
    <html>
      <body>
        <Header />           {/* sent immediately */}
        <Suspense fallback={<Spinner />}>
          <SlowDataComponent /> {/* streamed when ready */}
        </Suspense>
        <Footer />           {/* sent immediately */}
      </body>
    </html>
  );
}
```

> [!tip] SSR vs SSG vs CSR
> - **SSR** (renderToPipeableStream): HTML generated per-request on server. Best for dynamic, personalized content.
> - **SSG** (renderToStaticMarkup at build time): HTML pre-built. Best for content that rarely changes.
> - **CSR** (client-side only): No server HTML. Slower initial load, poor SEO.

---

---

## Redux Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         REDUX DATA FLOW                             │
│                                                                     │
│   ┌──────────┐    dispatch(action)    ┌──────────────────────────┐ │
│   │    UI    │ ─────────────────────► │         Store            │ │
│   │(React)   │                        │  ┌────────────────────┐  │ │
│   │          │ ◄──── state change ─── │  │     Reducer        │  │ │
│   │useSelector│       notification    │  │ (state, action)    │  │ │
│   └──────────┘                        │  │    => newState     │  │ │
│                                       │  └────────────────────┘  │ │
│                                       │         ▲                 │ │
│   ┌──────────┐                        │         │                 │ │
│   │  Action  │ ───── dispatched ──────┼──────── │                 │ │
│   │ Creator  │       to store         │         │                 │ │
│   └──────────┘                        │  ┌──────┴─────────────┐  │ │
│                                       │  │  getState()        │  │ │
│   ┌──────────┐                        │  │  dispatch()        │  │ │
│   │ Selector │ ◄─── getState() ───────│  │  subscribe()       │  │ │
│   └──────────┘                        │  └────────────────────┘  │ │
│                                       └──────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘

Flow: User Event → dispatch(action) → reducer(state, action) → newState
      → store notifies subscribers → useSelector returns new value → re-render
```

---

## 23. State Manager Purpose 🟢

### Core Answer

A state manager provides a **centralized, predictable location for application state** that needs to be shared across multiple components, pages, or features.

> [!example] When You Need a State Manager
> - Multiple components need the same data (shopping cart, user auth, notifications)
> - State needs to persist across page navigation
> - Complex state transitions with business logic
> - Debugging and time-travel through state changes
> - State needs to be synchronized with a server or local storage

### Interview Answer Template
> "A state manager solves the problem of shared mutable state. Instead of passing state through many component layers (prop drilling) or duplicating state in multiple components, all shared state lives in a single store. Components subscribe to only the slices they need, and all mutations go through a predictable, auditable path."

---

## 24. State Manager Pros and Cons 🟡

### Pros

| Benefit | Description |
|---|---|
| Single source of truth | No state synchronization bugs between components |
| Predictable state updates | All mutations through reducers/actions |
| Time-travel debugging | Redux DevTools lets you replay and inspect actions |
| Middleware support | Logging, analytics, async (redux-thunk, redux-saga) |
| Testability | Pure reducers are trivial to unit test |
| Decoupled architecture | UI components don't contain business logic |

### Cons

| Drawback | Description |
|---|---|
| Boilerplate | Actions, reducers, selectors, types for every feature |
| Overkill for simple apps | Local state is often sufficient |
| Learning curve | Flux pattern, immutability, middleware concepts |
| Performance footprint | Subscription overhead for large state trees |
| Verbosity | 5 files to add a counter (pre-Redux Toolkit) |

> [!tip] Redux Toolkit (RTK)
> Redux Toolkit eliminates most boilerplate. It includes Immer for mutable-style state updates, built-in thunk middleware, and `createSlice` to co-locate actions and reducers. RTK Query handles server state (caching, refetching) similar to React Query.

```tsx
// RTK slice — actions + reducer in one place
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface CartState { items: CartItem[]; total: number; }

const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [], total: 0 } as CartState,
  reducers: {
    addItem(state, action: PayloadAction<CartItem>) {
      state.items.push(action.payload); // Immer allows "mutation"
      state.total += action.payload.price;
    },
    removeItem(state, action: PayloadAction<string>) {
      const idx = state.items.findIndex(i => i.id === action.payload);
      if (idx !== -1) {
        state.total -= state.items[idx].price;
        state.items.splice(idx, 1);
      }
    },
  },
});

export const { addItem, removeItem } = cartSlice.actions;
export default cartSlice.reducer;
```

---

## 25. Redux Flow 🟡

> [!info] Reference
> https://redux.js.org/tutorials/fundamentals/part-2-concepts-data-flow

### Core Answer

Redux implements a **strict unidirectional data flow**:

```
UI Event → Action Creator → dispatch(action) → Reducer → New State → UI Update
```

### Full Example

```tsx
// 1. ACTION CREATOR
const increment = (amount: number) => ({
  type: 'counter/incremented' as const,
  payload: amount,
});

// 2. REDUCER — pure function, no side effects
function counterReducer(
  state = { value: 0 },
  action: ReturnType<typeof increment>
) {
  switch (action.type) {
    case 'counter/incremented':
      return { value: state.value + action.payload };
    default:
      return state;
  }
}

// 3. STORE — holds state, dispatches, notifies
import { configureStore } from '@reduxjs/toolkit';
const store = configureStore({ reducer: counterReducer });

// 4. SUBSCRIBE — UI listens for changes
store.subscribe(() => {
  console.log('State:', store.getState());
});

// 5. DISPATCH — triggers the flow
store.dispatch(increment(5)); // → reducer runs → state updates → UI notified

// 6. REACT INTEGRATION
import { useSelector, useDispatch } from 'react-redux';

function Counter() {
  const value = useSelector((state: RootState) => state.value);
  const dispatch = useDispatch();

  return (
    <div>
      <span>{value}</span>
      <button onClick={() => dispatch(increment(1))}>+1</button>
    </div>
  );
}
```

### Three Core Principles

1. **Single source of truth** — one store, one state tree
2. **State is read-only** — only `dispatch(action)` can change state
3. **Changes via pure functions** — reducers must be pure (no mutations, no async)

---

## 26. Flux Pattern 🟡

### Core Answer

Flux is the **architectural pattern** that Redux is based on, originally designed by Facebook. It enforces strict unidirectional data flow to make state mutations predictable.

```
Action → Dispatcher → Store → View → (new Action)
```

### Flux vs Redux

| Aspect | Flux | Redux |
|---|---|---|
| Stores | Multiple stores | Single store |
| Dispatcher | Explicit `Dispatcher` object | Built into store (`dispatch`) |
| Store mutations | Stores mutate themselves | Reducers return new state |
| Boilerplate | Higher | Lower (RTK reduces further) |
| Async handling | In action creators | Middleware (thunk, saga) |
| DevTools | Basic | Excellent (time-travel) |

```
Flux Flow:
┌────────┐    ┌────────────┐    ┌────────┐    ┌──────┐
│ Action │ →  │ Dispatcher │ →  │ Store  │ →  │ View │
└────────┘    └────────────┘    └────────┘    └──────┘
     ▲                                             │
     └─────────────── User Interaction ────────────┘

Redux Flow (simplified Flux):
┌────────┐    ┌─────────────────────┐    ┌──────┐
│ Action │ →  │ Store + Reducer     │ →  │ View │
└────────┘    └─────────────────────┘    └──────┘
     ▲                                       │
     └──────────── User Interaction ─────────┘
```

> [!tip] Key Insight
> The core Flux insight — that UI bugs come from complex, hard-to-trace mutations across many places — is still the fundamental reason Redux (and state managers in general) exist. By forcing all mutations through a single, logged path, you can always answer "what happened and why?"

---

## 27. Store 🟢

> [!info] Reference
> https://redux.js.org/tutorials/fundamentals/part-4-store

### Core Answer

The Redux store is the **single object that holds the entire application state tree**. It provides three methods: `getState()`, `dispatch()`, and `subscribe()`.

```tsx
import { configureStore } from '@reduxjs/toolkit';

// Create store — RTK configures Redux DevTools and thunk middleware automatically
const store = configureStore({
  reducer: {
    counter: counterReducer,
    cart: cartReducer,
    user: userReducer,
  },
});

// TypeScript types derived from store
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

// Typed hooks (best practice)
import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux';
export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;

// Store API
store.getState();           // returns current state
store.dispatch(action);     // dispatches an action
const unsubscribe = store.subscribe(listener); // listen for state changes
unsubscribe();              // remove listener
```

---

## 28. Reducers 🟡

> [!info] Reference
> https://redux.js.org/tutorials/fundamentals/part-3-state-actions-reducers

### Core Answer

A reducer is a **pure function** that takes the current state and an action, and returns a new state. It must be pure: no mutations, no async calls, no random values.

```tsx
// Reducer signature
(state: State = initialState, action: Action) => State
```

```tsx
// RTK createSlice — modern way to write reducers
import { createSlice, PayloadAction, createAsyncThunk } from '@reduxjs/toolkit';

interface UserState {
  entities: Record<string, User>;
  loading: boolean;
  error: string | null;
}

// Async thunk for side effects (fetching)
export const fetchUser = createAsyncThunk(
  'users/fetch',
  async (userId: string) => {
    const response = await api.getUser(userId);
    return response.data as User;
  }
);

const usersSlice = createSlice({
  name: 'users',
  initialState: { entities: {}, loading: false, error: null } as UserState,
  reducers: {
    // Synchronous reducers
    userUpdated(state, action: PayloadAction<User>) {
      state.entities[action.payload.id] = action.payload; // Immer handles immutability
    },
    userDeleted(state, action: PayloadAction<string>) {
      delete state.entities[action.payload];
    },
  },
  // Handle async thunk lifecycle actions
  extraReducers(builder) {
    builder
      .addCase(fetchUser.pending,   (state) => { state.loading = true; state.error = null; })
      .addCase(fetchUser.fulfilled, (state, action) => {
        state.loading = false;
        state.entities[action.payload.id] = action.payload;
      })
      .addCase(fetchUser.rejected,  (state, action) => {
        state.loading = false;
        state.error = action.error.message ?? 'Failed to fetch';
      });
  },
});

export const { userUpdated, userDeleted } = usersSlice.actions;
export default usersSlice.reducer;
```

### Reducer Rules

```tsx
// ✅ Pure reducer — same input always produces same output
function goodReducer(state = initialState, action: Action) {
  switch (action.type) {
    case 'add':
      return { ...state, items: [...state.items, action.payload] }; // new objects
    default:
      return state;
  }
}

// ❌ Impure reducer — side effects and mutations
function badReducer(state = initialState, action: Action) {
  switch (action.type) {
    case 'add':
      state.items.push(action.payload); // mutation!
      fetch('/api/log'); // side effect!
      return state;
    case 'random':
      return { value: Math.random() }; // non-deterministic!
  }
}
```

---

## 29. Selectors 🟢

> [!info] Reference
> https://redux.js.org/usage/deriving-data-selectors

### Core Answer

Selectors are **functions that extract and derive data from Redux state**. They encapsulate state shape knowledge and can be memoized with `createSelector` (Reselect) for performance.

```tsx
// Basic selector — simple extraction
const selectAllUsers = (state: RootState) => state.users.entities;
const selectUserById = (state: RootState, userId: string) =>
  state.users.entities[userId];
const selectIsLoading = (state: RootState) => state.users.loading;

// Memoized selector — recomputes only when inputs change
import { createSelector } from '@reduxjs/toolkit'; // RTK re-exports createSelector

const selectActiveUsers = createSelector(
  [selectAllUsers],                          // input selector(s)
  (users) => Object.values(users).filter(u => u.isActive) // result function
  // only recomputes if selectAllUsers returns a new reference
);

const selectUsersByRole = createSelector(
  [selectAllUsers, (_state: RootState, role: string) => role],
  (users, role) => Object.values(users).filter(u => u.role === role)
);

// Usage in components
function ActiveUserList() {
  const activeUsers = useAppSelector(selectActiveUsers);
  const admins = useAppSelector(state => selectUsersByRole(state, 'admin'));

  return (
    <ul>
      {activeUsers.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

> [!tip] Why Memoized Selectors?
> `useSelector` causes a re-render whenever the returned value changes. If your selector computes a new array (e.g., `filter`, `map`) on every call, it returns a new reference every time — triggering unnecessary re-renders even if the data is the same. `createSelector` memoizes the result and only recomputes when inputs actually change.

---

## 30. Actions and Action Creators 🟢

### Core Answer

**Actions** are plain JavaScript objects with a `type` field that describe what happened. **Action creators** are functions that create and return action objects, making dispatch calls reusable and testable.

```tsx
// ACTION — plain object describing an event
const addItemAction = {
  type: 'cart/itemAdded',
  payload: { id: '123', name: 'Widget', price: 9.99 },
};

// ACTION CREATOR — function that returns an action
function addItem(item: CartItem) {
  return {
    type: 'cart/itemAdded' as const,
    payload: item,
  };
}

// Usage
store.dispatch(addItem({ id: '123', name: 'Widget', price: 9.99 }));
```

```tsx
// RTK createAction — creates typed action creator automatically
import { createAction } from '@reduxjs/toolkit';

const addItem     = createAction<CartItem>('cart/itemAdded');
const removeItem  = createAction<string>('cart/itemRemoved');
const clearCart   = createAction('cart/cleared');

// createAction gives you:
addItem.type     // → 'cart/itemAdded' (string constant)
addItem(item)    // → { type: 'cart/itemAdded', payload: item }
addItem.match(action) // → type guard for this action type

// In component
const dispatch = useAppDispatch();
dispatch(addItem({ id: '123', name: 'Widget', price: 9.99 }));
dispatch(removeItem('123'));
dispatch(clearCart());
```

### Action Type Conventions

```tsx
// Convention: "domain/eventName" (past tense for what happened)
'user/profileUpdated'
'cart/itemAdded'
'auth/sessionExpired'
'notifications/dismissed'

// Async thunk action types (auto-generated by createAsyncThunk)
'users/fetchById/pending'
'users/fetchById/fulfilled'
'users/fetchById/rejected'
```

> [!tip] Action vs Event
> Think of actions as **historical records** ("this happened") not commands ("do this"). `itemAdded` not `addItem`. This past-tense framing makes them easier to reason about in DevTools and helps separate what happened from what to do about it.

---

*Generated 2026-03-21 — React 19 / Redux Toolkit 2.x*
