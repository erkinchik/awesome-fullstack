> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 JavaScript]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# JavaScript — Backend Node.js Interview Prep

> **32 questions** | Core JS fundamentals for backend/Node.js roles
> Tags: #interview #javascript #nodejs #backend

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#1. var vs let vs const\|var vs let vs const — hoisting, scope, TDZ]] | 🟢 Easy |
| 2 | [[#2. Closures\|Closures — what they are, how they work, use cases]] | 🟡 Medium |
| 3 | [[#3. Prototype Chain and Prototypal Inheritance\|Prototype chain and prototypal inheritance]] | 🟡 Medium |
| 4 | [[#4. `this` Keyword\|`this` keyword — contexts, call/apply/bind]] | 🔴 High priority |
| 5 | [[#5. Arrow Functions vs Regular Functions\|Arrow functions vs regular functions]] | 🟡 Medium |
| 6 | [[#6. Spread Operator and Rest Parameters\|Spread operator and rest parameters]] | 🟢 Easy |
| 7 | [[#7. Destructuring\|Destructuring — objects and arrays]] | 🟢 Easy |
| 8 | [[#8. ES6+ Features Overview\|ES6+ features overview]] | 🟡 Medium |
| 9 | [[#9. Generators and Iterators\|Generators and iterators]] | 🔴 High priority |
| 10 | [[#10. Proxy and Reflect]] | 🔴 High priority |
| 11 | [[#11. WeakRef and FinalizationRegistry]] | 🔴 High priority |
| 12 | [[#12. typeof vs instanceof]] | 🟢 Easy |
| 13 | [[#13. == vs === (Type Coercion)\|== vs === (type coercion)]] | 🟢 Easy |
| 14 | [[#14. null vs undefined vs NaN]] | 🟢 Easy |
| 15 | [[#15. Object Methods\|Object methods]] | 🟡 Medium |
| 16 | [[#16. Array Methods\|Array methods]] | 🟡 Medium |
| 17 | [[#17. Immutability Patterns\|Immutability patterns]] | 🟡 Medium |
| 18 | [[#18. Pure Functions\|Pure functions]] | 🟢 Easy |
| 19 | [[#19. Higher-Order Functions\|Higher-order functions]] | 🟢 Easy |
| 20 | [[#20. Currying and Partial Application\|Currying and partial application]] | 🟡 Medium |
| 21 | [[#21. Memoization]] | 🟡 Medium |
| 22 | [[#22. Error Types in JavaScript\|Error types in JavaScript]] | 🟡 Medium |
| 23 | [[#23. Garbage Collection\|Garbage collection — mark and sweep]] | 🔴 High priority |
| 24 | [[#24. Memory Leaks\|Memory leaks — identify and fix]] | 🔴 High priority |
| 25 | [[#25. Template Literals and Tagged Templates\|Template literals and tagged templates]] | 🟢 Easy |
| 26 | [[#26. Optional Chaining and Nullish Coalescing\|Optional chaining and nullish coalescing]] | 🟢 Easy |
| 27 | [[#27. Modules\|Modules — import/export, dynamic import]] | 🟡 Medium |
| 28 | [[#28. JSON.stringify / JSON.parse Edge Cases]] | 🟡 Medium |
| 29 | [[#29. Regular Expressions Basics\|Regular expressions basics]] | 🟡 Medium |
| 30 | [[#30. Date Handling Pitfalls\|Date handling pitfalls]] | 🟡 Medium |
| 31 | [[#31. Money & Floating-Point Precision\|Money & floating-point precision]] | 🔴 High priority |
| 32 | [[#32. Array → Map/Set for O(1) Lookups\|Array → Map/Set for O(1) lookups]] | 🔴 High priority |

---

## 1. var vs let vs const

🟢 Easy

### Question
What is the difference between `var`, `let`, and `const`? Explain hoisting, scope, and the temporal dead zone (TDZ).

### Answer

**Scope:**
- `var` is **function-scoped** (or globally scoped if declared outside a function). It leaks out of blocks like `if`, `for`, etc.
- `let` and `const` are **block-scoped** — they exist only within the nearest `{}`.

**Hoisting:**
- All three declarations are hoisted (moved to the top of their scope at compile time).
- `var` is hoisted **and initialized to `undefined`** — you can reference it before declaration without an error.
- `let` and `const` are hoisted but **not initialized** — accessing them before the declaration throws a `ReferenceError`. This window between the start of the block and the declaration is called the **Temporal Dead Zone (TDZ)**.

**Reassignment / re-declaration:**
- `var`: can be re-declared and reassigned.
- `let`: cannot be re-declared in the same scope, but can be reassigned.
- `const`: cannot be re-declared or reassigned. However, if the value is an object or array, its **contents are still mutable**.

```js
// --- Scope ---
function demo() {
  if (true) {
    var x = 1;   // function-scoped → visible outside the block
    let y = 2;   // block-scoped  → NOT visible outside
    const z = 3; // block-scoped  → NOT visible outside
  }
  console.log(x); // 1
  console.log(y); // ReferenceError
}

// --- Hoisting with var ---
console.log(a); // undefined  (hoisted + initialized to undefined)
var a = 5;

// --- Temporal Dead Zone with let ---
console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 10;

// --- const object is mutable ---
const config = { port: 3000 };
config.port = 8080; // OK — we mutate the object
config = {};        // TypeError — we cannot reassign the binding

// --- Classic loop gotcha ---
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // prints 3, 3, 3
}
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log(j), 0); // prints 0, 1, 2  ✓
}
```

> [!tip] Interview answer template
> "I prefer `const` by default for all bindings. If a variable needs to be reassigned I use `let`. I avoid `var` entirely because its function scope and hoisting behavior lead to subtle bugs — the classic example being the loop closure trap where every callback captures the same `var` binding."

> [!warning] Gotcha — TDZ in real code
> The TDZ catches you when you try to use a class or `let`/`const` before its definition, even inside the same block. This is intentional — it prevents the category of bugs `var` hoisting silently enabled.

---

## 2. Closures

🟡 Medium

### Question
What is a closure? How does it work? What are practical use cases in backend Node.js code?

### Answer

A **closure** is a function that retains access to its **lexical environment** (the variables from the scope where it was defined) even after that outer scope has finished executing.

Every function in JavaScript is a closure — it carries a hidden `[[Environment]]` reference to the scope where it was created. When the function is called, it looks up variables first in its own scope, then walks up the scope chain via `[[Environment]]`.

**How the Lexical Environment works (javascript.info model):**
- When a function is created, it gets an internal `[[Environment]]` property pointing to the Lexical Environment (scope record) of the enclosing code.
- When the function executes, a new Lexical Environment is created for the call, and its outer reference points to `[[Environment]]`.
- Variables are resolved by walking this chain.

```js
// --- Basic closure ---
function makeCounter() {
  let count = 0;            // lives in makeCounter's Lexical Environment
  return function () {
    count++;                // closes over `count`
    return count;
  };
}

const counter = makeCounter();
counter(); // 1
counter(); // 2
counter(); // 3

// Each call to makeCounter() creates a NEW independent Lexical Environment
const counterA = makeCounter();
const counterB = makeCounter();
counterA(); // 1
counterB(); // 1  — independent

// --- Node.js use case: module-level private state ---
function createCache(ttl) {
  const store = new Map();

  return {
    get(key) {
      const entry = store.get(key);
      if (!entry || Date.now() > entry.expiresAt) return null;
      return entry.value;
    },
    set(key, value) {
      store.set(key, { value, expiresAt: Date.now() + ttl });
    },
    delete(key) { store.delete(key); },
  };
}

const cache = createCache(60_000); // ttl closed over
cache.set('user:1', { name: 'Alice' });

// --- Partial application via closure ---
function multiplier(factor) {
  return (n) => n * factor;   // `factor` is closed over
}
const double = multiplier(2);
const triple = multiplier(3);
double(5); // 10
triple(5); // 15

// --- Event handler / callback pattern in Node ---
function createLogger(prefix) {
  return function log(msg) {
    console.log(`[${prefix}] ${msg}`);  // `prefix` closed over
  };
}
const dbLog = createLogger('DB');
const httpLog = createLogger('HTTP');
```

**Practical use cases in Node.js:**
1. **Private state** — module-level variables exposed only through a public API.
2. **Factory functions** — create configured function instances (middleware, loggers).
3. **Callbacks and event handlers** — retain context without classes.
4. **Memoization** — cache results in a closed-over `Map`.
5. **Partial application / currying** — fix some arguments in advance.

> [!important] Memory implication
> A closure keeps the entire Lexical Environment alive as long as the closure itself is reachable. If a large object is captured in a closure that lives in a long-lived cache or event listener, it will never be garbage collected — a common source of memory leaks in Node.js.

> [!tip] Interview answer template
> "A closure is the combination of a function and the lexical environment in which it was defined. In practice I use closures every day — for private module state, factory functions that produce pre-configured utilities, and middleware patterns in Express/Fastify. The key thing to remember is that closures keep their outer scope alive, so long-lived closures over large data structures can cause memory leaks."

---

## 3. Prototype Chain and Prototypal Inheritance

🟡 Medium

### Question
How does prototypal inheritance work in JavaScript? What is the prototype chain?

### Answer

Every JavaScript object has an internal slot `[[Prototype]]` (accessible as `__proto__` or via `Object.getPrototypeOf()`). When you access a property on an object, the engine first looks on the object itself; if not found, it follows `[[Prototype]]` to the parent object, then to its `[[Prototype]]`, and so on until it reaches `null`. This chain is the **prototype chain**.

**Key facts from javascript.info:**
- `__proto__` is the getter/setter for `[[Prototype]]`. Modern code should use `Object.getPrototypeOf()` / `Object.setPrototypeOf()`.
- Functions have a `prototype` property (not `[[Prototype]]`). When called with `new`, the newly created object's `[[Prototype]]` is set to `Constructor.prototype`.
- `Object.prototype` is at the top of almost every chain; its `[[Prototype]]` is `null`.

```js
// --- Manual prototype chain ---
const animal = {
  speak() { return `${this.name} makes a sound.`; }
};

const dog = Object.create(animal); // dog.[[Prototype]] = animal
dog.name = 'Rex';
dog.speak(); // "Rex makes a sound."  — found on animal via chain

// --- Constructor function pattern ---
function Person(name, age) {
  this.name = name;
  this.age  = age;
}
Person.prototype.greet = function () {
  return `Hi, I'm ${this.name}`;
};

const alice = new Person('Alice', 30);
alice.greet();                           // "Hi, I'm Alice"
Object.getPrototypeOf(alice) === Person.prototype; // true

// --- ES6 class syntax (syntactic sugar over prototypes) ---
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound.`; }
}

class Dog extends Animal {
  speak() { return `${this.name} barks.`; }
}

const d = new Dog('Rex');
d.speak();                               // "Rex barks."
d instanceof Dog;                        // true
d instanceof Animal;                     // true

// The chain: d → Dog.prototype → Animal.prototype → Object.prototype → null

// --- hasOwnProperty vs inherited ---
alice.hasOwnProperty('name');   // true  — own property
alice.hasOwnProperty('greet');  // false — inherited from Person.prototype

// --- Object.create(null) — no prototype ---
const pure = Object.create(null);
// pure has no toString, hasOwnProperty etc. — useful for safe hash maps
```

**Prototype vs `__proto__` vs `.prototype`:**
| Term | What it is |
|------|-----------|
| `[[Prototype]]` | Internal slot — the actual link |
| `__proto__` | Accessor that reads/writes `[[Prototype]]` |
| `Constructor.prototype` | Object that becomes `[[Prototype]]` of instances |

> [!tip] Interview answer template
> "JavaScript uses prototypal rather than classical inheritance. Every object has an internal prototype link. When a property isn't found on the object itself, the engine walks up the chain. ES6 classes are syntactic sugar — under the hood they create constructor functions and set up the prototype chain exactly as before. I often use `Object.create(null)` for plain hash maps in Node.js to avoid accidental prototype pollution."

> [!warning] Prototype pollution
> In Node.js backend code, never merge untrusted user input into objects using `Object.assign` or recursive merge without sanitizing keys like `__proto__`, `constructor`, and `prototype`. This is a known attack vector (prototype pollution).

---

## 4. `this` Keyword

🔴 High priority

### Question
How does `this` work in JavaScript? Explain its behavior in different contexts and how `call`, `apply`, and `bind` work.

### Answer

`this` is determined **at call time**, not at definition time (except for arrow functions). The value of `this` depends on **how** the function is invoked.

**Five rules (in priority order):**

| Rule | How called | `this` value |
|------|-----------|-------------|
| `new` binding | `new Foo()` | Newly created object |
| Explicit binding | `.call(ctx)` / `.apply(ctx)` / `.bind(ctx)()` | `ctx` |
| Implicit binding | `obj.method()` | `obj` |
| Default binding | `func()` | `undefined` (strict) / `global` (sloppy) |
| Arrow function | — | Inherits from enclosing lexical scope |

```js
// --- Default binding ---
function showThis() { console.log(this); }
showThis(); // global (browser) / undefined (Node.js strict mode)

// --- Implicit binding ---
const obj = {
  name: 'Alice',
  greet() { return this.name; }
};
obj.greet(); // "Alice"

// Binding loss — common gotcha!
const fn = obj.greet;
fn(); // undefined — no longer called as a method

// --- Explicit binding ---
function greet(greeting) {
  return `${greeting}, ${this.name}`;
}
const user = { name: 'Bob' };

greet.call(user, 'Hello');           // "Hello, Bob"
greet.apply(user, ['Hi']);           // "Hi, Bob"
const boundGreet = greet.bind(user); // returns new function
boundGreet('Hey');                   // "Hey, Bob"

// --- new binding ---
function Car(model) {
  this.model = model;
}
const car = new Car('Tesla');
car.model; // "Tesla"

// --- Arrow functions — lexical this ---
class Timer {
  constructor() { this.ticks = 0; }

  start() {
    // Arrow function captures `this` from start()'s context
    setInterval(() => {
      this.ticks++;          // correct — `this` is the Timer instance
    }, 1000);
  }
}

// Regular function loses `this` in callbacks
class BrokenTimer {
  constructor() { this.ticks = 0; }
  start() {
    setInterval(function () {
      this.ticks++; // `this` is undefined (strict) — bug!
    }, 1000);
  }
}

// --- Node.js: `this` at module top level ---
console.log(this === module.exports); // true in CommonJS modules
```

> [!important] The binding-loss gotcha
> The most common `this` bug: extracting a method into a variable breaks implicit binding. Always use `.bind()`, an arrow wrapper, or a class field arrow when passing methods as callbacks.

> [!tip] Interview answer template
> "The value of `this` is determined by the call site, not the definition site. There are four rules: default (global/undefined), implicit (object before the dot), explicit (call/apply/bind), and new. Arrow functions are the exception — they don't have their own `this` and inherit it lexically from the surrounding scope. I use arrow functions in callbacks and class field methods precisely to avoid binding loss."

---

## 5. Arrow Functions vs Regular Functions

🟡 Medium

### Question
What are the differences between arrow functions and regular functions?

### Answer

| Feature | Regular function | Arrow function |
|---------|-----------------|---------------|
| `this` | Dynamic (call-site) | Lexical (from enclosing scope) |
| `arguments` object | Yes | No (use rest `...args`) |
| `prototype` property | Yes | No |
| Can be called with `new` | Yes | No (throws TypeError) |
| Can be a method | Yes | Avoid (loses `this`) |
| Syntax | `function f() {}` | `() => {}` |

```js
// --- this difference ---
const obj = {
  value: 42,
  regular: function () { return this.value; },   // 42
  arrow:   () => this.value,                     // undefined — `this` is outer scope
};

// --- arguments ---
function sum() {
  return [...arguments].reduce((a, b) => a + b, 0);
}
const sumArrow = (...args) => args.reduce((a, b) => a + b, 0);

// --- No prototype / no new ---
const Foo = () => {};
new Foo(); // TypeError: Foo is not a constructor

// --- Implicit return for expressions ---
const double = x => x * 2;
const getObj = () => ({ key: 'value' }); // wrap object in parens

// --- Node.js: correct use in class ---
class EventProcessor {
  constructor(emitter) {
    this.results = [];
    // Arrow — `this` correctly refers to EventProcessor instance
    emitter.on('data', (chunk) => {
      this.results.push(chunk);
    });
  }
}
```

> [!tip] Interview answer template
> "The fundamental difference is `this` binding. Arrow functions are ideal for callbacks, array methods, and situations where you want to inherit the surrounding `this`. Regular functions are necessary when you need their own `this` — for object methods, constructors, or generator functions. In Node.js I use arrow functions extensively in Promise chains and event handlers to avoid binding issues."

---

## 6. Spread Operator and Rest Parameters

🟢 Easy

### Question
Explain the spread operator (`...`) and rest parameters. How are they different?

### Answer

They use the same `...` syntax but in opposite positions:
- **Rest** appears in a **function parameter list** — collects remaining arguments into an array.
- **Spread** appears in a **call expression / literal** — expands an iterable into individual elements.

```js
// --- Rest parameters ---
function sum(first, ...rest) {
  // rest is a true Array
  return rest.reduce((acc, n) => acc + n, first);
}
sum(1, 2, 3, 4); // 10

// --- Spread in function call ---
const nums = [1, 2, 3];
Math.max(...nums); // 3

// --- Spread to clone / merge arrays ---
const a = [1, 2];
const b = [3, 4];
const merged = [...a, ...b]; // [1, 2, 3, 4]
const clone  = [...a];       // shallow clone

// --- Spread to clone / merge objects ---
const defaults = { host: 'localhost', port: 5432 };
const override = { port: 3000 };
const config   = { ...defaults, ...override }; // { host: 'localhost', port: 3000 }

// --- Node.js: spreading Buffer / iterable ---
const buf = Buffer.from('hello');
const bytes = [...buf]; // [104, 101, 108, 108, 111]

// --- Shallow clone caveat ---
const original = { a: { b: 1 } };
const copy = { ...original };
copy.a.b = 99;
original.a.b; // 99 — nested objects are still shared!
```

> [!warning] Spread is shallow
> Both `[...arr]` and `{ ...obj }` create shallow copies. Nested objects/arrays are still referenced, not cloned.

---

## 7. Destructuring

🟢 Easy

### Question
How does destructuring work for objects and arrays? What are the advanced patterns?

### Answer

Destructuring is syntactic sugar for extracting values from objects/arrays into individual variables.

```js
// --- Array destructuring ---
const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first=1, second=2, rest=[3,4,5]

// Skip elements
const [,, third] = [1, 2, 3]; // third=3

// Swap variables
let x = 1, y = 2;
[x, y] = [y, x]; // x=2, y=1

// Default values
const [a = 10, b = 20] = [5]; // a=5, b=20

// --- Object destructuring ---
const { name, age, city = 'Unknown' } = { name: 'Alice', age: 30 };
// name='Alice', age=30, city='Unknown'

// Rename
const { name: userName, age: userAge } = { name: 'Bob', age: 25 };
// userName='Bob', userAge=25

// Nested
const { address: { street, zip } } = { address: { street: '5th Ave', zip: '10001' } };

// Rest in object
const { a: first2, ...remaining } = { a: 1, b: 2, c: 3 };
// first2=1, remaining={b:2, c:3}

// --- Function parameter destructuring (very common in Node.js) ---
function createServer({ host = 'localhost', port = 3000, ssl = false } = {}) {
  console.log(`Starting on ${host}:${port}, ssl=${ssl}`);
}
createServer({ port: 8080 });

// --- Express/Fastify pattern ---
app.get('/user/:id', async ({ params: { id }, query, body }, res) => {
  const user = await db.findUser(id);
  res.json(user);
});
```

> [!tip] Interview answer template
> "Destructuring makes code more readable by extracting multiple values in one statement. I use it heavily in function parameters — especially for options objects in Node.js — and when working with Express/Fastify request objects. A common pattern is destructuring with defaults, like `function connect({ host = 'localhost', port = 5432 } = {})` which handles both missing properties and missing argument entirely."

---

## 8. ES6+ Features Overview

🟡 Medium

### Question
Describe the key ES6+ data structures: Map, Set, WeakMap, WeakSet, and Symbol.

### Answer

### Map
A key-value collection where **keys can be any type** (including objects). Maintains insertion order.

```js
const map = new Map();
map.set('key', 'value');
map.set({ id: 1 }, 'object key');
map.size;          // 2
map.get('key');    // 'value'
map.has('key');    // true
map.delete('key');

// Iteration
for (const [key, value] of map) { /* ... */ }
[...map.entries()]; // [[key, val], ...]

// vs plain object:
// Map: any key type, no prototype pollution, O(1) size, iterable
// Object: string/symbol keys only, prototype pollution risk
```

### Set
A collection of **unique values**. Useful for deduplication and membership checks.

```js
const set = new Set([1, 2, 2, 3]); // Set {1, 2, 3}
set.add(4);
set.has(2);    // true
set.delete(2);
set.size;      // 3

// Deduplicate array
const unique = [...new Set([1, 1, 2, 3, 3])]; // [1, 2, 3]

// Set operations
const a = new Set([1, 2, 3]);
const b = new Set([2, 3, 4]);
const union        = new Set([...a, ...b]);        // {1,2,3,4}
const intersection = new Set([...a].filter(x => b.has(x))); // {2,3}
const difference   = new Set([...a].filter(x => !b.has(x))); // {1}
```

### WeakMap
Like Map, but **keys must be objects** and are held **weakly** — they do not prevent garbage collection.

```js
const weakMap = new WeakMap();
let obj = {};
weakMap.set(obj, { metadata: 'private' });
obj = null; // `obj` can now be GC'd; WeakMap entry disappears automatically

// Use case: attach private data to DOM nodes or class instances
const privateData = new WeakMap();
class Validator {
  constructor(rules) {
    privateData.set(this, { rules }); // invisible from outside
  }
  validate(input) {
    const { rules } = privateData.get(this);
    return rules.every(r => r(input));
  }
}
```

### WeakSet
Like Set, but contains **only objects**, held weakly.

```js
const seen = new WeakSet();
function process(obj) {
  if (seen.has(obj)) return; // already processed
  seen.add(obj);
  // ... process
}
```

### Symbol
A **unique, immutable primitive** used as object property keys to avoid name collisions.

```js
const id = Symbol('id');
const user = { [id]: 42, name: 'Alice' };
user[id];  // 42
// Symbol keys don't appear in for...in or Object.keys()
Object.keys(user);         // ['name']
Object.getOwnPropertySymbols(user); // [Symbol(id)]

// Well-known Symbols — hooks into language mechanics
class Range {
  constructor(start, end) { this.start = start; this.end = end; }
  [Symbol.iterator]() {
    let current = this.start;
    const end   = this.end;
    return {
      next() {
        return current <= end
          ? { value: current++, done: false }
          : { value: undefined, done: true };
      }
    };
  }
}
[...new Range(1, 5)]; // [1, 2, 3, 4, 5]
```

> [!tip] Interview answer template
> "The main advantage of Map over plain objects is type-safe keys and no prototype pollution risk — important in security-sensitive Node.js code. WeakMap and WeakSet are essential for memory-safe patterns: attaching metadata to objects without preventing their GC. Symbol is used for truly private property keys and for hooking into JavaScript protocols like iteration via Symbol.iterator."

---

## 9. Generators and Iterators

🔴 High priority

### Question
What are generators and iterators? How do they work and where are they useful in Node.js?

### Answer

**Iterator protocol:** An object is an iterator if it has a `next()` method that returns `{ value, done }`.

**Iterable protocol:** An object is iterable if it has a `[Symbol.iterator]()` method that returns an iterator.

**Generator function (`function*`):** Returns a generator object (which is both an iterator and an iterable). Execution is paused at each `yield` and resumes on the next `next()` call.

```js
// --- Basic generator ---
function* counter(start = 0) {
  while (true) {
    yield start++;
  }
}

const gen = counter(1);
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: false }

// --- Finite generator ---
function* range(start, end, step = 1) {
  for (let i = start; i <= end; i += step) {
    yield i;
  }
}
[...range(1, 10, 2)]; // [1, 3, 5, 7, 9]

// --- Two-way communication: passing values into next() ---
function* adder() {
  let result = 0;
  while (true) {
    const input = yield result; // yield sends out `result`, receives `input`
    if (input === null) return result;
    result += input;
  }
}

const calc = adder();
calc.next();    // { value: 0, done: false }  — start
calc.next(5);   // { value: 5, done: false }
calc.next(10);  // { value: 15, done: false }
calc.next(null);// { value: 15, done: true }

// --- Generator as lazy sequence (memory efficient) ---
function* readLinesLazy(filePath) {
  const rl = require('readline').createInterface({
    input: require('fs').createReadStream(filePath),
    crlfDelay: Infinity,
  });
  for await (const line of rl) {
    yield line;
  }
}

// --- async generator — streaming large datasets in Node.js ---
async function* fetchPages(url) {
  let page = 1;
  while (true) {
    const res = await fetch(`${url}?page=${page}`);
    const data = await res.json();
    if (!data.items.length) return;
    yield data.items;
    page++;
  }
}

async function processAll(url) {
  for await (const items of fetchPages(url)) {
    await processItems(items);
  }
}

// --- Custom iterable class ---
class LinkedList {
  // ...
  [Symbol.iterator]() {
    let node = this.head;
    return {
      next() {
        if (node) {
          const value = node.value;
          node = node.next;
          return { value, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
}
```

**Node.js use cases:**
- Lazy processing of large files / streams without loading everything into memory
- Paginated API fetching with `async function*`
- State machines / coroutine-like control flow
- Infinite sequences (IDs, timestamps)

> [!important] `return()` and `throw()` on generators
> Generators also support `gen.return(value)` to terminate early (triggers `finally` blocks) and `gen.throw(err)` to inject an error at the last `yield`. This is important for cleanup.

> [!tip] Interview answer template
> "Generators implement the iterator protocol — they produce values lazily, on demand, rather than all at once. In Node.js I use async generators for streaming scenarios: paginating through database results or API pages without holding everything in memory. The key insight is that execution is suspended at `yield` and resumes when `next()` is called, which lets you write sequential-looking async code."

---

## 10. Proxy and Reflect

🔴 High priority

### Question
What are `Proxy` and `Reflect`? What are their use cases in production code?

### Answer

**`Proxy`** wraps an object and intercepts fundamental operations on it via **traps**: property access, assignment, function calls, `in` checks, `delete`, iteration, etc.

**`Reflect`** provides static methods that mirror the default behavior of those fundamental operations. Used inside proxy traps to forward the operation to the original target.

```js
// --- Basic validation proxy ---
function createValidated(target, schema) {
  return new Proxy(target, {
    set(obj, prop, value) {
      if (schema[prop] && !schema[prop](value)) {
        throw new TypeError(`Invalid value for ${prop}: ${value}`);
      }
      return Reflect.set(obj, prop, value); // default behavior
    }
  });
}

const user = createValidated({}, {
  age: (v) => typeof v === 'number' && v >= 0 && v <= 150,
});
user.age = 25;  // OK
user.age = -1;  // TypeError: Invalid value for age: -1

// --- Observable / reactive object ---
function observable(obj, onChange) {
  return new Proxy(obj, {
    set(target, prop, value) {
      const oldValue = target[prop];
      const result = Reflect.set(target, prop, value);
      if (oldValue !== value) onChange(prop, oldValue, value);
      return result;
    },
    deleteProperty(target, prop) {
      const result = Reflect.deleteProperty(target, prop);
      onChange(prop, target[prop], undefined);
      return result;
    }
  });
}

const state = observable({ count: 0 }, (prop, old, next) => {
  console.log(`${prop}: ${old} → ${next}`);
});
state.count = 1; // count: 0 → 1

// --- Auto-mocking / virtual properties ---
function createAutoMock() {
  return new Proxy({}, {
    get(target, prop) {
      if (prop in target) return target[prop];
      // Auto-create nested mocks
      return new Proxy(function () {}, {
        apply() { return undefined; },
        get: arguments.callee, // recursive
      });
    }
  });
}

// --- Reflect mirrors Object methods but returns success boolean ---
const obj = {};
Reflect.defineProperty(obj, 'x', { value: 42, writable: false });
Reflect.get(obj, 'x');             // 42
Reflect.has(obj, 'x');             // true  (like `in` operator)
Reflect.ownKeys(obj);              // ['x']  (includes Symbols)
Reflect.deleteProperty(obj, 'x'); // false (non-writable)
```

**Key Proxy traps:**
| Trap | Triggered by |
|------|-------------|
| `get` | `obj.prop`, `obj[prop]` |
| `set` | `obj.prop = val` |
| `has` | `prop in obj` |
| `deleteProperty` | `delete obj.prop` |
| `apply` | function call |
| `construct` | `new` |
| `ownKeys` | `Object.keys()`, spread |

> [!important] Performance
> Proxy adds overhead on every intercepted operation. Use it for framework/library code, dev-mode validation, or one-time wrapping — not in tight inner loops.

> [!tip] Interview answer template
> "Proxy lets you intercept and redefine fundamental object operations. I've used it for input validation layers, observable state (Vue 3's reactivity system is Proxy-based), and creating typed configuration objects that throw on invalid values. Reflect is the companion API — it provides the default implementations, so inside a trap you can call `Reflect.set(target, prop, value)` to perform the normal behavior after your custom logic."

---

## 11. WeakRef and FinalizationRegistry

🔴 High priority

### Question
What are `WeakRef` and `FinalizationRegistry`? When would you use them in Node.js?

### Answer

Both were introduced in ES2021 and deal with **weak references** — references that do not prevent garbage collection.

**`WeakRef`** holds a weak reference to an object. You can access the object via `.deref()`, which returns the object if it's still alive, or `undefined` if it has been GC'd.

**`FinalizationRegistry`** lets you register a callback that fires **after** an object is garbage collected.

```js
// --- WeakRef example: optional caching ---
class ImageCache {
  #cache = new Map(); // key → WeakRef<Buffer>

  store(key, buffer) {
    this.#cache.set(key, new WeakRef(buffer));
  }

  retrieve(key) {
    const ref = this.#cache.get(key);
    if (!ref) return null;
    const value = ref.deref();
    if (!value) {
      // GC'd — clean up the stale entry
      this.#cache.delete(key);
      return null;
    }
    return value;
  }
}

const cache = new ImageCache();
let img = Buffer.alloc(1024 * 1024); // 1MB
cache.store('hero', img);
cache.retrieve('hero'); // Buffer or null if GC'd

// --- FinalizationRegistry: resource cleanup ---
const registry = new FinalizationRegistry((heldValue) => {
  console.log(`Object with id=${heldValue} was garbage collected`);
  // cleanup: close DB connection, release handle, etc.
});

function createConnection(id) {
  const conn = { id, query: async () => {} };
  registry.register(conn, id, conn); // (target, heldValue, unregisterToken)
  return conn;
}

let conn = createConnection('conn-1');
// When conn goes out of scope and is GC'd → callback fires with 'conn-1'
conn = null;

// Unregister before GC if cleanup is done manually:
// registry.unregister(conn);
```

> [!warning] WeakRef/FinalizationRegistry are non-deterministic
> The GC timing is entirely up to the engine. The FinalizationRegistry callback may fire at any time after the object becomes unreachable, or possibly never (e.g., process exits). Do NOT rely on it for critical cleanup — use explicit `try/finally` or resource management patterns for that. These APIs are best for **optional** caching and **diagnostic/logging** purposes.

> [!tip] Interview answer template
> "WeakRef allows you to hold a reference to an object without preventing its GC — ideal for optional caches where you'd like to keep data around if memory permits but are fine if it gets collected. FinalizationRegistry lets you run cleanup logic after collection, but since GC timing is non-deterministic, I only use it for logging or optional resource release, never for critical cleanup that must happen."

---

## 12. typeof vs instanceof

🟢 Easy

### Question
What is the difference between `typeof` and `instanceof`?

### Answer

| Operator | Purpose | Returns |
|----------|---------|---------|
| `typeof` | Checks the **primitive type** of a value | String: `'number'`, `'string'`, `'boolean'`, `'undefined'`, `'object'`, `'function'`, `'symbol'`, `'bigint'` |
| `instanceof` | Checks if an object is an **instance of a constructor** (walks prototype chain) | Boolean |

```js
// --- typeof ---
typeof 42          // 'number'
typeof 'hello'     // 'string'
typeof true        // 'boolean'
typeof undefined   // 'undefined'
typeof null        // 'object'  ← historical bug, NOT null
typeof {}          // 'object'
typeof []          // 'object'  ← arrays are objects
typeof function(){} // 'function'
typeof Symbol()    // 'symbol'
typeof 42n         // 'bigint'

// Check for null correctly:
const isNull = (v) => v === null;

// Check for array:
Array.isArray([]); // true  ← preferred
[] instanceof Array; // true (but fails across iframes/realms)

// --- instanceof ---
class Animal {}
class Dog extends Animal {}

const d = new Dog();
d instanceof Dog;     // true
d instanceof Animal;  // true  — walks prototype chain
d instanceof Object;  // true

// instanceof with primitives:
42 instanceof Number;    // false — 42 is a primitive, not new Number(42)
'hi' instanceof String;  // false

// Cross-realm caveat:
// [] instanceof Array is false if the array came from a different iframe/vm context
// Use Array.isArray() or Object.prototype.toString.call() instead
Object.prototype.toString.call([]);       // '[object Array]'
Object.prototype.toString.call(null);     // '[object Null]'
Object.prototype.toString.call(Promise.resolve()); // '[object Promise]'
```

> [!tip] Interview answer template
> "I use `typeof` to check primitive types and to guard against `undefined`. For null checking I use strict equality `=== null`. For arrays I prefer `Array.isArray()`. I use `instanceof` for class hierarchy checks within the same realm, but in Node.js with `vm` modules or when receiving objects across module boundaries, `Object.prototype.toString.call()` is more reliable."

---

## 13. == vs === (Type Coercion)

🟢 Easy

### Question
What is the difference between `==` and `===`? Explain type coercion.

### Answer

- `===` (strict equality): checks value **and type** without any coercion. Never converts operands.
- `==` (abstract equality): performs **type coercion** according to a complex set of rules before comparing.

**Coercion rules for `==` (simplified):**
1. If types are the same → same as `===`.
2. `null == undefined` → `true` (and nothing else equals `null` or `undefined` with `==`).
3. If one operand is a number, convert the other to a number.
4. If one operand is an object, convert it to primitive (via `valueOf` / `toString`).

```js
// === — safe and predictable
1 === 1       // true
1 === '1'     // false
null === null // true

// == — surprising results
1   == '1'    // true  (string → number)
0   == false  // true  (false → 0)
0   == ''     // true  ('' → 0)
''  == false  // true  (both → 0)
null == undefined // true
null == 0     // false  (special rule: null only == undefined)
NaN == NaN    // false  (NaN is never equal to anything)

[] == false   // true   ([] → '' → 0, false → 0)
[] == ![]     // true   (![] is false → 0, [] → 0)

// Type coercion in arithmetic
'5' + 3       // '53'  (+ prefers string concatenation)
'5' - 3       // 2     (- coerces to number)
true + true   // 2
null + 1      // 1     (null → 0)
undefined + 1 // NaN   (undefined → NaN)

// Best practice: always use ===
// The only acceptable == use: `x == null` to check for both null and undefined
function process(value) {
  if (value == null) return; // catches both null and undefined
}
```

> [!tip] Interview answer template
> "I always use `===` in production code. Type coercion with `==` follows rules that most developers can't recall reliably, leading to subtle bugs. The one idiomatic exception is `x == null` which concisely checks for both `null` and `undefined` — a pattern I use in utility functions."

---

## 14. null vs undefined vs NaN

🟢 Easy

### Question
What is the difference between `null`, `undefined`, and `NaN`?

### Answer

| Value | Type | Meaning |
|-------|------|---------|
| `undefined` | `'undefined'` | Variable declared but not assigned; missing function argument; missing object property |
| `null` | `'object'` (bug) | Intentional absence of a value — explicitly set by code |
| `NaN` | `'number'` | Result of a failed numeric operation; "Not a Number" |

```js
// --- undefined ---
let x;
console.log(x);          // undefined
function f(a) { return a; }
f();                     // undefined (no argument)
const obj = {};
obj.missingProp;         // undefined

// --- null ---
let user = null;         // explicitly "no user"
// Common in: DB queries returning null, API responses

// --- NaN ---
Number('hello');         // NaN
parseInt('abc');         // NaN
0 / 0;                   // NaN
Math.sqrt(-1);           // NaN
NaN + 1;                 // NaN — NaN propagates
NaN === NaN;             // false ← unique property!

// Checking for NaN
Number.isNaN(NaN);       // true  ← preferred
Number.isNaN('hello');   // false ← does NOT coerce
isNaN('hello');          // true  ← legacy, coerces first — avoid

// Checking for undefined
x === undefined;         // true
typeof x === 'undefined'; // true (safe even if x not declared)

// Nullish check
x == null;               // true for both null and undefined
x ?? 'default';          // returns 'default' if x is null or undefined

// --- Falsy values in JS ---
// false, 0, -0, 0n, '', null, undefined, NaN — all falsy
// Everything else is truthy, including empty array [] and empty object {}
```

> [!tip] Interview answer template
> "The distinction matters in API design. I use `null` as an explicit 'no value' signal — for instance, a DB query that found no record returns `null`. `undefined` typically signals 'not set' or 'missing'. `NaN` is the result of invalid math. The key gotchas: `typeof null === 'object'` (historical bug), `NaN !== NaN` (use `Number.isNaN()`), and `undefined` is falsy so guard with `=== undefined` or nullish coalescing when you need to distinguish it from `0` or `''`."

---

## 15. Object Methods

🟡 Medium

### Question
Describe the key `Object` static methods and their use cases.

### Answer

```js
const obj = { a: 1, b: 2, c: 3 };

// --- Enumeration ---
Object.keys(obj);    // ['a', 'b', 'c']   — own enumerable string keys
Object.values(obj);  // [1, 2, 3]         — own enumerable values
Object.entries(obj); // [['a',1],['b',2],['c',3]] — own enumerable pairs

// Reconstruct from entries
Object.fromEntries([['a', 1], ['b', 2]]); // { a: 1, b: 2 }
// Transform object values:
const doubled = Object.fromEntries(
  Object.entries(obj).map(([k, v]) => [k, v * 2])
); // { a: 2, b: 4, c: 6 }

// --- Copying ---
// Object.assign — shallow copy, mutates target
const target = { x: 1 };
Object.assign(target, { y: 2 }, { z: 3 }); // { x:1, y:2, z:3 } — target mutated
// Spread is preferred for immutable merging:
const merged = { ...target, newProp: 4 };

// --- Freezing / sealing ---
const frozen = Object.freeze({ x: 1, nested: { y: 2 } });
frozen.x = 99;           // silently fails (throws in strict mode)
frozen.nested.y = 99;    // works! — freeze is SHALLOW
Object.isFrozen(frozen); // true

const sealed = Object.seal({ x: 1 });
sealed.x = 99;           // OK — existing props can be changed
sealed.newProp = 1;      // fails — can't add new props
Object.isSealed(sealed); // true

// Deep freeze utility:
function deepFreeze(obj) {
  Object.getOwnPropertyNames(obj).forEach(name => {
    const val = obj[name];
    if (val && typeof val === 'object') deepFreeze(val);
  });
  return Object.freeze(obj);
}

// --- Property descriptors ---
Object.defineProperty(obj, 'secret', {
  value: 42,
  writable: false,
  enumerable: false,   // won't appear in Object.keys()
  configurable: false,
});
Object.getOwnPropertyDescriptor(obj, 'secret');
// { value: 42, writable: false, enumerable: false, configurable: false }

// --- Prototype ---
Object.getPrototypeOf(obj);         // Object.prototype
Object.create(null);                // object with no prototype
Object.setPrototypeOf(obj, proto);  // (avoid — slow in most engines)
```

> [!tip] Interview answer template
> "I use `Object.entries()` + `Object.fromEntries()` for transforming objects functionally, `Object.freeze()` for creating true constants in Node.js config modules, and `Object.assign()` mainly when I need to merge into an existing object. I always note that `freeze` is shallow — deep immutability requires a recursive freeze or an immutability library."

---

## 16. Array Methods

🟡 Medium

### Question
Explain the key array methods: map, filter, reduce, find, findIndex, some, every, flat, flatMap.

### Answer

```js
const nums = [1, 2, 3, 4, 5];
const users = [
  { id: 1, name: 'Alice', active: true },
  { id: 2, name: 'Bob',   active: false },
  { id: 3, name: 'Carol', active: true },
];

// --- map: transform every element, returns new array of same length ---
nums.map(n => n * 2);               // [2, 4, 6, 8, 10]
users.map(u => u.name);             // ['Alice', 'Bob', 'Carol']

// --- filter: keep elements matching predicate ---
nums.filter(n => n % 2 === 0);      // [2, 4]
users.filter(u => u.active);        // [Alice, Carol]

// --- reduce: fold array into single value ---
nums.reduce((acc, n) => acc + n, 0); // 15
// Group by:
users.reduce((map, u) => {
  map[u.active ? 'active' : 'inactive'] ??= [];
  map[u.active ? 'active' : 'inactive'].push(u);
  return map;
}, {});

// --- find / findIndex: first match ---
users.find(u => u.id === 2);        // { id:2, name:'Bob', active:false }
users.findIndex(u => u.id === 2);   // 1
users.find(u => u.id === 99);       // undefined
users.findIndex(u => u.id === 99);  // -1

// --- some / every ---
nums.some(n => n > 4);              // true  (5 > 4)
nums.every(n => n > 0);             // true
nums.every(n => n > 2);             // false

// --- flat / flatMap ---
[[1,2],[3,4]].flat();               // [1, 2, 3, 4]
[1, [2, [3, [4]]]].flat(Infinity);  // [1, 2, 3, 4]

// flatMap = map + flat(1) — useful for one-to-many transforms
['hello world', 'foo bar'].flatMap(s => s.split(' '));
// ['hello', 'world', 'foo', 'bar']

// Node.js example: flatten paginated DB results
const pages = [[{id:1},{id:2}],[{id:3}]];
pages.flatMap(page => page.map(item => item.id)); // [1, 2, 3]

// --- forEach: side effects only (no return value) ---
users.forEach(u => console.log(u.name));

// --- Chaining ---
const result = users
  .filter(u => u.active)
  .map(u => ({ ...u, name: u.name.toUpperCase() }))
  .sort((a, b) => a.name.localeCompare(b.name));
```

> [!warning] reduce gotchas
> Always provide an initial value as the second argument to `reduce`. Without it, on an empty array it throws; on a single-element array it returns that element without calling the callback. Also, `reduce` is often overused — a simple `for...of` loop is more readable for complex operations.

### Array methods and async/await

Array iteration methods are **synchronous** — they do not understand `await`. Passing an `async` callback almost always does the wrong thing.

```js
// --- forEach does NOT await ---
[1, 2, 3].forEach(async (id) => {
  await save(id); // fires all three, returns undefined; loop does NOT wait
});
console.log('done'); // logs BEFORE any save() resolves

// Sequential — use for...of with await:
for (const id of [1, 2, 3]) {
  await save(id); // waits for each in turn
}

// Parallel — map to promises + Promise.all:
await Promise.all([1, 2, 3].map(async (id) => save(id)));

// --- map(async …) returns an array of Promises ---
const promises = [1, 2, 3].map(async (id) => fetchUser(id)); // [Promise, Promise, Promise]
const users = await Promise.all(promises);                    // unwrap them

// --- reduce with an async reducer must chain the accumulator ---
const total = await [1, 2, 3].reduce(async (accP, x) => {
  const acc = await accP;      // await the previous step's promise
  return acc + await work(x);  // sequential accumulation
}, Promise.resolve(0));
```

> [!warning] `forEach` swallows async
> `arr.forEach(async …)` ignores the returned promises entirely — there is nothing to `await`, errors become unhandled rejections, and code after the loop runs before the work finishes. Use `for…of` (sequential) or `Promise.all(arr.map(...))` (parallel).

---

## 17. Immutability Patterns

🟡 Medium

### Question
What are immutability patterns in JavaScript? Why do they matter in Node.js?

### Answer

Immutability means not modifying data in place — instead creating new values. This makes state changes explicit, prevents accidental mutation of shared data, and simplifies reasoning about concurrent code (important in Node.js).

```js
// --- Object immutability ---
const state = { user: { name: 'Alice', age: 30 }, count: 0 };

// Mutable (BAD — mutates original):
state.count++;

// Immutable (GOOD — creates new object):
const nextState = { ...state, count: state.count + 1 };

// Deep update (nested):
const updatedState = {
  ...state,
  user: { ...state.user, age: 31 }
};

// --- Array immutability ---
const arr = [1, 2, 3];

// Push (mutates):
arr.push(4);

// Immutable push:
const newArr = [...arr, 4];

// Immutable splice/remove:
const withoutIndex = (arr, i) => [...arr.slice(0, i), ...arr.slice(i + 1)];

// Immutable update at index:
const updateAt = (arr, i, val) => arr.map((item, idx) => idx === i ? val : item);

// --- Object.freeze for config ---
const CONFIG = Object.freeze({
  DB_HOST: 'localhost',
  DB_PORT: 5432,
  POOL_SIZE: 10,
});

// --- Structural sharing (concept, not built-in) ---
// Libraries like Immer handle deep updates efficiently
const { produce } = require('immer');
const newState = produce(state, draft => {
  draft.user.age = 31; // mutate the draft
  draft.count++;
}); // original `state` unchanged

// --- Why it matters in Node.js ---
// Shared mutable state in async code is dangerous:
let shared = { count: 0 };

async function handler(req) {
  shared.count++;           // race condition if multiple requests run concurrently
  await doWork();
  return shared.count;      // might see another request's increment
}

// Immutable approach — no shared mutation:
function handler(req, currentState) {
  const nextState = { ...currentState, count: currentState.count + 1 };
  return { result: nextState.count, state: nextState };
}
```

> [!tip] Interview answer template
> "Immutability is especially important in Node.js because the event loop makes it easy to accidentally share state between concurrent async operations. I follow the pattern of never mutating objects/arrays that came from outside my function — instead I return new copies with updates. For deeply nested updates I use Immer in complex Redux-like state machines, or just careful spread patterns for simpler cases."

---

## 18. Pure Functions

🟢 Easy

### Question
What is a pure function? Why are they important?

### Answer

A **pure function** satisfies two conditions:
1. **Deterministic:** Given the same inputs, always returns the same output.
2. **No side effects:** Does not modify external state, mutate arguments, perform I/O, or depend on anything outside its parameters.

```js
// --- Pure functions ---
const add = (a, b) => a + b;
const double = arr => arr.map(n => n * 2); // returns new array
const getFullName = user => `${user.first} ${user.last}`;

// --- Impure functions (and why) ---
// 1. Depends on external state:
let tax = 0.1;
const addTax = (price) => price * (1 + tax); // result changes if `tax` changes

// 2. Mutates argument:
const badDouble = arr => { arr.forEach((_, i) => arr[i] *= 2); return arr; };

// 3. Side effect:
const saveUser = (user) => { db.save(user); return user; }; // I/O

// 4. Non-deterministic:
const getTimestamp = () => Date.now();
const random = () => Math.random();

// --- Benefits in Node.js ---
// Testability — no mocking needed
describe('add', () => {
  it('adds two numbers', () => expect(add(2, 3)).toBe(5));
});

// Memoization (only works for pure functions)
const memoizedFib = memoize(n => n <= 1 ? n : memoizedFib(n-1) + memoizedFib(n-2));

// Parallelism-safe — no shared state to protect

// --- Pure core, impure shell pattern ---
// Keep business logic pure, push I/O to the edges
function calculateOrderTotal(items, discounts) { // pure
  return items.reduce((sum, item) => {
    const discount = discounts[item.id] ?? 0;
    return sum + item.price * (1 - discount);
  }, 0);
}

async function handleOrder(orderId) { // impure shell
  const [items, discounts] = await Promise.all([
    db.getOrderItems(orderId),  // I/O
    db.getDiscounts(),           // I/O
  ]);
  const total = calculateOrderTotal(items, discounts); // pure
  await db.updateOrder(orderId, { total });             // I/O
}
```

> [!tip] Interview answer template
> "Pure functions are the backbone of testable, predictable code. I follow the 'functional core, imperative shell' pattern in Node.js: keep business logic as pure functions that are trivially unit-testable, and push all I/O (DB, HTTP, file system) to a thin outer layer."

---

## 19. Higher-Order Functions

🟢 Easy

### Question
What are higher-order functions? Give backend-relevant examples.

### Answer

A **higher-order function (HOF)** is a function that either:
- **Takes one or more functions as arguments**, or
- **Returns a function** as its result (or both).

```js
// --- Takes a function ---
[1,2,3].map(x => x * 2);      // map is a HOF
[1,2,3].filter(x => x > 1);   // filter is a HOF
[1,2,3].reduce((a,b)=>a+b,0); // reduce is a HOF

// --- Returns a function ---
function withLogging(fn) {
  return function (...args) {
    console.log(`Calling ${fn.name} with`, args);
    const result = fn(...args);
    console.log(`Result:`, result);
    return result;
  };
}

const add = (a, b) => a + b;
const loggedAdd = withLogging(add);
loggedAdd(2, 3); // logs + returns 5

// --- Middleware pattern (Express / Koa) ---
function requireAuth(handler) {
  return async (req, res, next) => {
    if (!req.headers.authorization) {
      return res.status(401).json({ error: 'Unauthorized' });
    }
    return handler(req, res, next);
  };
}

const getUser = async (req, res) => {
  const user = await db.find(req.params.id);
  res.json(user);
};

router.get('/user/:id', requireAuth(getUser));

// --- Retry HOF ---
function withRetry(fn, maxAttempts = 3, delay = 1000) {
  return async function (...args) {
    let lastError;
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
      try {
        return await fn(...args);
      } catch (err) {
        lastError = err;
        if (attempt < maxAttempts) {
          await new Promise(r => setTimeout(r, delay * attempt));
        }
      }
    }
    throw lastError;
  };
}

const fetchWithRetry = withRetry(fetch, 3, 500);
```

> [!tip] Interview answer template
> "Higher-order functions are the foundation of the middleware and decorator patterns I use daily in Node.js. Any function that wraps another to add cross-cutting concerns — logging, auth, retry, caching — is a higher-order function. The Express middleware stack is the canonical example."

---

## 20. Currying and Partial Application

🟡 Medium

### Question
What is currying? What is partial application? How are they different?

### Answer

**Currying:** Transforms a function `f(a, b, c)` into `f(a)(b)(c)` — a chain of single-argument functions. Each call returns a new function until all arguments are provided.

**Partial application:** Fixes some arguments of a function, returning a new function that takes the remaining ones. Less strict than currying — can fix any number at once.

```js
// --- Manual curry ---
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn(...args);
    }
    return (...moreArgs) => curried(...args, ...moreArgs);
  };
}

const add = curry((a, b, c) => a + b + c);
add(1)(2)(3);   // 6
add(1, 2)(3);   // 6
add(1)(2, 3);   // 6
add(1, 2, 3);   // 6

// --- Partial application via bind ---
function multiply(a, b) { return a * b; }
const triple = multiply.bind(null, 3);
triple(5); // 15

// --- Partial application utility ---
const partial = (fn, ...presetArgs) =>
  (...laterArgs) => fn(...presetArgs, ...laterArgs);

const addTax = partial((rate, price) => price * (1 + rate), 0.2);
addTax(100); // 120
addTax(50);  // 60

// --- Backend use cases ---
// 1. Preconfigure a logger
const log = (level, service, message) =>
  console.log(JSON.stringify({ level, service, message, ts: Date.now() }));

const dbLog  = curry(log)('info')('database');
const apiLog = curry(log)('info')('api');

dbLog('connected');        // logs with level=info, service=database
apiLog('request received');

// 2. Preconfigure DB queries
const query = curry(async (table, filter, db) => {
  return db.select('*').from(table).where(filter);
});
const findUsers   = query('users');
const activeUsers = findUsers({ active: true });
// activeUsers(db) → SELECT * FROM users WHERE active = true

// 3. Point-free style with pipeline
const processItems = items =>
  items
    .filter(partial(hasProperty, 'active'))
    .map(partial(transformItem, 'v2'));
```

> [!tip] Interview answer template
> "Currying transforms a multi-argument function into a chain of single-argument functions. Partial application is more flexible — it pre-fills any number of arguments. I use both for creating reusable, preconfigured function instances: a logger preconfigured with service name, a DB query preconfigured with a table, or middleware preconfigured with options. In Node.js, this reduces boilerplate in places where you'd otherwise pass the same config object everywhere."

---

## 21. Memoization

🟡 Medium

### Question
What is memoization? How do you implement it and when should you use it in Node.js?

### Answer

**Memoization** caches the result of a function call keyed by its arguments. On subsequent calls with the same arguments, the cached result is returned without recomputing.

Only valid for **pure functions** (same input → same output, no side effects).

```js
// --- Simple memoization ---
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

// Fibonacci without memoization: O(2^n)
const fib = memoize(function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
});
fib(40); // instant

// --- TTL-based memoization for async functions (Node.js cache layer) ---
function memoizeAsync(fn, ttlMs = 60_000) {
  const cache = new Map();
  return async function (...args) {
    const key = JSON.stringify(args);
    const cached = cache.get(key);
    if (cached && Date.now() < cached.expiresAt) {
      return cached.value;
    }
    const value = await fn.apply(this, args);
    cache.set(key, { value, expiresAt: Date.now() + ttlMs });
    return value;
  };
}

const getUser = memoizeAsync(async (id) => {
  return db.users.findById(id);
}, 30_000);

// Multiple calls within 30s → only one DB query
const [u1, u2] = await Promise.all([getUser(1), getUser(1)]);

// --- LRU cache for bounded memory ---
const { LRUCache } = require('lru-cache');
const lruMemo = new LRUCache({ max: 500, ttl: 1000 * 60 * 5 });

function memoizeWithLRU(fn) {
  return function (...args) {
    const key = JSON.stringify(args);
    if (lruMemo.has(key)) return lruMemo.get(key);
    const result = fn.apply(this, args);
    lruMemo.set(key, result);
    return result;
  };
}

// --- Caveat: unbounded cache is a memory leak ---
// Always either:
// 1. Limit cache size (LRU)
// 2. Add TTL expiry
// 3. Use WeakMap if keys are objects (auto-GC)
```

> [!warning] When NOT to memoize
> - Functions with side effects (DB writes, logging)
> - Functions called with a huge variety of arguments (cache never hits)
> - Async functions returning promises — be careful not to cache rejected promises; always clear on error

> [!tip] Interview answer template
> "Memoization trades memory for speed — ideal for expensive pure computations called repeatedly with the same arguments. In Node.js I use it at the service layer to cache DB or API lookups with a TTL, effectively creating an in-process cache. The key engineering decisions are key serialization, cache eviction strategy (LRU, TTL), and maximum cache size to prevent unbounded memory growth."

---

## 22. Error Types in JavaScript

🟡 Medium

### Question
What are the built-in error types in JavaScript? How do you create custom errors?

### Answer

| Error Type | When thrown |
|-----------|------------|
| `Error` | Base class |
| `TypeError` | Wrong type: calling non-function, accessing property of null |
| `RangeError` | Value outside allowed range: `new Array(-1)`, stack overflow |
| `ReferenceError` | Accessing undeclared variable |
| `SyntaxError` | Invalid JS syntax (usually at parse time) |
| `URIError` | Invalid URI in `decodeURIComponent` |
| `EvalError` | Issues with `eval()` (rare) |
| `AggregateError` | Multiple errors: `Promise.any()` all rejected |

```js
// --- TypeError ---
null.property;           // TypeError: Cannot read properties of null
undefined();             // TypeError: undefined is not a function
1 .toUpperCase();        // TypeError: not a function

// --- RangeError ---
new Array(-1);           // RangeError: Invalid array length
(function inf() { inf(); })(); // RangeError: Maximum call stack size exceeded
(1.5).toFixed(200);      // RangeError

// --- ReferenceError ---
console.log(notDeclared); // ReferenceError: notDeclared is not defined
const x = y + 1;         // ReferenceError if y not declared

// --- SyntaxError ---
JSON.parse('{bad}');      // SyntaxError: Unexpected token b

// --- Custom errors ---
class AppError extends Error {
  constructor(message, statusCode = 500, code = 'INTERNAL_ERROR') {
    super(message);
    this.name = this.constructor.name; // 'AppError'
    this.statusCode = statusCode;
    this.code = code;
    // Fix prototype chain (needed when targeting older JS):
    Object.setPrototypeOf(this, new.target.prototype);
  }
}

class NotFoundError extends AppError {
  constructor(resource, id) {
    super(`${resource} with id=${id} not found`, 404, 'NOT_FOUND');
  }
}

class ValidationError extends AppError {
  constructor(field, message) {
    super(`Validation failed for ${field}: ${message}`, 400, 'VALIDATION_ERROR');
    this.field = field;
  }
}

// Usage:
async function getUser(id) {
  const user = await db.find(id);
  if (!user) throw new NotFoundError('User', id);
  return user;
}

// Error handler middleware (Express):
app.use((err, req, res, next) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({ error: err.message, code: err.code });
  }
  console.error('Unexpected error:', err);
  res.status(500).json({ error: 'Internal server error' });
});

// --- AggregateError ---
Promise.any([
  Promise.reject(new Error('fail 1')),
  Promise.reject(new Error('fail 2')),
]).catch(err => {
  err instanceof AggregateError; // true
  err.errors; // [Error: fail 1, Error: fail 2]
});
```

> [!tip] Interview answer template
> "I always create a custom error hierarchy in Node.js applications — an `AppError` base class with `statusCode` and `code`, then specific subclasses like `NotFoundError`, `ValidationError`, `UnauthorizedError`. This lets the global error handler in Express/Fastify distinguish expected business errors from unexpected ones and respond appropriately. The important thing is setting `this.name` and fixing the prototype chain with `Object.setPrototypeOf`."

---

## 23. Garbage Collection

🔴 High priority

### Question
How does garbage collection work in JavaScript (V8)? Explain mark-and-sweep.

### Answer

JavaScript uses **automatic memory management**. The developer allocates memory; the GC reclaims it when it's no longer reachable.

**Reachability:** An object is live if it can be reached from a **GC root** (global object, call stack, closures of active functions). Anything unreachable is eligible for collection.

**Mark-and-Sweep algorithm:**
1. **Mark phase:** Start from all GC roots. Traverse all references recursively, marking every reachable object.
2. **Sweep phase:** Scan the heap; collect all unmarked (unreachable) objects and return their memory to the free list.

**V8's generational GC (Orinoco):**
V8 splits the heap into generations because empirically most objects die young.

| Generation | Contents | GC type | Frequency |
|-----------|----------|---------|-----------|
| Young (Nursery) | Recently allocated objects | **Minor GC** (Scavenge) | Very frequent, fast |
| Old | Objects that survived ≥2 minor GCs | **Major GC** (Mark-Sweep-Compact) | Infrequent, can pause |

```js
// --- Objects become unreachable ---
function createGarbage() {
  const large = new Array(1_000_000).fill(0); // allocated
  // large goes out of scope after return → unreachable → GC'd
}
createGarbage();

// --- Reference cycles (handled by mark-and-sweep, unlike ref counting) ---
function createCycle() {
  const a = {};
  const b = {};
  a.ref = b;
  b.ref = a; // cycle
  // Both a and b are unreachable after function returns
  // Mark-and-sweep correctly collects them
}

// --- V8 internals you can observe in Node.js ---
const v8 = require('v8');
v8.getHeapStatistics();
// {
//   total_heap_size: 12345678,
//   used_heap_size: 9876543,
//   heap_size_limit: 1500000000,
//   ...
// }

// Force GC in dev/test (requires --expose-gc flag):
// node --expose-gc script.js
if (global.gc) global.gc();

// Heap snapshot (for production analysis):
const heapSnapshotStream = v8.writeHeapSnapshot();

// --- process.memoryUsage() ---
const { rss, heapTotal, heapUsed, external } = process.memoryUsage();
// rss: total process resident set size
// heapUsed: JS heap in use — most useful metric
```

**GC tuning flags in Node.js:**
```bash
# Limit old generation heap to 512MB
node --max-old-space-size=512 app.js

# Print GC events
node --trace-gc app.js

# Expose GC for programmatic control (testing only)
node --expose-gc app.js
```

> [!important] Stop-the-world pauses
> Major GC pauses all JS execution. In latency-sensitive Node.js services, large heaps (> 1GB) can cause multi-hundred-millisecond pauses. Monitor `heapUsed` and set appropriate `--max-old-space-size` to trigger GC before memory explodes.

> [!tip] Interview answer template
> "JavaScript uses mark-and-sweep GC based on reachability from GC roots. V8 implements a generational GC: most allocations are collected quickly in the young generation (minor GC / Scavenge). Objects that survive multiple minor GCs are promoted to the old generation, which is collected less frequently by a major mark-sweep-compact cycle that can pause the event loop. In production Node.js I monitor `process.memoryUsage().heapUsed` and set `--max-old-space-size` appropriately."

---

## 24. Memory Leaks

🔴 High priority

### Question
What causes memory leaks in Node.js? How do you identify and fix them?

### Answer

A **memory leak** is when memory that is no longer needed remains reachable and is never GC'd, causing heap usage to grow indefinitely.

**Common causes in Node.js:**

```js
// 1. --- Accidental globals ---
function process(data) {
  leak = []; // No `const/let/var` → attaches to global object → never GC'd
  leak.push(data);
}

// 2. --- Closures capturing large objects ---
function setup() {
  const HUGE_BUFFER = Buffer.alloc(50 * 1024 * 1024); // 50MB
  return function handler(req, res) {
    // HUGE_BUFFER captured even if unused → lives as long as handler
    res.end('OK');
  };
}
// Fix: don't close over what you don't need; extract handler outside setup

// 3. --- Forgotten event listeners ---
class DataPoller {
  start() {
    process.on('exit', this.cleanup.bind(this)); // adds listener each call
    // If start() is called multiple times, listeners accumulate
  }
  stop() {
    process.removeListener('exit', this.cleanup.bind(this));
    // BUG: bind() creates a NEW function each time — removeListener won't match
  }
}
// Fix: store the bound reference
class FixedPoller {
  constructor() {
    this._cleanup = this.cleanup.bind(this); // store once
  }
  start()  { process.on('exit', this._cleanup); }
  stop()   { process.off('exit', this._cleanup); }
  cleanup() { /* ... */ }
}

// 4. --- Unbounded caches ---
const cache = new Map();
app.get('/data/:id', async (req, res) => {
  const { id } = req.params;
  if (!cache.has(id)) {
    cache.set(id, await db.getData(id)); // grows forever
  }
  res.json(cache.get(id));
});
// Fix: use LRU cache with size limit

// 5. --- Timers not cleared ---
function startPolling() {
  const interval = setInterval(async () => {
    await fetchData(); // holds reference to everything in scope
  }, 1000);
  // If startPolling() is called multiple times, multiple intervals pile up
  return interval; // caller must call clearInterval()
}

// 6. --- Promise chains that accumulate ---
async function processBatch(items) {
  const promises = items.map(item => heavyOperation(item));
  // If items grows unboundedly and promises are stored, memory leaks
}

// 7. --- Circular references in non-WeakMap structures ---
const nodes = new Map();
function addNode(id, parentId) {
  const node = { id, children: [] };
  if (parentId) {
    const parent = nodes.get(parentId);
    parent.children.push(node);
    node.parent = parent; // circular reference OK for GC, but must clear nodes Map
  }
  nodes.set(id, node);
}
// nodes Map keeps everything alive. Clear it when done.
```

**Identification tools:**

```bash
# 1. Monitor heap over time
node --inspect app.js
# Open chrome://inspect → take heap snapshots, compare allocations

# 2. Clinic.js (recommended for production diagnosis)
npx clinic heapprofiler -- node app.js

# 3. Built-in: track allocations
node --trace-gc --trace-gc-verbose app.js

# 4. In code: detect listener leak
process.setMaxListeners(20); // default is 10, warns if exceeded
```

```js
// Production monitoring pattern:
setInterval(() => {
  const mem = process.memoryUsage();
  if (mem.heapUsed > THRESHOLD) {
    logger.warn('High heap usage', {
      heapUsed: Math.round(mem.heapUsed / 1024 / 1024) + 'MB',
      rss: Math.round(mem.rss / 1024 / 1024) + 'MB',
    });
  }
}, 30_000);
```

> [!warning] EventEmitter listener leaks
> Node's EventEmitter warns when an emitter has > 10 listeners for one event. This is almost always a sign of a leak. Never ignore this warning.

> [!tip] Interview answer template
> "The most common Node.js memory leaks I've encountered are: unbounded caches (use LRU), event listeners added but never removed (store the bound reference, always call removeListener), closures capturing large scopes unnecessarily, and global variables created without `let/const/var`. To diagnose, I take heap snapshots with Chrome DevTools via `--inspect`, compare two snapshots to find what's accumulating, then look for unexpected retained paths in the retainer tree."

---

## 25. Template Literals and Tagged Templates

🟢 Easy

### Question
What are template literals? What are tagged template literals?

### Answer

**Template literals** are string literals delimited by backticks that support:
- Multi-line strings
- Embedded expressions via `${expression}`

**Tagged templates** call a function with the string parts and interpolated values, allowing custom processing.

```js
// --- Basic template literals ---
const name = 'Alice';
const age = 30;
const greeting = `Hello, ${name}! You are ${age} years old.`;

// Multi-line
const html = `
  <div>
    <h1>${name}</h1>
    <p>Age: ${age}</p>
  </div>
`;

// Expression
const result = `${2 + 2} is four`;
const call = `${fn()} returned`;

// Nested
const list = items.map(i => `<li>${i}</li>`).join('');
const ul = `<ul>${list}</ul>`;

// --- Tagged templates ---
function tag(strings, ...values) {
  // strings: array of string parts
  // values: array of interpolated values
  return strings.reduce((acc, str, i) => {
    return acc + str + (values[i] !== undefined ? values[i] : '');
  }, '');
}
tag`Hello, ${name}!`; // equivalent to tag(['Hello, ', '!'], name)

// --- SQL injection prevention ---
function sql(strings, ...values) {
  const query = strings.reduce((acc, str, i) => {
    if (i < values.length) {
      acc.params.push(values[i]);
      return { text: acc.text + str + `$${acc.params.length}`, params: acc.params };
    }
    return { text: acc.text + str, params: acc.params };
  }, { text: '', params: [] });
  return query;
}

const userId = 42;
const q = sql`SELECT * FROM users WHERE id = ${userId} AND active = ${true}`;
// { text: 'SELECT * FROM users WHERE id = $1 AND active = $2', params: [42, true] }
await db.query(q.text, q.params); // safe parameterized query

// --- HTML escaping ---
function safeHtml(strings, ...values) {
  const escape = str =>
    String(str)
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;');
  return strings.reduce((acc, str, i) =>
    acc + str + (values[i] !== undefined ? escape(values[i]) : ''), '');
}

const userInput = '<script>alert("xss")</script>';
const safe = safeHtml`<p>User said: ${userInput}</p>`;
// <p>User said: &lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;</p>
```

> [!tip] Interview answer template
> "Tagged template literals are a powerful but underused feature. I've used them for building safe SQL queries — the tag function collects values as parameters instead of interpolating them directly, preventing injection. Libraries like `graphql-tag` and styled-components rely heavily on this mechanism."

---

## 26. Optional Chaining and Nullish Coalescing

🟢 Easy

### Question
What are optional chaining (`?.`) and nullish coalescing (`??`)? How do they differ from traditional approaches?

### Answer

**Optional chaining (`?.`):** Short-circuits to `undefined` if the left side is `null` or `undefined`, instead of throwing.

**Nullish coalescing (`??`):** Returns the right-hand side only if the left side is `null` or `undefined` (not `0`, `''`, `false`).

```js
const user = {
  name: 'Alice',
  address: {
    city: 'NYC',
  },
  getScore: () => 95,
};

// --- Optional chaining ---
user?.address?.city;              // 'NYC'
user?.address?.zip;               // undefined (not throw)
user?.phone?.number;              // undefined (user.phone doesn't exist)
user?.getScore?.();               // 95
user?.missingMethod?.();          // undefined (not throw)

// Array element access:
const arr = null;
arr?.[0];                         // undefined

// vs old style:
const city = user && user.address && user.address.city;

// --- Nullish coalescing ---
const port = process.env.PORT ?? 3000;
// If PORT is undefined → 3000
// If PORT is '0' (string) → '0' (not 3000)

// vs ||  (OR):
const port2 = process.env.PORT || 3000;
// If PORT is '0' → 3000 (WRONG — '0' is falsy)
// If PORT is ''  → 3000 (WRONG — '' is falsy)
// || treats ALL falsy values as missing; ?? only treats null/undefined

// --- Nullish assignment (??=) ---
let config = { timeout: 0 };
config.timeout ??= 5000;  // 0 stays (not null/undefined)
config.retries ??= 3;     // 3 set (undefined → 3)

// --- Combining ---
const displayName = user?.profile?.displayName ?? user?.name ?? 'Anonymous';
const score = user?.stats?.score ?? 0;

// --- Node.js config pattern ---
function createDbConfig(options = {}) {
  return {
    host:     options.host     ?? 'localhost',
    port:     options.port     ?? 5432,
    database: options.database ?? 'mydb',
    ssl:      options.ssl      ?? false,
    poolSize: options.poolSize ?? 10,
  };
}
```

> [!tip] Interview answer template
> "The critical distinction between `??` and `||` trips up many candidates: `||` returns the right side for any falsy value including `0`, `''`, and `false`. `??` only returns the right side for `null` or `undefined`. This matters when `0` or empty string are valid values — e.g., a port number of `0` or a timeout of `0` should not be replaced by a default."

---

## 27. Modules

🟡 Medium

### Question
Explain JavaScript modules: CommonJS vs ES Modules, named vs default exports, and dynamic import.

### Answer

**CommonJS (CJS):** Node.js's original module system.
- `require()` — synchronous, returns cached module exports
- `module.exports` / `exports` — what the module exposes
- Evaluated at runtime, synchronous, no static analysis

**ES Modules (ESM):** The standard module system (ES2015+).
- `import` / `export` — static, async
- Live bindings: imported values reflect changes in the exporting module
- Tree-shakeable by bundlers
- Node.js supports ESM via `.mjs` or `"type": "module"` in package.json

```js
// --- CommonJS ---
// math.js
const PI = 3.14159;
function add(a, b) { return a + b; }
module.exports = { PI, add };

// app.js
const { PI, add } = require('./math');
const math = require('./math'); // same cached instance

// --- ES Modules ---
// math.mjs
export const PI = 3.14159;
export function add(a, b) { return a + b; }
export default class Calculator { /* ... */ }

// app.mjs
import Calculator, { PI, add } from './math.mjs';
import * as math from './math.mjs'; // namespace import

// Re-export:
export { add } from './math.mjs';
export * from './math.mjs';

// --- Dynamic import (both CJS and ESM) ---
// Lazy loading — returns a Promise
async function loadPlugin(name) {
  try {
    const module = await import(`./plugins/${name}.js`);
    return module.default;
  } catch (err) {
    console.error(`Plugin ${name} not found`);
    return null;
  }
}

// Conditional loading:
const { default: config } =
  process.env.NODE_ENV === 'production'
    ? await import('./config.prod.js')
    : await import('./config.dev.js');

// Code splitting in server-side rendering:
const heavy = await import('./heavy-computation.js');

// --- CJS vs ESM interop in Node.js ---
// CJS can require() CJS (sync)
// ESM can import CJS (CJS exports become default export)
// CJS can require() ESM since Node.js 22.12 / 20.19 (if no top-level await); otherwise use dynamic import
// ESM can import ESM

// package.json to use ESM:
// { "type": "module" }

// Mixed: .cjs for CommonJS files, .mjs for ESM files

// --- Named vs default export best practices ---
// Named exports → easier to tree-shake, better IDE autocomplete
// Default exports → cleaner for single-class/function modules
// Avoid: export default { a, b, c } — breaks tree-shaking
```

> [!important] CJS `require()` caches modules
> The first `require('./module')` executes the file and caches the result. Subsequent calls return the cache without re-executing. This means circular dependencies can receive incomplete exports. Use lazy `require()` or restructure to avoid cycles.

> [!tip] Interview answer template
> "In modern Node.js projects I prefer ES Modules for new code — they support tree-shaking, have cleaner syntax, and align with browser JS. For Node.js libraries I still often use CJS for maximum compatibility. The key practical difference: CJS `require()` is synchronous and cached; ESM `import` is static and resolved before execution. When I need to load a module conditionally at runtime — say, a feature-flagged heavy dependency — I use dynamic `import()` which works in both systems."

---

## 28. JSON.stringify / JSON.parse Edge Cases

🟡 Medium

### Question
What are the edge cases and gotchas of JSON.stringify and JSON.parse?

### Answer

```js
// --- Values not serialized by JSON ---
JSON.stringify(undefined);         // undefined (not 'undefined'!)
JSON.stringify(function(){});      // undefined
JSON.stringify(Symbol('x'));       // undefined

// In objects: keys with these values are OMITTED
JSON.stringify({ a: 1, b: undefined, c: function(){} }); // '{"a":1}'

// In arrays: replaced with null
JSON.stringify([1, undefined, function(){}, 3]); // '[1,null,null,3]'

// --- Special values ---
JSON.stringify(NaN);               // 'null'
JSON.stringify(Infinity);          // 'null'
JSON.stringify(-Infinity);         // 'null'
JSON.stringify(null);              // 'null'

// --- Circular references → throws ---
const obj = {};
obj.self = obj;
JSON.stringify(obj); // TypeError: Converting circular structure to JSON

// Fix with replacer:
function safeStringify(obj) {
  const seen = new WeakSet();
  return JSON.stringify(obj, (key, value) => {
    if (typeof value === 'object' && value !== null) {
      if (seen.has(value)) return '[Circular]';
      seen.add(value);
    }
    return value;
  });
}

// --- toJSON() method ---
class Timestamp {
  constructor(date) { this.date = date; }
  toJSON() { return this.date.toISOString(); } // custom serialization
}
JSON.stringify(new Timestamp(new Date())); // '"2024-01-15T10:30:00.000Z"'

// --- Replacer (filter / transform during stringify) ---
const data = { name: 'Alice', password: 'secret', age: 30 };

// Array replacer — whitelist keys:
JSON.stringify(data, ['name', 'age']); // '{"name":"Alice","age":30}'

// Function replacer:
JSON.stringify(data, (key, val) => {
  if (key === 'password') return undefined; // omit
  return val;
});

// --- Reviver (transform during parse) ---
const json = '{"name":"Alice","birthDate":"1994-03-15T00:00:00.000Z","count":"42"}';
const parsed = JSON.parse(json, (key, value) => {
  if (key === 'birthDate') return new Date(value); // restore Date
  if (key === 'count')     return Number(value);   // coerce string to number
  return value;
});

// --- Pretty printing ---
JSON.stringify({ a: 1, b: [1, 2, 3] }, null, 2);
// {
//   "a": 1,
//   "b": [
//     1, 2, 3
//   ]
// }

// --- Performance: large payloads ---
// JSON.stringify on very large objects blocks the event loop
// Use streaming alternatives: fast-json-stringify, json-stream-stringify

// --- BigInt throws ---
JSON.stringify(42n); // TypeError: Do not know how to serialize a BigInt
// Fix:
JSON.stringify({ n: 42n }, (_, v) => typeof v === 'bigint' ? v.toString() : v);
```

> [!tip] Interview answer template
> "The most common JSON gotchas: `undefined`, functions, and Symbols are silently dropped from objects and replaced with `null` in arrays. Circular references throw synchronously. Dates are serialized as strings but not automatically revived — use a reviver function if you need them back as `Date` objects. For high-throughput Node.js APIs I use `fast-json-stringify` with a schema, which is 2-5x faster than native `JSON.stringify`."

> [!warning] `JSON.parse()` returns `any` — validate at the boundary
> `JSON.parse()` is typed `any`; TypeScript cannot guarantee the runtime shape matches your interface. Untrusted JSON — request bodies, external API responses, queue/message payloads — must be **validated at the boundary** with a schema validator (Zod, Joi, class-validator) or hand-written type guards before you trust it. A cast like `JSON.parse(body) as User` is a lie, not a check. See the validation/type-guard patterns in [[typescript#Q5 — Type Guards]].

---

## 29. Regular Expressions Basics

🟡 Medium

### Question
What are the key regular expression concepts and common patterns in Node.js backend code?

### Answer

```js
// --- Creating regexes ---
const re1 = /pattern/flags;   // literal (compiled at parse time)
const re2 = new RegExp('pattern', 'flags'); // constructor (dynamic)

// --- Flags ---
// i — case insensitive
// g — global (find all matches)
// m — multiline (^ and $ match line start/end)
// s — dotAll (. matches newlines)
// u — unicode mode
// d — generate indices for substrings (ES2022)

// --- Methods ---
const str = 'Hello, World! hello again';

// test — boolean check
/hello/i.test(str);           // true

// match — returns array or null
str.match(/hello/i);          // ['Hello', index: 0, ...]
str.match(/hello/gi);         // ['Hello', 'hello']  — with g flag

// matchAll — iterator of all matches (requires g flag)
for (const match of str.matchAll(/hello/gi)) {
  console.log(match[0], match.index);
}

// replace / replaceAll
'foo bar foo'.replace(/foo/, 'baz');     // 'baz bar foo' (first only)
'foo bar foo'.replace(/foo/g, 'baz');    // 'baz bar baz'
'foo bar foo'.replaceAll('foo', 'baz');  // 'baz bar baz'

// Replace with function:
'hello world'.replace(/\b\w/g, c => c.toUpperCase()); // 'Hello World'

// --- Capture groups ---
const dateStr = '2024-03-15';
const match = dateStr.match(/(\d{4})-(\d{2})-(\d{2})/);
// match[1]='2024', match[2]='03', match[3]='15'

// Named capture groups (ES2018):
const { groups: { year, month, day } } =
  dateStr.match(/(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/);

// --- Non-capturing group ---
/(?:foo|bar)+/.test('foobar'); // group without capturing

// --- Lookahead / lookbehind ---
'foo123'.match(/foo(?=\d+)/);   // lookahead:  'foo' followed by digits
'foo123'.match(/(?<=foo)\d+/);  // lookbehind: digits preceded by 'foo'

// --- Common patterns in Node.js ---

// Email validation (simplified)
const emailRe = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

// UUID v4
const uuidRe = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;

// Sanitize path traversal
const safePath = input.replace(/\.\.\//g, '');

// Parse query string manually
const parseKV = str =>
  Object.fromEntries(
    str.split('&').map(pair => pair.split('=').map(decodeURIComponent))
  );

// Extract numbers from string
'abc 42 def 100'.match(/\d+/g)?.map(Number); // [42, 100]

// --- Performance gotchas ---
// 1. Catastrophic backtracking — avoid (a+)+ style nested quantifiers on untrusted input
// 2. Re-creating regex in a loop (use literal or cache):
const validations = inputs.map(s => /^\d+$/.test(s)); // literal is reused OK

// 3. Global regex retains lastIndex — reset before reuse:
const re = /\d+/g;
re.test('abc 42');  // true — lastIndex = 6
re.test('abc 42');  // false — starts searching from index 6!
re.lastIndex = 0;   // reset
```

> [!warning] ReDoS (Regular Expression Denial of Service)
> In Node.js servers, never apply user-supplied or unchecked complex regex patterns to user-supplied input without sanitization. Patterns with exponential backtracking can hang the event loop for seconds. Use a timeout or a safe regex library.

> [!tip] Interview answer template
> "For Node.js backends, I use regex for input validation, log parsing, and light text processing. Key practices: prefer named capture groups for readability, avoid nested quantifiers on untrusted input (ReDoS risk), and be aware that global regex literals retain `lastIndex` state between `test()` calls which causes subtle bugs."

---

## 30. Date Handling Pitfalls

🟡 Medium

### Question
What are the most common pitfalls when working with dates in JavaScript/Node.js?

### Answer

JavaScript's built-in `Date` is notoriously problematic. Here are the main pitfalls and how to handle them.

```js
// --- 1. String parsing is inconsistent ---
new Date('2024-03-15');        // UTC midnight (ISO 8601 date-only → UTC)
new Date('2024-03-15T00:00'); // LOCAL midnight (ISO with time, no Z → local)
new Date('03/15/2024');        // Implementation-defined — avoid!
new Date('March 15 2024');     // Parsed by browser; may differ in Node

// Safe: always use ISO 8601 with explicit timezone
new Date('2024-03-15T00:00:00Z');     // UTC explicitly
new Date('2024-03-15T00:00:00+02:00'); // explicit offset

// --- 2. Date is always in UTC internally, displayed in local time ---
const d = new Date('2024-03-15T00:00:00Z');
d.getMonth();       // local month — depends on system timezone!
d.getUTCMonth();    // 2 (0-indexed) — always UTC

// In Node.js servers: always use UTC methods or an explicit timezone library
// Set TZ env var for consistency:
// TZ=UTC node app.js

// --- 3. Month is 0-indexed (!) ---
new Date(2024, 0, 1);  // January 1, 2024 — month 0 = January
new Date(2024, 11, 31); // December 31 — month 11 = December

// --- 4. Date arithmetic pitfalls ---
const start = new Date('2024-01-31');
start.setMonth(start.getMonth() + 1); // → March 2! (Feb has 29 days in 2024 — overflow)

// Safe arithmetic: use timestamps
const MS_PER_DAY = 24 * 60 * 60 * 1000;
const tomorrow = new Date(Date.now() + MS_PER_DAY);

// --- 5. DST (Daylight Saving Time) bugs ---
// In timezones with DST, not every day has 24 hours
// Adding 24*60*60*1000 to midnight can skip or repeat an hour
// Solution: use a library (Temporal API or date-fns/Luxon) for calendar arithmetic

// --- 6. Mutation ---
const d1 = new Date('2024-01-01');
const d2 = d1;           // same reference!
d2.setFullYear(2025);    // mutates d1 too

// Clone properly:
const d3 = new Date(d1.getTime()); // or new Date(d1)

// --- 7. Comparison ---
const a = new Date('2024-01-01');
const b = new Date('2024-01-01');
a === b;      // false — different objects
a == b;       // false — reference comparison
a < b;        // false — coerced to number (timestamp), works for < > <=  >=
+a === +b;    // true — compare timestamps
a.getTime() === b.getTime(); // true — explicit, preferred

// --- 8. toISOString vs toJSON ---
const d = new Date();
d.toISOString(); // '2024-03-15T10:30:00.000Z' — always UTC
d.toJSON();      // same as toISOString()
d.toString();    // local timezone string — do NOT use for storage/API

// --- Best practices ---
// Store dates as UTC ISO strings or Unix timestamps (numbers)
// Use Temporal API (stage 3) or Luxon/date-fns for complex date math
// Always specify timezone explicitly in applications

// Temporal API (future, but available via polyfill):
// const now = Temporal.Now.plainDateTimeISO('Europe/London');

// date-fns (functional, tree-shakeable):
import { addMonths, format, parseISO } from 'date-fns';
import { toZonedTime, fromZonedTime } from 'date-fns-tz';

const userLocalTime = toZonedTime(new Date(), 'America/New_York');
const formatted = format(userLocalTime, 'yyyy-MM-dd HH:mm:ss zzz');
```

> [!warning] TZ in Node.js containers
> In Docker containers, the default timezone is often UTC. In bare-metal or some cloud environments it may be the host's local timezone. Always set `TZ=UTC` in your Node.js service environment or use `d.getUTC*()` methods to ensure consistent behavior regardless of deployment environment.

> [!tip] Interview answer template
> "The biggest Date pitfalls: ISO date-only strings are parsed as UTC but date-time strings without a timezone are parsed as local time; months are 0-indexed; `Date` objects are mutable; and comparison with `===` compares references not values. For any non-trivial date work in Node.js — timezone conversions, calendar arithmetic, DST-aware operations — I use `date-fns` or `Luxon`, and I store all dates as UTC ISO strings or Unix timestamps."

---

## 31. Money & Floating-Point Precision

🔴 High priority

### Question
Why should you never store money as a `Number`? What is `0.1 + 0.2`, and how do you handle money math correctly?

### Answer

JS numbers are **IEEE 754 double-precision floats**. `0.1` and `0.2` have no exact binary representation (the way `1/3` has no exact decimal), so each is stored as the nearest representable value and their **sum rounds** to something slightly off:

```js
0.1 + 0.2;              // 0.30000000000000004
0.1 + 0.2 === 0.3;      // false
```

**Consequence:** NEVER represent money as a floating `Number`. The tiny errors accumulate over many operations — catastrophic in fintech, iGaming, and payments where a ledger must balance to the cent.

**Solutions (trade-offs):**

| Approach | How | Trade-off |
|----------|-----|-----------|
| Integer minor units | Store cents/satoshi as integers (`$10.50 → 1050`) | Simplest, exact for `+`/`−`; **you** manage the scale; division/percentages still need rounding care |
| Decimal library | `decimal.js`, `bignumber.js`, `big.js` — arbitrary-precision decimal | Exact for all ops including division; extra dependency, slower than native |
| Strings at the boundary | Payment APIs send/receive integer cents or decimal strings | Parse straight into a Decimal/integer — never `parseFloat` (that re-introduces the float) |

```js
// Decimal library — exact
const Decimal = require('decimal.js');
new Decimal('0.1').plus('0.2').equals('0.3'); // true

// Integer minor units — exact for + / −
const priceCents = 1050;        // $10.50
const total = priceCents * 3;   // 3150 → $31.50

// Boundary: Stripe sends amounts as integer cents, never floats
// { "amount": 3150, "currency": "usd" }  →  keep as integer, don't parseFloat
```

> [!warning] `toFixed()` is not a fix
> `(0.1 + 0.2).toFixed(2)` → `'0.30'` only *displays* a rounded value — the underlying number is still the lossy float, and `toFixed` itself rounds. It is display-only and never a substitute for correct money math.

> [!tip] Interview answer template
> "If asked 'what is `0.1 + 0.2`?' the answer is `0.30000000000000004` — IEEE 754 doubles can't represent 0.1 or 0.2 exactly, so the sum rounds. The immediate point is that this is why you never store money as a `Number`: use integer minor units (cents) for simple cases, a decimal library like `decimal.js` when you need division or percentages, and parse payment amounts from integers/strings at the API boundary, never `parseFloat`."

Related: the `Money` value object in [[architecture#Domain-Driven Design (DDD)]], and the IEEE 754 explanation in [[data-representation#Floating point — why 0.1 + 0.2 isn't 0.3]].

---

## 32. Array → Map/Set for O(1) Lookups

🔴 High priority

### Question
A lookup over hundreds of thousands of records is slow. How do you speed it up?

### Answer

Searching an array with `.find()`, `.includes()`, or `.indexOf()` is **O(n)** — it scans from the start. Doing that *inside a loop* is **O(n²)**, which falls over on large inputs. This is a classic interview optimization prompt ("this is slow on hundreds of thousands of records — speed it up").

**Fix:** build a `Map` (or `Set`, or plain object) keyed by the lookup field **once** (O(n)), then each lookup is **O(1)**.

```js
// --- SLOW: nested-loop join — O(n · m) ---
function attachOrders(users, orders) {
  return users.map(u => ({
    ...u,
    orders: orders.filter(o => o.userId === u.id), // O(m) per user → O(n·m)
  }));
}

// --- FAST: index once, then single pass — O(n + m) ---
function attachOrdersFast(users, orders) {
  const ordersByUser = new Map();            // build index: O(m)
  for (const o of orders) {
    if (!ordersByUser.has(o.userId)) ordersByUser.set(o.userId, []);
    ordersByUser.get(o.userId).push(o);
  }
  return users.map(u => ({                   // O(n), each .get() is O(1)
    ...u,
    orders: ordersByUser.get(u.id) ?? [],
  }));
}

// --- Set for membership tests + de-duplication ---
const banned = new Set(bannedIds);           // build once: O(n)
users.filter(u => !banned.has(u.id));        // O(1) per check — not .includes()
```

Use a **`Set`** for membership tests and de-duplication; use a **`Map`** when you need the associated value/object back for each key.

> [!tip] The general pattern
> If you're calling `.find()` / `.includes()` / `.indexOf()` inside a loop, you almost certainly want a `Map`/`Set` index built once outside the loop. You trade a little memory to turn O(n²) into O(n).

---

*Generated: 2026-03-21 | [[_Справочник/backend/README]] | [[_Справочник/backend/interview/]]*
