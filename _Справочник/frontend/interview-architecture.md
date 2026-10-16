> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Архитектура фронтенда]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Frontend Interview Prep — Architecture & Design Patterns

> **File purpose:** Interview preparation covering Frontend Architecture, Functional Programming, and Algorithms.
> **Related files:** [[interview-testing-quality]] | [[interview-general]] | [[interview-README]]

---

## Table of Contents

### Architecture

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#1. Microfrontends\|Microfrontends]] | 🔴 Hard |
| 2 | [[#2. SOLID Principles\|SOLID Principles]] | 🔴 Hard |
| 3 | [[#3. OOP Principles\|OOP Principles]] | 🟡 Medium |
| 4 | [[#4. Feature-Sliced Design\|Feature-Sliced Design]] | 🔴 Hard |
| 5 | [[#5. Design Patterns — Observer, Singleton, Factory\|Design Patterns — Observer, Singleton, Factory]] | 🔴 Hard |
| 6 | [[#6. Atomic Design\|Atomic Design]] | 🟡 Medium |
| 7 | [[#7. Modular Architecture\|Modular Architecture]] | 🟡 Medium |
| 8 | [[#8. Architecture Antipatterns — Big Ball of Mud\|Architecture Antipatterns]] | 🟡 Medium |
| 9 | [[#9. MVC vs MVVM\|MVC vs MVVM]] | 🔴 Hard |

### Functional Programming

| # | Topic | Difficulty |
|---|-------|------------|
| 10 | [[#10. Pure Functions\|Pure Functions]] | 🟡 Medium |
| 11 | [[#11. Immutability\|Immutability]] | 🟡 Medium |
| 12 | [[#12. First-Class Functions\|First-Class Functions]] | 🔴 Hard |
| 13 | [[#13. Currying\|Currying]] | 🟡 Medium |
| 14 | [[#14. Function Composition\|Function Composition]] | 🟢 Easy |

### Algorithms

| # | Topic | Difficulty |
|---|-------|------------|
| 15 | [[#15. Big O Notation\|Big O Notation]] | 🔴 Hard |
| 16 | [[#16. Big O Complexity for Common Algorithms\|Big O Complexity for Common Algorithms]] | 🟡 Medium |
| 17 | [[#17. Data Structures\|Data Structures]] | 🔴 Hard |

---

## Architecture

---

## 1. Microfrontends
**Difficulty:** 🔴 Hard
**Reference:** https://micro-frontends.org/

### What it is
Microfrontends extend the microservices concept to the frontend. A large application is split into smaller, independently deployable frontend units, each owned by a separate team. Each unit can use its own framework, deployment pipeline, and release cycle.

### Core principles
- **Independent deployability** — each microfrontend can be deployed without coordinating with others.
- **Team autonomy** — teams own their slice end-to-end (UI + API + DB).
- **Technology agnosticism** — one team can use React, another Vue. Communication happens via custom events or shared contracts.
- **Isolated failure** — a broken microfrontend should not crash the shell.

### Integration strategies

| Strategy | How it works | Pros | Cons |
|---|---|---|---|
| Build-time (npm packages) | Each MFE published as a package | Simple | Requires full rebuild on change |
| Run-time via iframe | Loaded in iframes | Full isolation | Poor UX, hard communication |
| Run-time via JS (Module Federation) | Webpack loads remote modules at runtime | Dynamic, flexible | Complex config |
| Server-side composition | Server stitches HTML fragments | SEO-friendly | Server dependency |

### Module Federation (Webpack 5) — key concepts
```js
// host/webpack.config.js
new ModuleFederationPlugin({
  name: 'host',
  remotes: {
    cart: 'cart@http://localhost:3001/remoteEntry.js',
  },
});

// cart/webpack.config.js
new ModuleFederationPlugin({
  name: 'cart',
  filename: 'remoteEntry.js',
  exposes: {
    './CartWidget': './src/CartWidget',
  },
  shared: ['react', 'react-dom'], // shared singletons
});
```

### Challenges
- **Shared state** — global auth/user state must be managed via a shared contract (custom events, URL, localStorage).
- **Shared dependencies** — avoid loading React twice by marking libraries as `singleton: true`.
- **CSS leakage** — use CSS Modules, Shadow DOM, or BEM namespaces per MFE.
- **Routing** — the shell router and sub-app routers must not conflict.
- **Testing** — integration tests across MFE boundaries are hard.

> [!tip] Interview Answer Template
> "Microfrontends split a monolithic frontend into independently deployable units, similar to how microservices split a backend. I would choose this approach for large organisations with multiple teams to avoid deployment coupling. The main implementation strategies are build-time composition via npm packages and run-time composition via Webpack Module Federation. The key trade-offs are increased operational complexity versus better team autonomy and independent release cycles."

---

## 2. SOLID Principles
**Difficulty:** 🔴 Hard
**Reference:** https://github.com/ryanmcdermott/clean-code-javascript?tab=readme-ov-file#solid

### S — Single Responsibility Principle
A class/function/module should have one reason to change.

```js
// BAD — UserService does too much
class UserService {
  getUser(id) { /* ... */ }
  renderUserCard(user) { /* DOM logic here — wrong! */ }
  sendWelcomeEmail(user) { /* email logic here — wrong! */ }
}

// GOOD — split responsibilities
class UserService   { getUser(id) { /* ... */ } }
class UserRenderer  { render(user) { /* ... */ } }
class EmailService  { sendWelcome(user) { /* ... */ } }
```

### O — Open/Closed Principle
Open for extension, closed for modification.

```js
// BAD — must modify function every time a new shape is added
function getArea(shape) {
  if (shape.type === 'circle') return Math.PI * shape.r ** 2;
  if (shape.type === 'square') return shape.side ** 2;
}

// GOOD — each shape defines its own area()
class Circle { area() { return Math.PI * this.r ** 2; } }
class Square { area() { return this.side ** 2; } }
function getArea(shape) { return shape.area(); }
```

### L — Liskov Substitution Principle
Subtypes must be substitutable for their base types without altering program correctness.

```js
// BAD — Square overrides setWidth/setHeight in a way that breaks Rectangle contracts
class Rectangle { setWidth(w) { this.w = w; } setHeight(h) { this.h = h; } }
class Square extends Rectangle {
  setWidth(w)  { this.w = this.h = w; } // breaks expectations
}

// GOOD — Square should not extend Rectangle; use a shared interface instead
```

### I — Interface Segregation Principle
No client should be forced to depend on methods it does not use.

```js
// BAD — one giant interface
class Animal {
  eat() {}
  fly() {} // penguins don't fly!
  swim() {}
}

// GOOD — compose small interfaces/mixins
const canFly  = (Base) => class extends Base { fly()  {} };
const canSwim = (Base) => class extends Base { swim() {} };
```

### D — Dependency Inversion Principle
Depend on abstractions, not concretions.

```js
// BAD — high-level module depends on low-level detail
class OrderService {
  constructor() {
    this.db = new MySQLDatabase(); // concrete dependency
  }
}

// GOOD — inject the abstraction
class OrderService {
  constructor(database) { // accepts any object with .save()
    this.db = database;
  }
}
```

> [!tip] Interview Answer Template
> "SOLID is five object-oriented design principles. S means a module does one thing. O means you extend behaviour by adding code, not changing existing code. L means subclasses must honour the contracts of their parent. I means keep interfaces small so clients only depend on what they use. D means depend on abstractions so you can swap implementations. In frontend I apply these most often when designing React component hierarchies and custom hooks."

---

## 3. OOP Principles
**Difficulty:** 🟡 Medium

### Encapsulation
Bundling data and methods, restricting direct access to internal state.

```js
class BankAccount {
  #balance = 0; // private field

  deposit(amount) {
    if (amount > 0) this.#balance += amount;
  }
  getBalance() { return this.#balance; }
}
```

### Inheritance
A child class inherits properties and methods from a parent.

```js
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound.`; }
}
class Dog extends Animal {
  speak() { return `${this.name} barks.`; }
}
```

### Polymorphism
The same interface behaves differently depending on the underlying type.

```js
const animals = [new Dog('Rex'), new Cat('Mittens')];
animals.forEach(a => console.log(a.speak())); // each calls its own speak()
```

### Abstraction
Hiding implementation details and exposing only necessary interfaces.

```js
class HttpClient {
  async get(url) {
    // implementation details hidden
    const res = await fetch(url);
    return res.json();
  }
}
// consumers only call .get() — they don't know about fetch internals
```

> [!tip] Interview Answer Template
> "The four OOP pillars are encapsulation (hide internal state), inheritance (reuse behaviour from a parent class), polymorphism (same method name, different behaviour per type), and abstraction (expose only what the caller needs). In JavaScript, encapsulation is achieved with private class fields (#), and polymorphism naturally occurs through prototype chains and overriding methods."

---

## 4. Feature-Sliced Design
**Difficulty:** 🔴 Hard
**Reference:** https://dev.to/m_midas/feature-sliced-design-the-best-frontend-architecture-4noj

### What it is
Feature-Sliced Design (FSD) is a frontend architectural methodology that organises code by **business features** rather than technical layers. It defines a strict layer hierarchy to prevent chaotic cross-imports.

### Layer hierarchy (top → bottom, can only import from layers below)

```
src/
  app/         — app-wide setup: providers, router, global styles
  pages/       — route-level components (composed of widgets/features)
  widgets/     — self-contained UI blocks (Header, Sidebar, ProductCard)
  features/    — user interactions (AddToCart, AuthForm, SearchBar)
  entities/    — business domain objects (User, Product, Order)
  shared/      — reusable UI kit, utils, API clients, configs
```

### Slices and segments
Each layer (except `app` and `shared`) is divided into **slices** (one per business domain) and each slice contains **segments**:

```
features/
  auth/
    ui/         — React components
    model/      — state (store slices, hooks)
    api/        — API calls
    lib/        — helpers
    index.ts    — public API (only export from here!)
```

### Import rule
```
// ALLOWED — page imports from feature
import { AddToCart } from '@/features/add-to-cart';

// FORBIDDEN — feature imports from page (goes up the hierarchy)
import { ProductPage } from '@/pages/product'; // ❌
```

> [!warning]
> The most common violation is circular imports between features. FSD solves this by making features unaware of each other — they communicate via entities or the page layer.

> [!tip] Interview Answer Template
> "Feature-Sliced Design organises a frontend codebase into six strict layers: app, pages, widgets, features, entities, and shared. Each layer can only import from layers below it, which prevents spaghetti dependencies. It scales well for large teams because each feature slice is self-contained with its own UI, state, API, and public interface."

---

## 5. Design Patterns — Observer, Singleton, Factory
**Difficulty:** 🔴 Hard

### Observer Pattern
Defines a one-to-many dependency so that when one object changes state, all dependents are notified automatically.

```js
class EventEmitter {
  #listeners = new Map();

  on(event, fn) {
    if (!this.#listeners.has(event)) this.#listeners.set(event, []);
    this.#listeners.get(event).push(fn);
  }

  emit(event, data) {
    this.#listeners.get(event)?.forEach(fn => fn(data));
  }

  off(event, fn) {
    const list = this.#listeners.get(event) ?? [];
    this.#listeners.set(event, list.filter(l => l !== fn));
  }
}

// Usage
const bus = new EventEmitter();
bus.on('userLoggedIn', user => console.log('Welcome', user.name));
bus.emit('userLoggedIn', { name: 'Alice' });
```

**Frontend relevance:** DOM `addEventListener`, RxJS Observables, Redux store subscriptions, React Context.

### Singleton Pattern
Ensures a class has only one instance and provides a global access point.

```js
class Store {
  static #instance = null;

  constructor() {
    if (Store.#instance) return Store.#instance;
    this.state = {};
    Store.#instance = this;
  }

  static getInstance() {
    if (!Store.#instance) new Store();
    return Store.#instance;
  }
}

const a = Store.getInstance();
const b = Store.getInstance();
console.log(a === b); // true
```

**Frontend relevance:** Redux store, router instance, analytics service, logger.

### Factory Pattern
Creates objects without specifying the exact class. The factory decides which concrete class to instantiate.

```js
class ButtonFactory {
  static create(type, props) {
    switch (type) {
      case 'primary':   return new PrimaryButton(props);
      case 'danger':    return new DangerButton(props);
      case 'ghost':     return new GhostButton(props);
      default: throw new Error(`Unknown button type: ${type}`);
    }
  }
}

const btn = ButtonFactory.create('primary', { label: 'Submit' });
```

**Frontend relevance:** Component factories, API client factories, test fixture builders.

> [!tip] Interview Answer Template
> "Observer decouples producers from consumers — the subject notifies subscribers without knowing who they are; this is how DOM events and Redux subscriptions work. Singleton guarantees a single global instance, useful for a shared store or logger. Factory centralises object creation logic so consumers don't need to know which class to instantiate, which is great for creating components or API adapters based on configuration."

---

## 6. Atomic Design
**Difficulty:** 🟡 Medium
**Reference:** https://dev.to/m_midas/atomic-design-and-its-relevance-in-frontend-in-2025-32e9

### The five levels

| Level | Description | Example |
|---|---|---|
| **Atoms** | Smallest UI elements, no further subdivision | Button, Input, Label, Icon |
| **Molecules** | Simple groups of atoms working together | SearchBar (Input + Button) |
| **Organisms** | Complex UI sections made of molecules/atoms | Header (Logo + Nav + SearchBar) |
| **Templates** | Page layouts with placeholder content | ProductPageLayout |
| **Pages** | Templates filled with real content | ProductPage with live data |

### Directory structure
```
src/
  components/
    atoms/      Button, Input, Badge
    molecules/  FormField, CardPreview
    organisms/  Header, ProductCard, CheckoutForm
    templates/  MainLayout, AuthLayout
```

### When to use it
- Works well for design systems and component libraries.
- In 2025, many teams use it loosely — atoms/molecules/organisms are kept; templates/pages map to routing layers.

> [!tip] Interview Answer Template
> "Atomic Design breaks UI into five levels: atoms are the smallest indivisible components, molecules combine atoms, organisms combine molecules into distinct sections, templates define layout structure, and pages fill templates with data. I use it primarily to organise a component library — atoms and molecules stay presentational and stateless, while organisms and above can connect to state."

---

## 7. Modular Architecture
**Difficulty:** 🟡 Medium

### What it is
Organising code into self-contained, independently developable **modules** with explicit public APIs. A module owns its own logic, styles, and tests.

### Key characteristics
- **High cohesion** — related code lives together.
- **Low coupling** — modules communicate through defined interfaces, not by reaching into each other's internals.
- **Explicit public API** — each module has an `index.ts` that controls what is exported.

### Example structure
```
src/
  modules/
    auth/
      components/   LoginForm, AuthGuard
      hooks/        useAuth, useSession
      store/        authSlice
      api/          authApi
      index.ts      // ← only export what consumers need
    cart/
      ...
```

### Enforcing boundaries
Use ESLint with `eslint-plugin-import` or `eslint-plugin-boundaries` to prevent deep imports:
```js
// FORBIDDEN
import { tokenUtils } from '../auth/store/tokenUtils'; // ❌ internal

// ALLOWED
import { useAuth } from '../auth'; // ✅ public API
```

> [!tip] Interview Answer Template
> "Modular architecture groups related code by feature domain into self-contained units with a single public interface. The benefits are better code ownership, easier refactoring, and preventing accidental coupling. I enforce module boundaries with ESLint import rules and by having an index.ts as the only export surface."

---

## 8. Architecture Antipatterns — Big Ball of Mud
**Difficulty:** 🟡 Medium

### Big Ball of Mud
A system with no discernible architecture — a haphazardly structured, sprawling, sloppy mass of code. It is the most common software architecture in the wild.

**Symptoms:**
- No clear directory structure or naming convention.
- Components import directly from deep paths inside other modules.
- Global mutable state shared everywhere.
- Business logic mixed with UI rendering.
- Impossible to add a feature without breaking another.

**How it happens:**
- Short-term deadlines suppress refactoring.
- No upfront architectural decision.
- Developer turnover with no documentation.

### Other common frontend antipatterns

| Antipattern | Description |
|---|---|
| **God Component** | A single React component with 1000+ lines handling state, API calls, and rendering |
| **Prop Drilling** | Passing props 5+ levels deep instead of using context or state management |
| **Spaghetti Imports** | Circular or deeply nested cross-module imports |
| **Premature Optimisation** | Adding memoisation/virtualisation before measuring a real performance problem |
| **Shotgun Surgery** | One logical change requires edits across 20 files |

> [!tip] Interview Answer Template
> "A Big Ball of Mud is the worst architecture antipattern — it means there is no architecture at all. Code grows organically without structure, making every change dangerous. I prevent it by enforcing a consistent architectural pattern from the start (FSD, modular, or atomic), using linting rules to enforce import boundaries, conducting regular code reviews focused on structure, and refactoring incrementally rather than doing a big rewrite."

---

## 9. MVC vs MVVM
**Difficulty:** 🔴 Hard

### MVC (Model-View-Controller)

```
User Action
    ↓
Controller  ←→  Model (data, business logic)
    ↓
  View (renders UI)
```

- **Model** — data and business logic.
- **View** — UI representation; reads from Model.
- **Controller** — handles user input, updates Model, selects View.

**Frontend example:** Traditional server-rendered apps (Rails, Django templates), Angular (loosely).

### MVVM (Model-View-ViewModel)

```
View ←→ ViewModel (two-way data binding) ←→ Model
```

- **Model** — data layer.
- **ViewModel** — exposes data streams and commands; no direct DOM reference.
- **View** — binds to ViewModel properties automatically (two-way binding).

**Frontend example:** Angular (with `[(ngModel)]`), Vue, Knockout.js.

### React's pattern
React doesn't strictly fit MVC or MVVM. It is closest to **MV*** or a **component architecture**:
- Components act as both View and ViewModel.
- State management (Redux/Zustand) acts as the Model.

### Comparison table

| | MVC | MVVM |
|---|---|---|
| Data flow | Unidirectional (mostly) | Two-way binding |
| Testability | Controller is testable | ViewModel is easily unit-tested |
| Complexity | Simple | Higher setup cost |
| Best for | Server-rendered apps | Data-heavy forms, desktop-like UIs |

> [!tip] Interview Answer Template
> "MVC splits an application into Model (data), View (UI), and Controller (input handler). MVVM replaces the Controller with a ViewModel that binds to the View via two-way data binding, so the ViewModel never directly manipulates the DOM. React doesn't fit neatly into either — components combine View and ViewModel concerns, and the store acts as the Model. The practical difference is that MVVM shines with complex forms and bidirectional data flows."

---

## Functional Programming

---

## 10. Pure Functions
**Difficulty:** 🟡 Medium

### Definition
A function is **pure** if:
1. Given the same inputs, it always returns the same output.
2. It has no side effects (no I/O, no mutation of external state).

```js
// PURE
const add = (a, b) => a + b;
const double = (arr) => arr.map(x => x * 2); // returns a new array

// IMPURE — depends on external state, mutates array
let multiplier = 3;
const scale = (x) => x * multiplier; // output varies with multiplier
const push = (arr, item) => { arr.push(item); return arr; }; // mutation
```

### Why pure functions matter
- **Testable** — no mocks or setup needed, just call with inputs and check output.
- **Memoizable** — same input always gives same output, so results can be cached.
- **Parallelizable** — no shared state means no race conditions.
- **Predictable** — easier to reason about in code reviews.

> [!tip] Interview Answer Template
> "A pure function has two properties: determinism (same input always produces same output) and no side effects (it doesn't mutate anything outside its scope). Pure functions are the backbone of functional programming — they are trivially testable, can be safely memoized with useMemo or React.memo, and make data flow predictable. In React, the render function should be pure: same props → same output."

---

## 11. Immutability
**Difficulty:** 🟡 Medium

### What it means
Once created, a data structure is never changed. Instead, operations return new structures with the changes applied.

```js
// MUTABLE (bad)
const user = { name: 'Alice', age: 30 };
user.age = 31; // mutates original

// IMMUTABLE
const updatedUser = { ...user, age: 31 }; // new object

// Arrays
const nums = [1, 2, 3];
const newNums = [...nums, 4];  // new array
const filtered = nums.filter(n => n !== 2); // new array
```

### In state management
Redux requires immutable state updates. Immer (used inside Redux Toolkit) provides a "mutable-looking" API that produces immutable updates under the hood:

```js
// Redux Toolkit (uses Immer)
reducers: {
  increment(state) {
    state.count += 1; // looks mutable, but Immer creates a new object
  }
}
```

### Why it matters
- Change detection is O(1) reference comparison (`===`) instead of deep equality.
- React's reconciliation and `React.memo` rely on reference equality.
- Enables time-travel debugging (every state is a snapshot).

> [!tip] Interview Answer Template
> "Immutability means data is never changed after creation — you create a new object instead. In React and Redux this is crucial because change detection uses reference equality: if the reference hasn't changed, React skips re-rendering. I use object/array spread, Array methods that return new arrays (map, filter, reduce), and Redux Toolkit with Immer for complex nested updates."

---

## 12. First-Class Functions
**Difficulty:** 🔴 Hard

### Definition
Functions are **first-class citizens** when they can be:
- Assigned to variables.
- Passed as arguments.
- Returned from other functions.
- Stored in data structures.

```js
// Assigned to variable
const greet = (name) => `Hello, ${name}`;

// Passed as argument (higher-order function)
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);

// Returned from function (higher-order function)
const makeMultiplier = (factor) => (n) => n * factor;
const triple = makeMultiplier(3);
console.log(triple(5)); // 15

// Stored in object
const handlers = {
  onClick: () => console.log('clicked'),
  onChange: (e) => console.log(e.target.value),
};
```

### Higher-order functions
Functions that take or return other functions. Key built-ins: `map`, `filter`, `reduce`, `forEach`, `sort`.

```js
// Custom HOF
const withLogging = (fn) => (...args) => {
  console.log('Calling with', args);
  const result = fn(...args);
  console.log('Result:', result);
  return result;
};

const loggedAdd = withLogging((a, b) => a + b);
loggedAdd(2, 3); // logs inputs and result
```

> [!tip] Interview Answer Template
> "First-class functions mean JavaScript treats functions as values — they can be assigned to variables, passed as arguments, and returned from other functions. This enables higher-order functions like map, filter, and reduce, which are fundamental to declarative programming. In React, this is how we pass event handlers as props, use hooks like useCallback, and build HOCs (Higher-Order Components)."

---

## 13. Currying
**Difficulty:** 🟡 Medium
**Reference:** https://javascript.info/currying-partials

### Definition
Currying transforms a function with multiple arguments into a sequence of functions each taking one argument: `f(a, b, c)` → `f(a)(b)(c)`.

```js
// Non-curried
const add = (a, b) => a + b;
add(2, 3); // 5

// Curried
const curriedAdd = (a) => (b) => a + b;
curriedAdd(2)(3); // 5

// Practical use — partial application
const add5 = curriedAdd(5);
[1, 2, 3].map(add5); // [6, 7, 8]
```

### Generic curry implementation
```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn(...args);
    }
    return (...moreArgs) => curried(...args, ...moreArgs);
  };
}

const sum = curry((a, b, c) => a + b + c);
sum(1)(2)(3); // 6
sum(1, 2)(3); // 6
sum(1)(2, 3); // 6
```

### Real-world use cases
```js
// API call builder
const fetchFrom = (baseUrl) => (endpoint) => (id) =>
  fetch(`${baseUrl}${endpoint}/${id}`).then(r => r.json());

const fetchUser = fetchFrom('https://api.example.com')('/users');
fetchUser(42); // GET /users/42
```

> [!tip] Interview Answer Template
> "Currying converts a multi-argument function into a chain of single-argument functions. The main benefit is partial application — you fix some arguments early and get a specialised function you can reuse. For example, I can create an addTax(rate) function and then apply it across an array of prices with map. Lodash's _.curry utility makes any function curriable automatically."

---

## 14. Function Composition
**Difficulty:** 🟢 Easy

### Definition
Combining two or more functions so the output of one becomes the input of the next: `compose(f, g)(x)` = `f(g(x))`.

```js
// Manual composition (right to left, like math)
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);

// Pipe (left to right — more readable)
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// Example
const trim    = (s) => s.trim();
const toLower = (s) => s.toLowerCase();
const split   = (s) => s.split(' ');

const processInput = pipe(trim, toLower, split);
processInput('  Hello World  '); // ['hello', 'world']
```

### In React
```js
// HOC composition
const enhance = compose(
  withAuth,
  withLogging,
  withErrorBoundary
);
const EnhancedPage = enhance(MyPage);
```

> [!tip] Interview Answer Template
> "Function composition chains functions so data flows through each one in sequence. pipe goes left-to-right (more readable), compose goes right-to-left (mathematical convention). This is how Redux middleware works, how HOCs are combined, and how complex data transformations are built from simple, testable units."

---

## Algorithms

---

## 15. Big O Notation
**Difficulty:** 🔴 Hard

### What it measures
Big O notation describes how an algorithm's **time or space requirements grow** relative to input size `n` as `n → ∞`. It expresses the **worst-case upper bound**.

### Common complexities (best → worst)

| Notation | Name | Example |
|---|---|---|
| O(1) | Constant | Array index lookup, hash map get |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Single loop through array |
| O(n log n) | Linearithmic | Merge sort, quicksort (avg) |
| O(n²) | Quadratic | Nested loops, bubble sort |
| O(2ⁿ) | Exponential | Recursive Fibonacci (naive) |
| O(n!) | Factorial | Permutations |

### Examples
```js
// O(1)
const getFirst = (arr) => arr[0];

// O(n)
const findMax = (arr) => {
  let max = -Infinity;
  for (const n of arr) if (n > max) max = n; // one loop
  return max;
};

// O(n²) — nested loops
const hasDuplicate = (arr) => {
  for (let i = 0; i < arr.length; i++)
    for (let j = i + 1; j < arr.length; j++)
      if (arr[i] === arr[j]) return true;
  return false;
};

// O(n) alternative with a Set
const hasDuplicateFast = (arr) => new Set(arr).size !== arr.length;
```

### Space complexity
The same notation applies to memory. Recursive functions add O(n) stack frames:
```js
// O(n) space — n frames on the call stack
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}
```

> [!tip] Interview Answer Template
> "Big O notation describes the worst-case growth rate of time or space as input grows. I use it to compare algorithms and spot bottlenecks: O(1) is ideal, O(log n) is great, O(n) is acceptable for most frontend use cases, and O(n²) should be avoided for large datasets. In practice I watch for nested loops over large arrays and unnecessary re-renders."

---

## 16. Big O Complexity for Common Algorithms
**Difficulty:** 🟡 Medium

### Sorting algorithms

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |

JavaScript's `Array.prototype.sort` is O(n log n) (TimSort).

### Search algorithms

| Algorithm | Time | Requirement |
|---|---|---|
| Linear Search | O(n) | Unsorted array |
| Binary Search | O(log n) | Sorted array |
| Hash Map lookup | O(1) avg | Hash table |

### Data structure operations

| Structure | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Hash Map | O(1) | O(1) | O(1) | O(1) |
| Binary Search Tree | O(log n) | O(log n) | O(log n) | O(log n) |

> [!tip] Interview Answer Template
> "For sorting, merge sort and quicksort are O(n log n) average and are what JavaScript's native sort uses under the hood. For search, linear scan is O(n) but binary search on a sorted array is O(log n). Hash maps give O(1) average for insert/lookup/delete, which is why converting an array to a Set or Map before repeated lookups is a common optimisation pattern."

---

## 17. Data Structures
**Difficulty:** 🔴 Hard

### Array
```js
const arr = [1, 2, 3];
arr[0];           // O(1) access
arr.push(4);      // O(1) amortized
arr.unshift(0);   // O(n) — shifts all elements
arr.splice(1, 1); // O(n) — shifts elements
```

### Linked List
```js
class Node { constructor(val) { this.val = val; this.next = null; } }
class LinkedList {
  constructor() { this.head = null; }
  prepend(val) {
    const node = new Node(val);
    node.next = this.head;
    this.head = node; // O(1)
  }
}
```
Use when: frequent insertions/deletions at the front or middle; no random access needed.

### Stack (LIFO)
```js
class Stack {
  #data = [];
  push(val)  { this.#data.push(val); }    // O(1)
  pop()      { return this.#data.pop(); } // O(1)
  peek()     { return this.#data.at(-1); }
}
```
Use when: call stack, undo/redo, expression parsing, DFS.

### Queue (FIFO)
```js
class Queue {
  #data = [];
  enqueue(val) { this.#data.push(val); }    // O(1)
  dequeue()    { return this.#data.shift(); } // O(n) — use linked list for O(1)
}
```
Use when: BFS traversal, task scheduling, event queues.

### Hash Map
```js
const map = new Map();
map.set('key', 'value'); // O(1)
map.get('key');          // O(1)
map.has('key');          // O(1)
map.delete('key');       // O(1)
```
Use when: fast lookup by key, counting frequencies, caching.

### Tree (Binary Search Tree)
```js
class BSTNode {
  constructor(val) { this.val = val; this.left = null; this.right = null; }
}
// BST property: left.val < node.val < right.val
// search: O(log n) for balanced tree, O(n) worst case
```
Use when: hierarchical data (DOM tree, file system), sorted data with fast search.

### Graph
```js
// Adjacency list representation
const graph = {
  A: ['B', 'C'],
  B: ['A', 'D'],
  C: ['A'],
  D: ['B'],
};
// BFS: use a Queue; DFS: use a Stack or recursion
```
Use when: social networks, routing, dependency resolution (module bundlers).

> [!tip] Interview Answer Template
> "The key data structures I use in frontend work are arrays (ordered collections with O(1) random access), hash maps/Sets (O(1) lookup — great for deduplication and frequency counting), stacks (call stack, undo history), and queues (BFS, event processing). Trees appear in the DOM and virtual DOM. For algorithm interviews I focus on knowing when to trade space for time by converting an O(n²) nested-loop solution to O(n) using a hash map."
