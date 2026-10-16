> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Принципы и паттерны кода]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Functional Programming — Interview Prep

> [!important]
> FP questions test your ability to write clean, predictable, testable code. These come up especially for Node.js/TypeScript roles and any company with a strong engineering culture.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Pure Functions]] | 🔴 High priority |
| 2 | [[#Immutability]] | 🔴 High priority |
| 3 | [[#Higher-Order Functions]] | 🔴 High priority |
| 4 | [[#Currying vs Partial Application]] | 🟡 Medium |
| 5 | [[#Function Composition]] | 🔴 High priority |
| 6 | [[#Monads]] | 🟡 Medium |
| 7 | [[#Side Effects Management]] | 🟡 Medium |
| 8 | [[#Referential Transparency]] | 🟡 Medium |

---

## Pure Functions
🔴 High priority

**The question:** What is a pure function and why does it matter?

A **pure function** is a function that:
1. Given the same inputs, always returns the same output (**deterministic**)
2. Has no **side effects** — it doesn't modify any state outside its own scope

```typescript
// Pure function
function add(a: number, b: number): number {
  return a + b;
}

// Impure — depends on external state
let rate = 0.1;
function calculateTax(amount: number): number {
  return amount * rate; // depends on external 'rate' variable
}

// Impure — modifies external state
function addItem(cart: string[], item: string): void {
  cart.push(item); // mutates the argument
}

// Pure version — returns new array
function addItem(cart: string[], item: string): string[] {
  return [...cart, item];
}
```

**Why it matters:**
- **Testability** — pure functions require no mocks, no setup, no teardown. Test input → output.
- **Predictability** — behavior is fully determined by inputs alone
- **Parallelism** — pure functions have no shared state, safe to run in parallel
- **Memoization** — safe to cache results since the same input always gives the same output
- **Easier debugging** — the function is a black box: if the output is wrong, the problem is in the inputs or the function itself, nowhere else

> [!tip]
> In interviews, frame pure functions as "the foundation of testable code." Every function you make pure is a function you can unit test without any infrastructure.

---

## Immutability
🔴 High priority

**The question:** What is immutability and why does it matter?

**Immutability** means that once a data structure is created, it cannot be changed. Instead of modifying existing data, you create new data with the desired changes.

```typescript
// Mutable approach (problematic)
const user = { name: 'Ilia', role: 'user' };
user.role = 'admin'; // mutation

// Immutable approach
const user = { name: 'Ilia', role: 'user' };
const adminUser = { ...user, role: 'admin' }; // new object

// Array mutations vs immutable alternatives
const arr = [1, 2, 3];
arr.push(4);                     // mutates — AVOID
const newArr = [...arr, 4];      // creates new array — PREFER

arr.splice(1, 1);                // mutates
const filtered = arr.filter((_, i) => i !== 1); // creates new

// TypeScript enforcement
const config = Object.freeze({
  apiUrl: 'https://api.example.com',
  timeout: 5000,
});

// Deep immutability with types
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};
```

**Why it matters:**
- **Predictability** — data doesn't change unexpectedly when passed to a function
- **Easier reasoning** — you always know the value of a variable is what it was when assigned
- **No shared state bugs** — functions that receive immutable data cannot affect each other
- **Change detection** — frameworks like React rely on immutability for efficient re-renders (reference equality checks)
- **Concurrency safety** — immutable data is safe to share across threads/workers

**Trade-off:** Creating new objects instead of mutating has a performance cost. For performance-critical scenarios, use structural sharing (libraries like Immer or Immutable.js).

> [!tip]
> Immer is worth mentioning: it allows you to write "mutating" code in a draft that's actually producing an immutable result, giving you the ergonomics of mutation with the safety of immutability.

---

## Higher-Order Functions
🔴 High priority

**The question:** What are higher-order functions? Explain map, filter, and reduce.

A **higher-order function** (HOF) is a function that:
- Takes one or more functions as arguments, **and/or**
- Returns a function as its result

```typescript
// Takes a function as argument
function applyTwice<T>(fn: (x: T) => T, value: T): T {
  return fn(fn(value));
}
applyTwice(x => x * 2, 3); // 12

// Returns a function
function multiplier(factor: number) {
  return (n: number) => n * factor;
}
const double = multiplier(2);
const triple = multiplier(3);
double(5); // 10
```

### map
Transforms each element of an array, returning a new array of the same length.
```typescript
const prices = [10, 20, 30];
const withTax = prices.map(price => price * 1.2); // [12, 24, 36]

// Type: (arr: T[], fn: (item: T) => U) => U[]
```

### filter
Returns a new array containing only elements that pass the predicate.
```typescript
const users = [
  { name: 'Alice', active: true },
  { name: 'Bob', active: false },
];
const activeUsers = users.filter(u => u.active); // [{ name: 'Alice', active: true }]
```

### reduce
Accumulates array elements into a single value by applying a function cumulatively.
```typescript
const orders = [{ amount: 100 }, { amount: 200 }, { amount: 50 }];
const total = orders.reduce((sum, order) => sum + order.amount, 0); // 350

// Building an object from an array
const byId = users.reduce((acc, user) => {
  acc[user.id] = user;
  return acc;
}, {} as Record<string, User>);
```

**Chaining:**
```typescript
const result = [1, 2, 3, 4, 5, 6]
  .filter(n => n % 2 === 0)    // [2, 4, 6]
  .map(n => n * n)              // [4, 16, 36]
  .reduce((sum, n) => sum + n, 0); // 56
```

> [!tip]
> A common interview question: "implement map using reduce." Answer: `arr.reduce((acc, item) => [...acc, fn(item)], [])`. Shows you understand how reduce is the most primitive and powerful of the three.

---

## Currying vs Partial Application
🟡 Medium

**The question:** What is the difference between currying and partial application?

### Currying
Transforms a function that takes multiple arguments into a sequence of functions, each taking a single argument.

```typescript
// Normal function
function add(a: number, b: number, c: number): number {
  return a + b + c;
}

// Curried version
function curriedAdd(a: number) {
  return function(b: number) {
    return function(c: number) {
      return a + b + c;
    };
  };
}

curriedAdd(1)(2)(3); // 6

// Arrow function shorthand
const curriedAdd = (a: number) => (b: number) => (c: number) => a + b + c;

// Utility (lodash/fp, ramda)
import { curry } from 'ramda';
const add = curry((a: number, b: number, c: number) => a + b + c);
add(1)(2)(3); // 6
add(1, 2)(3); // 6 — partial application automatically
```

### Partial Application
Fixing a number of arguments to a function, producing another function with fewer arguments. Unlike currying, you can fix more than one argument at once.

```typescript
function multiply(a: number, b: number): number {
  return a * b;
}

// Partial application using bind
const double = multiply.bind(null, 2);
double(5);  // 10
double(10); // 20

// Manual partial application
function partial<T extends any[], R>(
  fn: (...args: T) => R,
  ...presetArgs: Partial<T>
) {
  return (...laterArgs: any[]) => fn(...presetArgs as T, ...laterArgs);
}

const multiplyBy3 = partial(multiply, 3);
multiplyBy3(7); // 21
```

**Key difference:**
- **Currying** always produces unary (single-argument) functions, one per original argument
- **Partial application** can fix any number of arguments in one step, doesn't require unary functions

**Practical use:** Both enable creating specialized functions from general ones. Common in functional pipelines and event handlers.

```typescript
// Practical example: creating reusable validators
const isLongerThan = (minLength: number) => (str: string) => str.length > minLength;
const isValidPassword = isLongerThan(8);
const isValidUsername = isLongerThan(3);
```

---

## Function Composition
🔴 High priority

**The question:** What is function composition and how do you implement it?

**Function composition** is combining two or more functions so that the output of one becomes the input of the next. It's the functional alternative to chains of method calls or nested function calls.

```typescript
// Without composition (nested calls — hard to read)
const result = trim(toLowerCase(removeSpecialChars(userInput)));

// With compose (right to left — mathematical convention)
const sanitize = compose(trim, toLowerCase, removeSpecialChars);
const result = sanitize(userInput);

// With pipe (left to right — more readable in practice)
const sanitize = pipe(removeSpecialChars, toLowerCase, trim);
const result = sanitize(userInput);
```

**Implementing compose and pipe:**
```typescript
// compose: applies functions right to left
function compose<T>(...fns: Array<(x: T) => T>) {
  return (value: T): T => fns.reduceRight((acc, fn) => fn(acc), value);
}

// pipe: applies functions left to right
function pipe<T>(...fns: Array<(x: T) => T>) {
  return (value: T): T => fns.reduce((acc, fn) => fn(acc), value);
}

// Usage
const processUser = pipe(
  (user: User) => ({ ...user, name: user.name.trim() }),
  (user: User) => ({ ...user, email: user.email.toLowerCase() }),
  (user: User) => ({ ...user, createdAt: new Date() }),
);

const newUser = processUser(rawUser);
```

**Requirements for composability:**
- Functions must be unary (take one argument) — this is why currying and partial application matter
- Output type of each function must match input type of the next

**Real-world examples:**
- Express/Koa middleware chains are essentially function composition
- RxJS operators (`pipe(map(...), filter(...), debounceTime(...))`)
- Redux middleware

> [!tip]
> Mention that `Array.prototype.reduce` is itself a form of function composition — it reduces a list of transformations into a single accumulated result.

---

## Monads
🟡 Medium

**The question:** Can you explain what a Monad is in simple terms?

A **Monad** is a design pattern for handling computations in a chainable, composable way — especially useful for managing context (like optionality, errors, async operations) without breaking the flow of your code.

Think of a Monad as a **box** that:
1. Wraps a value: `box(value)`
2. Can transform its value: `box.map(fn)` — applies fn, keeps it in the box
3. Can chain computations that themselves return boxes: `box.flatMap(fn)` — avoids nested boxes

**Monad laws (simplified):**
1. **Left identity** — wrapping then chaining is the same as applying directly
2. **Right identity** — chaining with wrap is a no-op
3. **Associativity** — chaining order doesn't matter for the result

**Examples you use every day:**

**Promise (async Monad):**
```typescript
// Monad-like chaining
Promise.resolve(5)
  .then(x => x * 2)          // map
  .then(x => Promise.resolve(x + 1)) // flatMap (flattens nested Promise)
  .then(console.log); // 11
```

**Optional/Maybe Monad:**
```typescript
class Maybe<T> {
  constructor(private value: T | null) {}

  static of<T>(value: T | null): Maybe<T> { return new Maybe(value); }

  map<U>(fn: (value: T) => U): Maybe<U> {
    if (this.value === null) return new Maybe<U>(null);
    return new Maybe(fn(this.value));
  }

  flatMap<U>(fn: (value: T) => Maybe<U>): Maybe<U> {
    if (this.value === null) return new Maybe<U>(null);
    return fn(this.value);
  }

  getOrElse(defaultValue: T): T {
    return this.value !== null ? this.value : defaultValue;
  }
}

// Avoids null checks scattered throughout code
const username = Maybe.of(getUser(id))
  .flatMap(user => Maybe.of(user.profile))
  .map(profile => profile.username)
  .getOrElse('Anonymous');
```

**Result/Either Monad (for error handling):**
```typescript
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

// Chain operations that might fail, without try/catch everywhere
const result = parseJSON(input)
  .flatMap(validateSchema)
  .flatMap(saveToDatabase);
```

> [!tip]
> In a JavaScript interview, you don't need to get into category theory. Frame it as: "A pattern for chainable operations where each step handles its own context — null, error, or async — without the caller needing to check at each step."

---

## Side Effects Management
🟡 Medium

**The question:** What are side effects and how do you manage them in FP?

A **side effect** is any interaction with the outside world or any state change observable outside a function:
- Logging to console/file
- Network requests (HTTP, DB)
- Reading/writing files
- Modifying global state or shared mutable state
- Throwing exceptions
- Generating random numbers / using current time

**The FP approach to side effects:**

**1. Isolate side effects — push them to the edges of the application:**
```typescript
// Bad: side effects mixed with business logic
function processOrder(order: Order) {
  const tax = order.amount * 0.1;  // pure
  console.log('processing order'); // side effect in the middle
  const total = order.amount + tax; // pure
  return saveOrder({ ...order, total }); // side effect
}

// Better: separate pure core from effectful shell
function calculateOrderTotal(order: Order): Order {
  return { ...order, total: order.amount * 1.1 }; // pure
}

// Effects happen at the boundary
async function handleOrder(order: Order): Promise<void> {
  const processed = calculateOrderTotal(order); // pure function
  await db.save(processed);                     // effect at the edge
  logger.info('Order processed', processed.id); // effect at the edge
}
```

**2. Dependency injection for effects:**
```typescript
// Instead of direct I/O, inject the effect as a dependency
function processUser(
  user: User,
  saveUser: (u: User) => Promise<void>,  // injected effect
  notify: (msg: string) => void           // injected effect
): async () => Promise<void> {
  return async () => {
    const updated = { ...user, processedAt: new Date() };
    await saveUser(updated);
    notify(`User ${user.id} processed`);
  };
}
```

**3. Effect types (advanced):**
Functional languages like Haskell use the IO monad to make effects explicit in the type system. In TypeScript, you can represent this with Result/Task types that defer execution.

**Practical rule:** Keep pure functions pure, do all I/O at the top level (the "functional core, imperative shell" pattern by Gary Bernhardt).

---

## Referential Transparency
🟡 Medium

**The question:** What is referential transparency?

**Referential transparency** means an expression can be replaced with its value without changing the program's behavior.

If `add(2, 3)` is referentially transparent, you can replace every occurrence of `add(2, 3)` in your program with `5` and the program behaves identically.

```typescript
// Referentially transparent
const result = add(2, 3); // Can always be replaced with 5

// NOT referentially transparent
let count = 0;
function increment() {
  return ++count; // First call = 1, second call = 2
}
// Cannot replace increment() with a single value — it changes each time

// NOT referentially transparent — depends on time
function getCurrentYear() {
  return new Date().getFullYear(); // Returns different values over time
}

// Making it referentially transparent by injecting the dependency
function getAgeInYears(birthYear: number, currentYear: number): number {
  return currentYear - birthYear; // Now pure and referentially transparent
}
```

**Why it matters:**
- **Equational reasoning** — you can reason about your code mathematically
- **Safe refactoring** — extracting an expression to a variable never changes behavior
- **Memoization** — safe to cache the result of a referentially transparent call
- **Concurrency** — parallel execution is safe when there are no hidden dependencies

**Relationship to pure functions:** A pure function always produces referentially transparent call expressions. If a function is pure, all its calls are referentially transparent.

> [!tip]
> Referential transparency is the theoretical foundation of why pure functions are testable and composable. When asked about it, connect it immediately to testing: "If an expression is referentially transparent, I can replace the function call with its return value in my test — that's what mocking is conceptually doing."
