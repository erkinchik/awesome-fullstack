> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 JavaScript]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# JavaScript Interview Prep (Frontend-Focused)

> **Covers:** Core JavaScript + Async JavaScript
> **Focus:** Browser environment, DOM APIs, frontend patterns
> **Total questions:** 36 (30 JS + 6 Async)

---

## Table of Contents

### Core JavaScript

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#1. var vs let vs const\|var vs let vs const]] | 🟢 Easy |
| 2 | [[#2. "use strict"\|"use strict"]] | 🟡 Medium |
| 3 | [[#3. Event Bubbling and Capturing\|Event Bubbling and Capturing]] | 🟡 Medium |
| 4 | [[#4. Data Types in JavaScript\|Data Types in JavaScript]] | 🟢 Easy |
| 5 | [[#5. Primitive vs Reference Types\|Primitive vs Reference Types]] | 🟡 Medium |
| 6 | [[#6. Falsy Values\|Falsy Values]] | 🟢 Easy |
| 7 | [[#7. == vs ===\|== vs ===]] | 🟢 Easy |
| 8 | [[#8. null vs undefined\|null vs undefined]] | 🟢 Easy |
| 9 | [[#9. Types of Functions\|Types of Functions]] | 🟡 Medium |
| 10 | [[#10. Hoisting\|Hoisting]] | 🟡 Medium |
| 11 | [[#11. ES6+ Changes\|ES6+ Changes]] | 🟡 Medium |
| 12 | [[#12. Closures\|Closures]] | 🟡 Medium |
| 13 | [[#13. Arrow Function Features\|Arrow Function Features]] | 🔴 Hard |
| 14 | [[#14. Arrow Functions vs Regular Functions\|Arrow Functions vs Regular Functions]] | 🔴 Hard |
| 15 | [[#15. The "this" Keyword — 5 Contexts\|The "this" Keyword — 5 Contexts]] | 🔴 Hard |
| 16 | [[#16. Changing Context — call, apply, bind\|Changing Context — call, apply, bind]] | 🟢 Easy |
| 17 | [[#17. Array Methods\|Array Methods]] | 🟡 Medium |
| 18 | [[#18. find() vs some() vs every()\|find() vs some() vs every()]] | 🟢 Easy |
| 19 | [[#19. String Methods\|String Methods]] | 🟢 Easy |
| 20 | [[#20. Three Types of Scope\|Three Types of Scope]] | 🔴 Hard |
| 21 | [[#21. sort() Method Features\|sort() Method Features]] | 🟡 Medium |
| 22 | [[#22. Prototypes in JavaScript\|Prototypes in JavaScript]] | 🔴 Hard |
| 23 | [[#23. Shallow vs Deep Copy\|Shallow vs Deep Copy]] | 🔴 Hard |
| 24 | [[#24. Map() vs Object\|Map() vs Object]] | 🔴 Hard |
| 25 | [[#25. Set() vs Array\|Set() vs Array]] | 🟢 Easy |
| 26 | [[#26. Set vs WeakSet\|Set vs WeakSet]] | 🔴 Hard |
| 27 | [[#27. Error Handling — try/catch/finally\|Error Handling — try/catch/finally]] | 🟡 Medium |
| 28 | [[#28. Optional Chaining\|Optional Chaining]] | 🟢 Easy |
| 29 | [[#29. Nullish Coalescing Operator\|Nullish Coalescing Operator]] | 🟡 Medium |
| 30 | [[#30. Decorators in JavaScript\|Decorators in JavaScript]] | 🔴 Hard |

### Async JavaScript

| # | Topic | Difficulty |
|---|-------|------------|
| 31 | [[#31. Event Loop in JavaScript\|Event Loop in JavaScript]] | 🔴 Hard |
| 32 | [[#32. Microtasks vs Macrotasks\|Microtasks vs Macrotasks]] | 🟢 Easy |
| 33 | [[#33. Promise / then() / catch() / async await\|Promise / async await]] | 🟡 Medium |
| 34 | [[#34. Promise.all, Promise.race, Promise.any\|Promise.all, Promise.race, Promise.any]] | 🟡 Medium |
| 35 | [[#35. Error Handling with Promises\|Error Handling with Promises]] | 🟡 Medium |
| 36 | [[#36. Callback Hell\|Callback Hell]] | 🟢 Easy |

---

## 1. var vs let vs const

> 🟢 Easy | [Read more](https://doka.guide/js/var-let/)

### Core Answer

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function / Global | Block | Block |
| Hoisting | Yes (initialized as `undefined`) | Yes (TDZ — not accessible) | Yes (TDZ — not accessible) |
| Re-declaration | Allowed | Not allowed | Not allowed |
| Re-assignment | Allowed | Allowed | Not allowed |
| Attached to `window` | Yes (global) | No | No |

**Temporal Dead Zone (TDZ):** The period between the start of a block scope and the variable's declaration line. Accessing a `let` or `const` variable in the TDZ throws a `ReferenceError`.

```js
// var — function scoped, hoisted as undefined
function example() {
  console.log(x); // undefined (hoisted)
  var x = 10;
  if (true) {
    var x = 20; // same variable! overwrites
  }
  console.log(x); // 20
}

// let — block scoped, TDZ
function example2() {
  // console.log(y); // ReferenceError: Cannot access 'y' before initialization
  let y = 10;
  if (true) {
    let y = 20; // different variable
    console.log(y); // 20
  }
  console.log(y); // 10
}

// const — must be initialized, cannot be reassigned
const PI = 3.14;
// PI = 3; // TypeError: Assignment to constant variable

// BUT: const objects/arrays are mutable
const user = { name: 'Alice' };
user.name = 'Bob'; // OK — mutating the object, not reassigning the binding
user.age = 30;     // OK
// user = {};      // TypeError — reassignment not allowed
```

> [!tip] Frontend relevance
> In event handlers and loops, `var` in a classic `for` loop shares the same binding across all iterations — a well-known bug. `let` creates a fresh binding per iteration.
> ```js
> // Bug with var
> for (var i = 0; i < 3; i++) {
>   setTimeout(() => console.log(i), 100); // prints 3, 3, 3
> }
> // Fixed with let
> for (let i = 0; i < 3; i++) {
>   setTimeout(() => console.log(i), 100); // prints 0, 1, 2
> }
> ```

> [!info] Interview Answer Template
> "`var` is function-scoped and hoisted as `undefined`, which causes classic bugs like the loop-setTimeout problem. `let` and `const` are block-scoped and sit in the Temporal Dead Zone until their declaration — accessing them before that throws a `ReferenceError`. `const` additionally prevents reassignment of the binding, but the value itself (like an object) can still be mutated. In modern JS I default to `const`, use `let` when re-assignment is needed, and avoid `var` entirely."

---

## 2. "use strict"

> 🟡 Medium

### Core Answer

`"use strict"` activates **strict mode** — a restricted variant of JavaScript that opts out of "sloppy mode" behaviors. It can be placed at the top of a file or a function.

**What it changes:**
- Undeclared variables throw a `ReferenceError` instead of silently creating globals
- Deleting non-deletable properties throws a `TypeError`
- Duplicate parameter names are forbidden
- `this` inside a plain function call is `undefined` (not `window`)
- `eval` and `arguments` cannot be used as identifiers
- `with` statement is forbidden
- Writing to read-only/non-writable properties throws an error

```js
"use strict";

// 1. No accidental globals
x = 10; // ReferenceError: x is not defined

// 2. this in plain function call is undefined
function show() {
  console.log(this); // undefined (in sloppy mode: window)
}
show();

// 3. Duplicate parameter names
// function bad(a, a) {} // SyntaxError

// 4. Delete non-configurable
const obj = {};
Object.defineProperty(obj, 'prop', { value: 1, configurable: false });
// delete obj.prop; // TypeError
```

> [!tip] Frontend relevance
> ES modules (`type="module"` scripts) and class bodies are **always in strict mode** — you don't need the directive. In bundled frontend code (Webpack, Vite), strict mode is typically enabled automatically.

> [!warning] Gotcha
> Placing `"use strict"` inside a function only activates it for that function and its children. Placing it at the file top affects the whole file.

> [!info] Interview Answer Template
> "Strict mode is activated with `'use strict'` and changes several unsafe behaviors: undeclared variables throw errors, `this` in plain function calls is `undefined` instead of the global object, duplicate parameter names are banned, and writes to read-only properties throw. In modern frontend work it matters less because ES modules and class bodies are always strict by default, and bundlers enable it automatically."

---

## 3. Event Bubbling and Capturing

> 🟡 Medium | [Read more](https://javascript.info/bubbling-and-capturing)

### Core Answer

When an event fires on a DOM element, it travels through **three phases**:

```
┌─────────────────────────────────────────────────┐
│               Event Propagation                  │
│                                                   │
│  document                                         │
│    │  ▲                                           │
│    │  │                                           │
│  <html>                                           │
│    │  ▲                                           │
│    ▼  │                                           │
│  <body>       Phase 1: CAPTURING (top → target)  │
│    │  ▲        Phase 2: TARGET (event fires)      │
│    ▼  │        Phase 3: BUBBLING (target → top)  │
│  <div>                                            │
│    │  ▲                                           │
│    ▼  │                                           │
│  <button>  ← TARGET                              │
└─────────────────────────────────────────────────┘
```

| Phase | Direction | Default in `addEventListener` |
|---|---|---|
| Capturing | document → target | No (must pass `true`) |
| Target | At the element itself | Both handlers fire |
| Bubbling | target → document | Yes |

```js
const outer = document.getElementById('outer');
const inner = document.getElementById('inner');

// Bubbling listener (default, 3rd arg false or omitted)
outer.addEventListener('click', () => console.log('outer bubble'));
inner.addEventListener('click', () => console.log('inner bubble'));

// Capturing listener (3rd arg = true)
outer.addEventListener('click', () => console.log('outer capture'), true);

// Click on inner:
// 1. "outer capture"  (capturing phase)
// 2. "inner bubble"   (target phase)
// 3. "outer bubble"   (bubbling phase)

// Stop bubbling
inner.addEventListener('click', (e) => {
  e.stopPropagation(); // prevents event from reaching outer
});

// Event delegation — attach one listener to a parent
document.getElementById('list').addEventListener('click', (e) => {
  if (e.target.matches('li')) {
    console.log('Clicked item:', e.target.textContent);
  }
});
```

> [!tip] Frontend relevance — Event Delegation
> Instead of attaching listeners to 100 list items, attach one to the parent. This is more performant and works for dynamically added elements. React's synthetic event system uses delegation internally (events attached to the root, not individual nodes).

> [!warning] Gotcha
> `stopPropagation()` stops the event from moving up/down. `preventDefault()` cancels the browser's default action (like following a link) but does NOT stop propagation. `stopImmediatePropagation()` stops other listeners on the same element too.

> [!info] Interview Answer Template
> "Event propagation has three phases: capturing (document down to target), target (the element itself), and bubbling (back up to document). By default, `addEventListener` uses the bubbling phase. You opt into capturing by passing `true` as the third argument. `stopPropagation()` halts the journey at that point. The practical application is event delegation — attaching a single listener to a parent instead of many listeners to children, which is more memory-efficient and handles dynamic elements automatically."

---

## 4. Data Types in JavaScript

> 🟢 Easy | [Read more](https://javascript.info/types)

### Core Answer

JavaScript has **8 data types** — 7 primitives + 1 object type.

| Type | Example | `typeof` result |
|---|---|---|
| `number` | `42`, `3.14`, `NaN`, `Infinity` | `"number"` |
| `bigint` | `9007199254740991n` | `"bigint"` |
| `string` | `"hello"` | `"string"` |
| `boolean` | `true`, `false` | `"boolean"` |
| `null` | `null` | `"object"` ⚠️ (historical bug) |
| `undefined` | `undefined` | `"undefined"` |
| `symbol` | `Symbol('id')` | `"symbol"` |
| `object` | `{}`, `[]`, `function` | `"object"` / `"function"` |

```js
// Checking types
typeof 42          // "number"
typeof "hello"     // "string"
typeof true        // "boolean"
typeof undefined   // "undefined"
typeof null        // "object" — famous JS quirk
typeof {}          // "object"
typeof []          // "object"
typeof function(){} // "function"
typeof Symbol()    // "symbol"
typeof 42n         // "bigint"

// Better checks for null and arrays
null === null           // true
Array.isArray([])       // true
value instanceof Array  // true (doesn't work across iframes)

// NaN is the only value not equal to itself
NaN === NaN   // false
Number.isNaN(NaN) // true — preferred over global isNaN()
```

> [!tip] Frontend relevance
> `typeof null === "object"` is a historic bug but important to know. Always use explicit `=== null` checks for null. When working with DOM APIs, `document.getElementById('missing')` returns `null`, not `undefined`.

> [!info] Interview Answer Template
> "JavaScript has 7 primitive types — number, bigint, string, boolean, null, undefined, symbol — plus object. Everything that isn't a primitive is an object, including arrays and functions. The classic gotcha is `typeof null === 'object'`, which is a legacy bug from 1995. To reliably check for null, use strict equality: `value === null`."

---

## 5. Primitive vs Reference Types

> 🟡 Medium

### Core Answer

**Primitives** are stored and passed **by value**. **Objects** (including arrays and functions) are stored by value too, but that value is a **reference** (memory address) to the actual data on the heap.

```
Stack (primitives)      Heap (objects)
┌──────────────┐        ┌─────────────────┐
│ a = 5        │        │ { name: 'Alice' }│ ← address 0x001
│ b = 5        │        │                 │
│ obj1 = 0x001 │───────▶│                 │
│ obj2 = 0x001 │───────▶│                 │
└──────────────┘        └─────────────────┘
```

```js
// Primitives — copied by value
let a = 5;
let b = a;
b = 10;
console.log(a); // 5 — unchanged

// Objects — copied by reference
let obj1 = { name: 'Alice' };
let obj2 = obj1; // same reference
obj2.name = 'Bob';
console.log(obj1.name); // 'Bob' — obj1 is affected!

// Functions receive primitives by value
function increment(n) {
  n++;
}
let count = 0;
increment(count);
console.log(count); // 0 — unchanged

// Functions receive objects by reference
function rename(person) {
  person.name = 'Carol'; // mutates the original
}
let user = { name: 'Alice' };
rename(user);
console.log(user.name); // 'Carol'
```

> [!tip] Frontend relevance
> React's reconciliation relies on reference equality. If you mutate state directly instead of creating a new object/array, React won't detect the change because the reference is the same. This is why `setState` and hooks always require new references.
> ```js
> // Wrong — React won't re-render
> state.items.push(newItem);
> setState(state);
>
> // Correct — new array reference
> setState({ ...state, items: [...state.items, newItem] });
> ```

> [!info] Interview Answer Template
> "Primitives are copied by value — assigning or passing them creates an independent copy. Objects are stored on the heap and variables hold a reference (a pointer) to that location. Copying an object variable just copies the reference, so both variables point to the same data. This is critical in React: mutating an object directly won't trigger a re-render because the reference hasn't changed."

---

## 6. Falsy Values

> 🟢 Easy

### Core Answer

In boolean contexts, these **8 values** are falsy — everything else is truthy.

| Falsy Value | Notes |
|---|---|
| `false` | Boolean false |
| `0` | Zero |
| `-0` | Negative zero |
| `0n` | BigInt zero |
| `""` | Empty string (single, double, or template) |
| `null` | Absence of value |
| `undefined` | Uninitialized |
| `NaN` | Not a Number |

```js
// Checking falsiness
if (!value) { /* value is falsy */ }
Boolean(0)         // false
Boolean("")        // false
Boolean(null)      // false
Boolean(undefined) // false
Boolean(NaN)       // false

// Truthy surprises
Boolean([])        // true  — empty array is truthy!
Boolean({})        // true  — empty object is truthy!
Boolean("0")       // true  — non-empty string
Boolean("false")   // true  — non-empty string

// Common patterns in frontend
const name = user.name || 'Anonymous';  // fallback for falsy
const count = data?.items?.length ?? 0; // nullish coalescing (better)

// Gotcha: 0 is falsy, so || fails for valid zero values
const price = 0;
console.log(price || 'free');  // 'free' — wrong if 0 is valid!
console.log(price ?? 'free');  // 0 — use ?? for null/undefined only
```

> [!warning] Common bug
> `[]` and `{}` are truthy. Many developers assume empty collections are falsy — they are not. Always use `.length` to check arrays: `if (arr.length)`.

> [!info] Interview Answer Template
> "There are 8 falsy values: `false`, `0`, `-0`, `0n`, empty string, `null`, `undefined`, and `NaN`. Everything else is truthy — including empty arrays and empty objects. A common bug is using `||` as a fallback when the valid value could be `0` or empty string; in that case `??` (nullish coalescing) is safer since it only falls back on `null` and `undefined`."

---

## 7. == vs ===

> 🟢 Easy

### Core Answer

`==` performs **abstract (loose) equality** — it coerces types before comparing. `===` performs **strict equality** — types must match, no coercion.

```js
// === strict — no coercion
1 === 1       // true
1 === "1"     // false — different types
null === null // true
null === undefined // false

// == loose — type coercion
1 == "1"      // true — string coerced to number
0 == false    // true — both become 0
null == undefined // true — special rule
null == 0     // false — null only equals undefined
NaN == NaN    // false — NaN is never equal to anything

// Coercion rules for ==
// 1. null and undefined only equal each other
// 2. Number vs String: string is converted to number
// 3. Boolean vs anything: boolean converted to number first
// 4. Object vs primitive: object is converted via valueOf/toString

// Common traps
"" == false  // true  (both become 0)
"0" == false // true  ("0" → 0, false → 0)
[] == false  // true  ([] → "" → 0, false → 0)
[] == ![]    // true  (one of the strangest JS quirks)
```

> [!tip] Best practice
> Use `===` everywhere. The only legitimate use of `==` is `value == null`, which is a concise way to check for both `null` and `undefined` simultaneously (often used in utility libraries).

> [!info] Interview Answer Template
> "`===` checks both value and type with no coercion — `1 === '1'` is false. `==` applies type coercion first, leading to surprising results like `[] == false` being true. The only case where `==` is intentionally useful is `value == null`, which catches both `null` and `undefined` in one check. Otherwise, always prefer `===`."

---

## 8. null vs undefined

> 🟢 Easy

### Core Answer

| | `null` | `undefined` |
|---|---|---|
| Meaning | Intentional absence of a value | Uninitialized / missing |
| Set by | Developer explicitly | JavaScript engine |
| `typeof` | `"object"` (bug) | `"undefined"` |
| In JSON | Serialized as `null` | **Omitted** from JSON |
| Default params | Does NOT trigger default | Triggers default |

```js
// undefined — automatically assigned
let x;
console.log(x);           // undefined
console.log(obj.missing); // undefined
function greet(name) {
  console.log(name);      // undefined if not passed
}

// null — intentionally set
let user = null; // "no user yet"

// Default parameter behavior
function greet(name = 'World') {
  return `Hello, ${name}!`;
}
greet(undefined); // "Hello, World!" — default triggers
greet(null);      // "Hello, null!"  — default does NOT trigger

// JSON serialization
JSON.stringify({ a: null, b: undefined }); // '{"a":null}' — b is omitted

// Equality
null == undefined  // true (loose)
null === undefined // false (strict)

// Checking for both
if (value == null) { /* catches null AND undefined */ }
if (value === null || value === undefined) { /* explicit */ }
```

> [!tip] Frontend relevance
> APIs often return `null` for "resource not found" (e.g., `getElementById` returns `null`). JavaScript itself uses `undefined` for unset variables and missing object properties. This distinction matters when sending data to a server: `undefined` fields are dropped from JSON, `null` fields are included.

> [!info] Interview Answer Template
> "`undefined` means a variable has been declared but not assigned, or a property doesn't exist — the engine sets it automatically. `null` is explicitly assigned by a developer to mean 'no value here'. Key differences: default parameters are triggered by `undefined` but not `null`; `JSON.stringify` omits `undefined` but preserves `null`; `typeof null` is `'object'` — a historic bug. Use `=== null` or `=== undefined` for precise checks, or `== null` to catch both."

---

## 9. Types of Functions

> 🟡 Medium

### Core Answer

JavaScript has multiple ways to define functions, each with different behavior.

```js
// 1. Function Declaration
// — Hoisted completely (name + body)
// — Has its own `this`
// — Has `arguments` object
function greet(name) {
  return `Hello, ${name}!`;
}
greet('Alice'); // can be called before declaration in the file

// 2. Function Expression
// — NOT hoisted (the variable is hoisted as undefined if var)
// — Can be anonymous or named
const greet = function(name) {
  return `Hello, ${name}!`;
};
// greet is available from here down

// Named function expression — name only accessible inside
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1); // 'fact' usable inside
};

// 3. Arrow Function
// — NOT hoisted
// — No own `this` (inherits from enclosing scope)
// — No `arguments` object
// — Cannot be used as a constructor
const greet = (name) => `Hello, ${name}!`;
const add = (a, b) => a + b;
const getUser = () => ({ id: 1, name: 'Alice' }); // () needed to return object literal

// 4. IIFE — Immediately Invoked Function Expression
(function() {
  const privateVar = 'encapsulated';
  // runs immediately, creates private scope
})();

// 5. Generator Function
function* counter() {
  yield 1;
  yield 2;
  yield 3;
}
const gen = counter();
gen.next(); // { value: 1, done: false }

// 6. Async Function
async function fetchData() {
  const res = await fetch('/api/data');
  return res.json();
}
```

> [!tip] Frontend relevance
> Arrow functions are the standard for React component event handlers and callbacks because they don't rebind `this`. Function declarations are hoisted, making them useful for utility functions that you want to call anywhere in a module.

> [!info] Interview Answer Template
> "There are three main function types: declarations (hoisted fully, have their own `this`), expressions (assigned to a variable, not hoisted), and arrow functions (no own `this`, no `arguments`, cannot be constructors). The practical difference comes down to `this` binding: use arrow functions for callbacks where you want to preserve the outer context, and regular functions when you need their own `this` binding — like methods on an object or class."

---

## 10. Hoisting

> 🟡 Medium

### Core Answer

Hoisting is JavaScript's behavior of moving declarations to the top of their scope during the compilation phase. Only declarations are hoisted — not initializations.

```
┌────────────────────────────────────────────────────┐
│              HOISTING BEHAVIOR                      │
│                                                     │
│  var x = 5;          →  var x;       (hoisted)     │
│                          x = 5;      (stays)        │
│                                                     │
│  function foo() {}   →  entire function hoisted     │
│                                                     │
│  let y = 5;          →  y in TDZ until line reached │
│  const z = 5;        →  z in TDZ until line reached │
│                                                     │
│  const fn = () => {} →  fn is undefined (var) /    │
│                          TDZ (let/const) until line │
└────────────────────────────────────────────────────┘
```

```js
// Function declaration — fully hoisted
console.log(greet()); // "Hello!" — works before declaration
function greet() { return "Hello!"; }

// var — hoisted as undefined
console.log(x); // undefined (not ReferenceError)
var x = 5;
console.log(x); // 5

// let/const — hoisted but in TDZ
console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 5;

// Function expression — NOT hoisted
console.log(add(1, 2)); // TypeError: add is not a function
var add = function(a, b) { return a + b; };

// Class declaration — hoisted but in TDZ (like let)
const obj = new MyClass(); // ReferenceError
class MyClass {}

// What the engine sees after hoisting:
function greet() { return "Hello!"; } // moved to top
var x;              // declaration moved up
var add;            // declaration moved up (undefined)
// ... rest of code runs
x = 5;
add = function(a, b) { return a + b; };
```

> [!warning] Priority
> Function declarations are hoisted before variable declarations. If a function and variable share the same name, the function wins.

> [!info] Interview Answer Template
> "Hoisting is the engine's behavior of processing declarations before executing code. Function declarations are fully hoisted — name and body — so you can call them before they appear in the source. `var` declarations are hoisted as `undefined`, so you get `undefined` rather than a `ReferenceError` if you access them early. `let` and `const` are technically hoisted too, but they sit in the Temporal Dead Zone until their line is reached, causing a `ReferenceError` if accessed early. Function expressions and arrow functions follow their variable's hoisting rules."

---

## 11. ES6+ Changes

> 🟡 Medium

### Core Answer

ES6 (2015) was the biggest update to JavaScript. Key additions:

```js
// 1. let and const (block scoping)
let x = 1;
const PI = 3.14;

// 2. Arrow functions
const add = (a, b) => a + b;

// 3. Template literals
const msg = `Hello, ${name}! You have ${count} messages.`;

// 4. Destructuring
const { name, age = 25 } = user;          // object destructuring
const [first, second, ...rest] = items;   // array destructuring

// 5. Default parameters
function greet(name = 'World') { return `Hello, ${name}`; }

// 6. Rest and Spread
function sum(...args) { return args.reduce((a, b) => a + b, 0); }
const merged = { ...obj1, ...obj2 };
const combined = [...arr1, ...arr2];

// 7. Classes
class Animal {
  #name; // private field (ES2022)
  constructor(name) { this.#name = name; }
  speak() { return `${this.#name} makes a sound.`; }
}
class Dog extends Animal {
  speak() { return `${super.speak()} Woof!`; }
}

// 8. Modules
export const PI = 3.14;
export default function greet() {}
import greet, { PI } from './utils.js';

// 9. Promises
fetch('/api').then(r => r.json()).catch(console.error);

// 10. Symbol
const id = Symbol('id');
obj[id] = 123; // unique key, won't conflict

// 11. Map and Set
const map = new Map([['key', 'value']]);
const set = new Set([1, 2, 3, 2]); // { 1, 2, 3 }

// 12. for...of
for (const item of items) { console.log(item); }

// ES2017+
// async/await
async function getData() {
  const data = await fetch('/api').then(r => r.json());
  return data;
}

// Object.entries / Object.values (ES2017)
Object.entries(obj).forEach(([key, value]) => { /* ... */ });

// Optional chaining (ES2020)
const city = user?.address?.city;

// Nullish coalescing (ES2020)
const name = user.name ?? 'Anonymous';

// Promise.allSettled (ES2020)
// globalThis (ES2020)
// Array.at() (ES2022)
// Object.hasOwn() (ES2022)
```

> [!info] Interview Answer Template
> "ES6 in 2015 was transformative: arrow functions, `let`/`const`, classes, template literals, destructuring, rest/spread, modules, Promises, Map, Set, and Symbol. Subsequent years added async/await (ES2017), optional chaining and nullish coalescing (ES2020), and private class fields (ES2022). For frontend work, the most impactful are modules (enabling tree-shaking), async/await for cleaner async code, and destructuring for working with API responses."

---

## 12. Closures

> 🟡 Medium | [Read more](https://developer.mozilla.org/ru/docs/Web/JavaScript/Closures)

### Core Answer

A closure is a function that **remembers the variables from the scope in which it was created**, even after that outer function has returned.

```
┌──────────────────────────────────────────────┐
│  outer() scope                               │
│  ┌────────────────────────────────────────┐  │
│  │  count = 0                             │  │
│  │                                        │  │
│  │  inner() ──── closes over ──▶ count   │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
After outer() returns, inner() still holds a
reference to count through the closure scope.
```

```js
// Basic closure
function makeCounter() {
  let count = 0; // private variable
  return {
    increment() { count++; },
    decrement() { count--; },
    getCount() { return count; }
  };
}
const counter = makeCounter();
counter.increment();
counter.increment();
counter.getCount(); // 2
// count is inaccessible from outside — encapsulation!

// Closure in event handlers
function setupButton(buttonId, message) {
  const btn = document.getElementById(buttonId);
  btn.addEventListener('click', function() {
    // This function closes over 'message'
    alert(message);
  });
}
setupButton('btn1', 'Hello from button 1');
setupButton('btn2', 'Hello from button 2');

// Closure for memoization
function memoize(fn) {
  const cache = new Map();
  return function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const expensiveCalc = memoize((n) => {
  // heavy computation
  return n * n;
});

// Classic closure bug with var (and the fix)
// Bug:
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000); // 3, 3, 3
}
// Fix 1: use let
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000); // 0, 1, 2
}
// Fix 2: IIFE closure
for (var i = 0; i < 3; i++) {
  ((j) => setTimeout(() => console.log(j), 1000))(i);
}
```

> [!tip] Frontend relevance
> React hooks rely heavily on closures. The function passed to `useEffect` closes over state and props at the time of render — this is the source of the "stale closure" problem where a handler captures an outdated value.

> [!info] Interview Answer Template
> "A closure is a function that retains access to variables from its outer scope even after that outer function has finished executing. It's how JavaScript implements private state — you return a function that closes over a private variable. Practical uses include counters, memoization, event handlers that remember context, and partial application. In React, every render creates new closures, which is why the stale closure problem occurs when effects or callbacks capture values from a previous render."

---

## 13. Arrow Function Features

> 🔴 Hard

### Core Answer

Arrow functions are not just syntactic shorthand — they have fundamental behavioral differences:

```js
// 1. No own 'this' — lexical this
const obj = {
  name: 'Alice',

  // Regular method — 'this' is the object
  greetRegular: function() {
    console.log(this.name); // 'Alice'
  },

  // Arrow method — 'this' is NOT the object (it's the outer scope)
  greetArrow: () => {
    console.log(this.name); // undefined (this = window/undefined in strict)
  },

  // Common pattern: arrow inside regular for callbacks
  greetDelayed: function() {
    setTimeout(() => {
      console.log(this.name); // 'Alice' — arrow inherits this from greetDelayed
    }, 1000);
  }
};

// 2. No 'arguments' object
function regular() {
  console.log(arguments); // Arguments [1, 2, 3]
}
const arrow = () => {
  console.log(arguments); // ReferenceError in strict; outer arguments otherwise
};
// Use rest parameters instead:
const arrowWithArgs = (...args) => {
  console.log(args); // [1, 2, 3]
};

// 3. Cannot be used as a constructor
const Person = (name) => { this.name = name; };
// new Person('Alice'); // TypeError: Person is not a constructor

// 4. No prototype property
const arrow2 = () => {};
console.log(arrow2.prototype); // undefined

// 5. Cannot be used as generator
// const gen = *() => {}; // SyntaxError

// 6. Concise body (implicit return)
const double = x => x * 2;
const getUser = () => ({ id: 1 }); // wrap object in ()

// call/apply/bind do NOT change 'this' for arrow functions
const arrow3 = () => console.log(this);
arrow3.call({ name: 'Bob' }); // still logs original 'this'
```

> [!info] Interview Answer Template
> "Arrow functions have five key restrictions compared to regular functions: no own `this` (they inherit it lexically from the enclosing scope), no `arguments` object, cannot be used as constructors, have no `prototype` property, and cannot be generators. The lexical `this` is the most important — `call`, `apply`, and `bind` cannot override it. This makes arrow functions ideal for callbacks inside methods (where you want to keep the outer `this`), but wrong for object methods or constructors where you need a dynamic `this`."

---

## 14. Arrow Functions vs Regular Functions

> 🔴 Hard

### Core Answer

| Feature | Regular Function | Arrow Function |
|---|---|---|
| `this` binding | Dynamic (call site) | Lexical (definition site) |
| `arguments` object | Yes | No (use `...rest`) |
| Constructor (`new`) | Yes | No — throws TypeError |
| `prototype` property | Yes | No |
| Generator (`function*`) | Yes | No |
| `call`/`apply`/`bind` | Changes `this` | Ignored (no effect on `this`) |
| Method shorthand | Good | Avoid |
| Hoisting | Function declarations hoisted | Not hoisted |

```js
// When to use regular functions:
// 1. Object methods
const calculator = {
  value: 0,
  add(n) { this.value += n; return this; }, // regular method
  subtract(n) { this.value -= n; return this; }
};

// 2. Constructor functions / classes
function User(name) {
  this.name = name;
}
const user = new User('Alice');

// 3. Event listeners where 'this' should be the element
button.addEventListener('click', function() {
  this.textContent = 'Clicked'; // 'this' = button element
});

// When to use arrow functions:
// 1. Callbacks where you want outer 'this'
class Timer {
  constructor() {
    this.seconds = 0;
  }
  start() {
    // Arrow preserves 'this' = Timer instance
    setInterval(() => {
      this.seconds++;
      console.log(this.seconds);
    }, 1000);
  }
}

// 2. Array methods and functional programming
const doubled = numbers.map(n => n * 2);
const evens = numbers.filter(n => n % 2 === 0);

// 3. Concise one-liners
const square = x => x ** 2;
const identity = x => x;

// The 'this' difference side by side:
const obj = {
  value: 42,
  regularTimeout: function() {
    setTimeout(function() {
      console.log(this.value); // undefined — 'this' lost in callback
    }, 100);
  },
  arrowTimeout: function() {
    setTimeout(() => {
      console.log(this.value); // 42 — 'this' preserved
    }, 100);
  }
};
```

> [!info] Interview Answer Template
> "The fundamental difference is `this` binding. Regular functions bind `this` dynamically — it depends on how the function is called. Arrow functions bind `this` lexically — it's the `this` of the surrounding scope at definition time. Practical consequences: use regular functions for object methods (they need `this` to be the object), constructors, and event listeners where you want `this` to be the element. Use arrow functions for array callbacks, promise chains, and callbacks inside methods where you want to preserve the outer `this`."

---

## 15. The "this" Keyword — 5 Contexts

> 🔴 Hard

### Core Answer

`this` is determined by **how a function is called**, not where it is defined (except for arrow functions).

```
┌──────────────────────────────────────────────────────────┐
│                   5 CONTEXTS OF 'this'                    │
│                                                           │
│  1. Global          this = window (browser) / {}        │
│  2. Object method   this = the object                   │
│  3. Constructor     this = new instance                 │
│  4. Explicit        this = first arg of call/apply/bind │
│  5. Arrow function  this = outer lexical scope          │
└──────────────────────────────────────────────────────────┘
```

```js
// 1. Global context
console.log(this); // window (browser) or {} (Node.js module)
function regularFunc() {
  console.log(this); // window in sloppy mode, undefined in strict mode
}

// 2. Object method
const person = {
  name: 'Alice',
  greet() {
    console.log(this.name); // 'Alice' — this = person
  }
};
person.greet(); // 'Alice'
// Pitfall: losing context
const fn = person.greet;
fn(); // undefined — this = global/undefined (function is detached)

// 3. Constructor / new keyword
function Car(model) {
  this.model = model; // this = new empty object
}
const car = new Car('Tesla'); // new creates object, assigns it to this
console.log(car.model); // 'Tesla'

// 4. Explicit binding: call, apply, bind
function greet(greeting) {
  return `${greeting}, ${this.name}!`;
}
const user = { name: 'Bob' };
greet.call(user, 'Hello');        // "Hello, Bob!" — call invokes immediately
greet.apply(user, ['Hi']);        // "Hi, Bob!"    — apply takes array of args
const boundGreet = greet.bind(user); // bind returns new function
boundGreet('Hey');                // "Hey, Bob!"

// 5. Arrow function — lexical this
const obj = {
  name: 'Carol',
  regularMethod() {
    const arrow = () => this.name; // 'this' inherited from regularMethod
    return arrow();
  }
};
obj.regularMethod(); // 'Carol'

// Class context
class Component {
  constructor() {
    this.state = { count: 0 };
    // Binding in constructor (old React pattern)
    this.handleClick = this.handleClick.bind(this);
  }
  handleClick() {
    console.log(this.state.count); // 'this' = Component instance
  }
  // Modern approach: class field arrow function
  handleClickArrow = () => {
    console.log(this.state.count); // always bound correctly
  };
}
```

> [!tip] Frontend relevance
> In older React class components, forgetting to bind event handlers was a common bug — `this` was `undefined` in the callback. Modern solutions: class field arrow functions or `useCallback` with function components.

> [!info] Interview Answer Template
> "`this` is determined at call time, not definition time — except for arrows. There are 5 rules: in global scope it's `window` (browser) or `undefined` in strict mode; in an object method it's the object; with `new` it's the newly created instance; with `call`/`apply`/`bind` it's explicitly set; and in an arrow function it's inherited from the enclosing lexical scope. The most common bug is losing `this` context when passing a method as a callback — the method is detached from its object. Solutions: `bind`, arrow function wrapper, or class field arrow functions."

---

## 16. Changing Context — call, apply, bind

> 🟢 Easy

### Core Answer

| Method | Invokes immediately | Arguments | Returns |
|---|---|---|---|
| `call(thisArg, arg1, arg2)` | Yes | Individual | Result |
| `apply(thisArg, [args])` | Yes | Array | Result |
| `bind(thisArg, arg1, arg2)` | No | Individual (partial) | New function |

```js
function introduce(greeting, punctuation) {
  return `${greeting}, I'm ${this.name}${punctuation}`;
}
const user = { name: 'Alice' };

// call — arguments listed individually
introduce.call(user, 'Hello', '!'); // "Hello, I'm Alice!"

// apply — arguments as array (useful when you have an array)
introduce.apply(user, ['Hi', '.']); // "Hi, I'm Alice."

// Math.max with apply (classic use before spread)
const numbers = [3, 1, 4, 1, 5, 9];
Math.max.apply(null, numbers); // 9
Math.max(...numbers);          // 9 — modern equivalent

// bind — returns a new permanently bound function
const aliceIntro = introduce.bind(user);
aliceIntro('Hey', '?'); // "Hey, I'm Alice?"

// Partial application with bind
function multiply(a, b) { return a * b; }
const double = multiply.bind(null, 2);
double(5); // 10
double(7); // 14

// bind in event handlers (class components)
class Button {
  constructor(label) {
    this.label = label;
    this.element = document.createElement('button');
    this.element.addEventListener('click', this.handleClick.bind(this));
  }
  handleClick() {
    console.log(`${this.label} was clicked`);
  }
}
```

> [!info] Interview Answer Template
> "`call`, `apply`, and `bind` all set `this` explicitly. `call` invokes the function immediately with arguments passed individually. `apply` also invokes immediately but takes an array of arguments — useful when you already have an array. `bind` doesn't invoke — it returns a new function with `this` permanently bound. `bind` also supports partial application: you can pre-fill some arguments and supply the rest later."

---

## 17. Array Methods

> 🟡 Medium

### Core Answer

```js
const nums = [1, 2, 3, 4, 5];
const users = [
  { id: 1, name: 'Alice', age: 25 },
  { id: 2, name: 'Bob',   age: 17 },
  { id: 3, name: 'Carol', age: 30 }
];

// map — transforms each element, returns NEW array of same length
const doubled = nums.map(n => n * 2);             // [2, 4, 6, 8, 10]
const names = users.map(u => u.name);             // ['Alice', 'Bob', 'Carol']

// forEach — iterates, returns undefined, cannot be chained
nums.forEach((n, i) => console.log(i, n));        // no return value

// filter — returns NEW array with elements that pass the test
const adults = users.filter(u => u.age >= 18);    // [Alice, Carol]
const evens = nums.filter(n => n % 2 === 0);      // [2, 4]

// reduce — accumulates values into a single result
const sum = nums.reduce((acc, n) => acc + n, 0);  // 15
const byId = users.reduce((acc, u) => {
  acc[u.id] = u;
  return acc;
}, {});
// { 1: Alice, 2: Bob, 3: Carol }

// find — returns FIRST element matching, or undefined
const bob = users.find(u => u.name === 'Bob');    // { id: 2, ... }

// findIndex — returns index of first match, or -1
const idx = users.findIndex(u => u.name === 'Bob'); // 1

// some — returns true if ANY element passes
const hasMinors = users.some(u => u.age < 18);   // true

// every — returns true if ALL elements pass
const allAdults = users.every(u => u.age >= 18); // false

// indexOf — returns index of value (strict equality), or -1
nums.indexOf(3);        // 2
nums.indexOf(99);       // -1

// includes — returns boolean
nums.includes(3);       // true

// slice — returns portion as NEW array (non-mutating)
nums.slice(1, 3);       // [2, 3] (from index 1, up to but not including 3)
nums.slice(-2);         // [4, 5] (last 2)

// splice — MUTATES original array, removes/inserts elements
const arr = [1, 2, 3, 4, 5];
arr.splice(1, 2);       // removes 2 elements at index 1 → returns [2, 3]
// arr is now [1, 4, 5]
arr.splice(1, 0, 9, 8); // insert at index 1, remove 0 → arr = [1, 9, 8, 4, 5]

// sort — MUTATES original array, sorts in place
// Default: converts to strings and sorts lexicographically
[10, 9, 2, 1, 100].sort();            // [1, 10, 100, 2, 9] — WRONG for numbers!
[10, 9, 2, 1, 100].sort((a, b) => a - b); // [1, 2, 9, 10, 100] — correct

// push/pop — add/remove from END (mutating)
const stack = [1, 2, 3];
stack.push(4);   // [1, 2, 3, 4], returns new length
stack.pop();     // [1, 2, 3], returns removed element (4)

// shift/unshift — remove/add from BEGINNING (mutating, slower)
stack.unshift(0);  // [0, 1, 2, 3]
stack.shift();     // [1, 2, 3]

// flat / flatMap (ES2019)
[[1, 2], [3, 4]].flat();          // [1, 2, 3, 4]
nums.flatMap(n => [n, n * 2]);    // [1, 2, 2, 4, 3, 6, 4, 8, 5, 10]
```

> [!warning] Mutating vs Non-mutating
> Mutating: `sort`, `splice`, `push`, `pop`, `shift`, `unshift`, `reverse`, `fill`
> Non-mutating: `map`, `filter`, `reduce`, `find`, `some`, `every`, `slice`, `concat`, `flat`, `includes`, `indexOf`
> In React, always use non-mutating methods or create copies before mutating.

> [!info] Interview Answer Template
> "The key distinction is mutating vs non-mutating methods. `sort`, `splice`, `push`, `pop` mutate the original array. `map`, `filter`, `reduce`, `slice` return new arrays. In React this matters because mutating state directly won't trigger re-renders. For data transformation I use `map` to transform, `filter` to subset, `reduce` to aggregate. `find` returns the first matching element, `some`/`every` return booleans. `slice` is safe for copying/subsets; `splice` modifies in place."

---

## 18. find() vs some() vs every()

> 🟢 Easy

### Core Answer

| Method | Returns | Purpose |
|---|---|---|
| `find()` | First matching element (or `undefined`) | Get the element |
| `findIndex()` | Index of first match (or `-1`) | Get the position |
| `some()` | `true` if any element passes | Existence check |
| `every()` | `true` if all elements pass | Validation check |

```js
const users = [
  { id: 1, name: 'Alice', active: true },
  { id: 2, name: 'Bob',   active: false },
  { id: 3, name: 'Carol', active: true }
];

// find — returns the object itself
const bob = users.find(u => u.id === 2);
// { id: 2, name: 'Bob', active: false }

users.find(u => u.id === 99); // undefined

// some — does any user have id === 2? (just need to know yes/no)
users.some(u => u.id === 2);      // true
users.some(u => u.id === 99);     // false
users.some(u => u.active);        // true (Alice is active)

// every — are ALL users active?
users.every(u => u.active);       // false (Bob is not)
users.every(u => u.id > 0);       // true

// Practical patterns
const hasPermission = permissions.some(p => p === 'admin');
const allFieldsValid = formFields.every(f => f.value.trim() !== '');
const currentUser = users.find(u => u.id === currentUserId);
```

> [!info] Interview Answer Template
> "`find` returns the first element that passes the test — useful when you need the actual object. `some` returns a boolean indicating if any element passes — useful for existence checks. `every` returns true only if all elements pass — useful for validation. All three short-circuit: `some` stops at the first truthy result, `every` stops at the first falsy result."

---

## 19. String Methods

> 🟢 Easy

### Core Answer

```js
const str = "Hello, World! Hello, JavaScript!";

// includes — case-sensitive substring check
str.includes("World");    // true
str.includes("world");    // false
str.includes("Hello", 10); // true (starts searching from index 10)

// indexOf — position of first occurrence, or -1
str.indexOf("Hello");     // 0
str.indexOf("Hello", 5);  // 14 (search from index 5)
str.indexOf("Python");    // -1

// lastIndexOf — position of last occurrence
str.lastIndexOf("Hello"); // 14

// replace — replaces FIRST match (string) or all matches (regex with /g)
str.replace("Hello", "Hi");         // "Hi, World! Hello, JavaScript!"
str.replace(/Hello/g, "Hi");        // "Hi, World! Hi, JavaScript!"
str.replaceAll("Hello", "Hi");      // ES2021: "Hi, World! Hi, JavaScript!"

// match — returns array of matches (null if no match)
str.match(/Hello/g);     // ['Hello', 'Hello']
str.match(/(\w+)/);      // first match + capture groups
"2024-03-21".match(/(\d{4})-(\d{2})-(\d{2})/);
// ['2024-03-21', '2024', '03', '21', index: 0, ...]

// slice — extracts portion (supports negative indices)
str.slice(7, 12);   // "World"
str.slice(-11);     // "JavaScript!"
str.slice(0, -1);   // removes last character

// Other useful string methods:
const s = "  hello world  ";
s.trim();            // "hello world"
s.trimStart();       // "hello world  "
s.trimEnd();         // "  hello world"

"hello".toUpperCase();       // "HELLO"
"HELLO".toLowerCase();       // "hello"
"hello".padStart(8, '*');    // "***hello"
"hello".padEnd(8, '-');      // "hello---"
"ha".repeat(3);              // "hahaha"
"a,b,c".split(",");          // ["a", "b", "c"]
["a", "b", "c"].join(" - "); // "a - b - c"
"hello".startsWith("hel");   // true
"hello".endsWith("llo");     // true
"hello"[0];                  // "h"
"hello".at(-1);              // "o" (ES2022)
```

> [!tip] Frontend relevance
> String methods are essential for parsing URL params, validating form inputs, formatting display text, and working with CSS class strings. Template literals (backticks) should be preferred over concatenation.

> [!info] Interview Answer Template
> "The most used string methods in frontend work are: `includes` for existence checks, `replace`/`replaceAll` for text transformation, `slice` for substrings (supports negative indices), `split`/`join` for converting between strings and arrays, `trim` for cleaning user input, and `match` for regex-based extraction. Strings are immutable — all methods return new strings."

---

## 20. Three Types of Scope

> 🔴 Hard

### Core Answer

Scope determines where variables are accessible. JavaScript has three scope levels.

```
┌───────────────────────────────────────────────────────┐
│  GLOBAL SCOPE                                         │
│  var globalVar = "everywhere"                         │
│  let globalLet = "everywhere (no window property)"   │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │  FUNCTION SCOPE (function foo)                  │ │
│  │  var functionVar = "only in foo"                │ │
│  │  let functionLet = "only in foo"                │ │
│  │                                                  │ │
│  │  ┌───────────────────────────────────────────┐  │ │
│  │  │  BLOCK SCOPE { }                          │  │ │
│  │  │  let blockLet = "only in this block"      │  │ │
│  │  │  const blockConst = "only in this block"  │  │ │
│  │  │  var blockVar = "ESCAPES to function!"    │  │ │
│  │  └───────────────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────┘

SCOPE CHAIN: inner → outer → global
Each scope has a reference to its outer scope.
Variable lookup walks UP the chain until found or ReferenceError.
```

```js
// 1. Global Scope
var globalVar = "global";
let globalLet = "also global";
window.globalVar; // "global" — var attaches to window
window.globalLet; // undefined — let does NOT

// 2. Function Scope
function outer() {
  var outerVar = "outer";
  let outerLet = "outer";

  function inner() {
    var innerVar = "inner";
    console.log(outerVar); // "outer" — scope chain lookup
    console.log(outerLet); // "outer" — scope chain lookup
  }

  inner();
  // console.log(innerVar); // ReferenceError
}

// 3. Block Scope
{
  let blockLet = "block";
  const blockConst = "block";
  var blockVar = "NOT block-scoped!"; // leaks out!
  console.log(blockLet); // "block"
}
// console.log(blockLet);  // ReferenceError
// console.log(blockConst); // ReferenceError
console.log(blockVar);    // "NOT block-scoped!" — var leaks

// Scope chain in action
const x = "global";

function outer2() {
  const x = "outer";
  function inner2() {
    // const x = "inner"; // if this existed, it would shadow outer x
    console.log(x); // "outer" — found in outer2's scope
  }
  inner2();
}
outer2(); // "outer"

// Lexical scope — scope is determined at write time, not run time
function init() {
  const name = "init";
  function display() {
    console.log(name); // "init" — lexically defined
  }
  return display;
}
const show = init();
show(); // "init" — even though init() has returned (closure)
```

> [!tip] Module scope (4th type)
> ES modules have **module scope** — variables defined at the top level of a module are scoped to that module, not the global scope. This prevents global namespace pollution and is a key reason for using modules.

> [!info] Interview Answer Template
> "JavaScript has three main scope types: global (accessible everywhere), function (accessible within the function), and block (accessible within curly braces, for `let`/`const` only — `var` ignores block scope). JavaScript uses lexical scoping — scope is determined by where code is written, not where it's called. When a variable isn't found in the current scope, the engine walks up the scope chain to outer scopes until it reaches global scope or throws a `ReferenceError`. ES modules add a fourth scope: module scope, where top-level variables are private to the module."

---

## 21. sort() Method Features

> 🟡 Medium

### Core Answer

`sort()` **mutates** the original array and by default converts elements to strings and sorts by UTF-16 code units.

```js
// Default sort — lexicographic (string comparison)
[10, 9, 2, 1, 100].sort();
// → [1, 10, 100, 2, 9]  ← WRONG for numbers!

['banana', 'apple', 'cherry'].sort();
// → ['apple', 'banana', 'cherry']  ← correct for strings

// Numeric sort — provide comparator
[10, 9, 2, 1, 100].sort((a, b) => a - b);
// → [1, 2, 9, 10, 100]  ascending

[10, 9, 2, 1, 100].sort((a, b) => b - a);
// → [100, 10, 9, 2, 1]  descending

// How the comparator works:
// (a, b) => negative → a comes before b
// (a, b) => 0        → order unchanged
// (a, b) => positive → b comes before a

// Sorting objects
const users = [
  { name: 'Charlie', age: 30 },
  { name: 'Alice',   age: 25 },
  { name: 'Bob',     age: 28 }
];

// Sort by age
users.sort((a, b) => a.age - b.age);

// Sort by name alphabetically
users.sort((a, b) => a.name.localeCompare(b.name));

// Stable sort (guaranteed since ES2019)
// Elements with equal keys maintain their original relative order

// Sort is NOT guaranteed to be stable in old engines — ES2019 standardized it
// V8, SpiderMonkey, JavaScriptCore all use TimSort (stable) since ~2018

// Non-mutating sort (create copy first)
const sorted = [...arr].sort((a, b) => a - b); // original unchanged
const sorted2 = arr.toSorted((a, b) => a - b); // ES2023 non-mutating

// Sorting strings with locale awareness
['ä', 'z', 'a'].sort(); // ['a', 'z', 'ä'] — wrong locale order
['ä', 'z', 'a'].sort((a, b) => a.localeCompare(b)); // correct
```

> [!warning] Common interview trap
> `[10, 9, 2, 1, 100].sort()` returns `[1, 10, 100, 2, 9]` — not `[1, 2, 9, 10, 100]`. Always provide a comparator for numeric arrays.

> [!info] Interview Answer Template
> "`sort()` mutates the original array and by default converts elements to strings and sorts lexicographically — which means `[10, 100, 2, 9]` sorts as `[1, 10, 100, 2, 9]`. For numeric sorting, always provide a comparator: `(a, b) => a - b`. Negative result means `a` before `b`, positive means `b` before `a`. Since ES2019, `sort` is guaranteed to be stable (equal elements preserve relative order). ES2023 added `toSorted()` as a non-mutating alternative."

---

## 22. Prototypes in JavaScript

> 🔴 Hard | [Read more](https://dev.to/lydiahallie/javascript-visualized-prototypal-inheritance-47co)

### Core Answer

Every JavaScript object has an internal `[[Prototype]]` link to another object. When you access a property, the engine walks the **prototype chain** until it finds the property or reaches `null`.

```
┌─────────────────────────────────────────────────────────┐
│                   PROTOTYPE CHAIN                        │
│                                                          │
│  const dog = new Dog('Rex')                             │
│                                                          │
│  dog instance                                            │
│  ├── name: 'Rex'                                         │
│  └── [[Prototype]] ──▶ Dog.prototype                    │
│                         ├── bark() { ... }              │
│                         └── [[Prototype]] ──▶ Animal.prototype │
│                                               ├── eat() { ... }│
│                                               └── [[Prototype]] ──▶ Object.prototype │
│                                                                    ├── toString()     │
│                                                                    ├── hasOwnProperty()│
│                                                                    └── [[Prototype]] ──▶ null │
└─────────────────────────────────────────────────────────┘
```

```js
// Prototype chain basics
const obj = { name: 'Alice' };
// obj.__proto__ === Object.prototype

// Constructor function pattern
function Animal(name) {
  this.name = name;           // own property
}
Animal.prototype.speak = function() { // shared method on prototype
  return `${this.name} makes a sound.`;
};

const dog = new Animal('Rex');
dog.speak();          // "Rex makes a sound." — found on prototype
dog.hasOwnProperty('name');   // true  — own property
dog.hasOwnProperty('speak');  // false — on prototype

// Checking the chain
Object.getPrototypeOf(dog) === Animal.prototype; // true
dog instanceof Animal; // true

// Class syntax (syntactic sugar over prototypes)
class Vehicle {
  constructor(make) {
    this.make = make;
  }
  describe() {
    return `This is a ${this.make}`;
  }
}

class Car extends Vehicle {
  constructor(make, model) {
    super(make);          // calls Vehicle constructor
    this.model = model;
  }
  describe() {
    return `${super.describe()} ${this.model}`; // calls parent method
  }
}

const tesla = new Car('Tesla', 'Model 3');
tesla.describe(); // "This is a Tesla Model 3"

// Under the hood with classes:
// Car.prototype.__proto__ === Vehicle.prototype
// tesla.__proto__ === Car.prototype

// Object.create — explicit prototype setting
const animalProto = {
  speak() { return `${this.name} speaks`; }
};
const cat = Object.create(animalProto);
cat.name = 'Whiskers';
cat.speak(); // "Whiskers speaks"

// Property shadowing
function Person(name) {
  this.name = name;
}
Person.prototype.greet = function() { return 'Hello from prototype'; };

const alice = new Person('Alice');
alice.greet = function() { return 'Hello from instance'; }; // shadows prototype
alice.greet(); // "Hello from instance" — own property found first
```

> [!tip] Frontend relevance
> Understanding prototypes explains: why all arrays have `.map()` (it's on `Array.prototype`), why all DOM elements have `.addEventListener()` (it's on `EventTarget.prototype`), and why extending built-in prototypes is dangerous (monkey-patching `Array.prototype` affects every array).

> [!info] Interview Answer Template
> "Every JavaScript object has an internal `[[Prototype]]` reference to another object. When accessing a property, the engine first checks the object itself, then walks up the prototype chain — checking each prototype's own properties — until it finds the property or reaches `null`. Classes are syntactic sugar over this system: `class Dog extends Animal` sets up `Dog.prototype.__proto__ === Animal.prototype`. Shared methods belong to the prototype (memory-efficient), while instance-specific data is set via `this` in the constructor."

---

## 23. Shallow vs Deep Copy

> 🔴 Hard

### Core Answer

```
Shallow Copy:
  original: { a: 1, nested: { b: 2 } }  ←── same reference ──→  { b: 2 }
                    ↕ new object
  copy:     { a: 1, nested: ──────────────────────────────────▶ { b: 2 } }
  Changing copy.nested.b affects original!

Deep Copy:
  original: { a: 1, nested: { b: 2 } }
  copy:     { a: 1, nested: { b: 2 } }  ← completely independent
  Changing copy.nested.b does NOT affect original.
```

```js
const original = {
  name: 'Alice',
  scores: [10, 20, 30],
  address: { city: 'NYC' }
};

// ── SHALLOW COPY METHODS ──

// 1. Object.assign
const shallow1 = Object.assign({}, original);

// 2. Spread operator
const shallow2 = { ...original };

// 3. Array spread / slice
const arr = [1, 2, [3, 4]];
const shallowArr = [...arr];
const shallowArr2 = arr.slice();

// Shallow copy limitation:
shallow1.name = 'Bob';              // original.name still 'Alice' ✓
shallow1.scores.push(40);          // original.scores is [10,20,30,40] ✗
shallow1.address.city = 'LA';      // original.address.city is 'LA' ✗


// ── DEEP COPY METHODS ──

// 1. JSON roundtrip — simple but limited
const deep1 = JSON.parse(JSON.stringify(original));
// Limitations: loses undefined, functions, Date objects (→ string),
// Symbol, circular references throw error

// 2. structuredClone (modern, built-in) — ES2022
const deep2 = structuredClone(original);
// Handles: Date, RegExp, Map, Set, ArrayBuffer, circular refs
// Does NOT handle: functions, DOM nodes

// 3. Recursive manual deep clone
function deepClone(obj) {
  if (obj === null || typeof obj !== 'object') return obj;
  if (obj instanceof Date) return new Date(obj);
  if (obj instanceof Array) return obj.map(deepClone);
  return Object.fromEntries(
    Object.entries(obj).map(([k, v]) => [k, deepClone(v)])
  );
}

// 4. Lodash cloneDeep (handles edge cases)
// import { cloneDeep } from 'lodash';
// const deep3 = cloneDeep(original);

// Verifying independence
const deep = structuredClone(original);
deep.scores.push(99);
console.log(original.scores); // [10, 20, 30] — unchanged ✓
deep.address.city = 'London';
console.log(original.address.city); // 'NYC' — unchanged ✓
```

> [!tip] Frontend relevance
> In Redux and React state management, you need deep equality checks or proper deep clones when dealing with nested state. Immer.js uses a Proxy-based approach to produce deep copies with a mutable API. The spread operator in reducers only shallow-copies state.

> [!info] Interview Answer Template
> "A shallow copy creates a new object but copies references for nested objects — so `{ ...obj }` gives you a new top-level object but the nested objects are still shared. A deep copy creates completely independent nested structures. Methods: `structuredClone()` is the modern built-in choice (handles Date, Map, Set, circular references but not functions). `JSON.parse(JSON.stringify())` is simple but loses `undefined`, functions, and `Date` values. For complex cases with functions, use Lodash's `cloneDeep`."

---

## 24. Map() vs Object

> 🔴 Hard

### Core Answer

| Feature | `Object` | `Map` |
|---|---|---|
| Key types | Strings & Symbols only | Any type (objects, functions, primitives) |
| Key order | Not guaranteed (integer keys first) | Insertion order preserved |
| Size | Manual (`Object.keys(o).length`) | `map.size` |
| Iteration | Indirect (`for...in`, `Object.keys`) | Direct (`for...of`, `.forEach`) |
| Default keys | Has prototype keys (`toString`, etc.) | Empty by default |
| Performance | Optimized for static structure | Better for frequent add/delete |
| JSON | `JSON.stringify` works | Must convert manually |

```js
// Object
const obj = {};
obj.name = 'Alice';
obj[1] = 'numeric key becomes string';
// obj[{}] = 'error-prone' — key becomes "[object Object]"

// Map — any key type
const map = new Map();
const keyObj = { id: 1 };
const keyFn = () => {};

map.set('string', 'value1');
map.set(42, 'value2');
map.set(keyObj, 'value3');  // object as key!
map.set(keyFn, 'value4');   // function as key!

map.get(keyObj);  // 'value3'
map.get('string'); // 'value1'
map.has(42);      // true
map.delete(42);
map.size;         // 3

// Iteration
for (const [key, value] of map) {
  console.log(key, value);
}
map.forEach((value, key) => console.log(key, value));
[...map.keys()]    // all keys
[...map.values()]  // all values
[...map.entries()] // [[key, value], ...]

// Initialize from array of pairs
const map2 = new Map([
  ['a', 1],
  ['b', 2],
  ['c', 3]
]);

// Convert Map ↔ Object
const fromObj = new Map(Object.entries(obj));
const toObj = Object.fromEntries(map);

// When to use Map over Object:
// 1. Keys are not strings/symbols
// 2. Need to track insertion order
// 3. Frequent additions/deletions (Map is optimized)
// 4. Need .size without computing
// 5. Avoid prototype pollution issues

// When to use Object:
// 1. Static known keys (config, data shapes)
// 2. JSON serialization needed
// 3. Working with existing APIs expecting plain objects
// 4. Destructuring and spread syntax convenience
```

> [!info] Interview Answer Template
> "`Map` and `Object` both store key-value pairs but differ in key types, ordering, and API. Objects only accept string/symbol keys; Maps accept any type including objects and functions as keys. Maps preserve insertion order, have a built-in `.size` property, and iterate directly. Objects have prototype-inherited keys which can cause collisions with user data. Use Maps when keys are non-strings, you need ordered iteration, or you're frequently adding/removing entries. Use plain objects for static data shapes, JSON serialization, and when destructuring convenience matters."

---

## 25. Set() vs Array

> 🟢 Easy

### Core Answer

| Feature | `Array` | `Set` |
|---|---|---|
| Duplicates | Allowed | No duplicates |
| Access by index | Yes (`arr[0]`) | No |
| Order | Insertion order | Insertion order |
| Search | `O(n)` | `O(1)` |
| Size | `.length` | `.size` |
| Use case | Ordered list, index access | Unique values, fast lookup |

```js
// Set basics
const set = new Set([1, 2, 3, 2, 1]); // { 1, 2, 3 } — duplicates removed
set.add(4);       // { 1, 2, 3, 4 }
set.has(3);       // true
set.delete(2);    // { 1, 3, 4 }
set.size;         // 3

// Iterating
for (const value of set) { console.log(value); }
[...set]; // convert to array: [1, 3, 4]

// Primary use: removing duplicates
const arr = [1, 2, 3, 2, 1, 4, 3];
const unique = [...new Set(arr)]; // [1, 2, 3, 4]

// Fast membership check — O(1) vs Array O(n)
const allowedIds = new Set([1, 5, 12, 34, 100]);
allowedIds.has(12);  // O(1) — much faster for large collections
// vs:
[1, 5, 12, 34, 100].includes(12); // O(n)

// Set operations
const setA = new Set([1, 2, 3, 4]);
const setB = new Set([3, 4, 5, 6]);

// Union
const union = new Set([...setA, ...setB]); // {1,2,3,4,5,6}

// Intersection
const intersection = new Set([...setA].filter(x => setB.has(x))); // {3,4}

// Difference
const difference = new Set([...setA].filter(x => !setB.has(x))); // {1,2}
```

> [!info] Interview Answer Template
> "`Set` is like an array but only stores unique values and offers O(1) lookup via `.has()`. The main use cases are: removing duplicates from an array (`[...new Set(arr)]`), fast existence checks for large collections, and set math operations (union, intersection, difference). Unlike arrays, Sets don't support index access, so if you need to access elements by position, convert back to an array."

---

## 26. Set vs WeakSet

> 🔴 Hard

### Core Answer

| Feature | `Set` | `WeakSet` |
|---|---|---|
| Value types | Any | Objects only |
| Iterable | Yes (`for...of`, `forEach`) | No |
| `.size` property | Yes | No |
| Memory | Strong references | Weak references (GC-eligible) |
| Methods | `add`, `has`, `delete`, `clear`, `forEach` | `add`, `has`, `delete` only |

The same distinction applies to **Map vs WeakMap**.

```js
// Set — strong references, any value, iterable
const set = new Set();
let obj = { name: 'Alice' };
set.add(obj);
set.size; // 1

obj = null; // obj no longer referenced... but Set still holds it!
set.size;   // 1 — memory leak potential

// WeakSet — weak references, objects only, not iterable
const weakSet = new WeakSet();
let obj2 = { name: 'Bob' };
weakSet.add(obj2);
weakSet.has(obj2); // true

obj2 = null; // the object can now be garbage collected
// weakSet no longer holds a reference — GC can reclaim the memory
// weakSet.size — undefined (doesn't exist)
// [...weakSet] — not iterable

// WeakSet practical use: tracking without preventing GC
// 1. Tracking visited DOM nodes (node removed from DOM → GC cleans up)
const processedNodes = new WeakSet();

function processNode(node) {
  if (processedNodes.has(node)) return; // already processed
  processedNodes.add(node);
  // ... do work
}

// 2. Private object tracking (before private class fields)
const initialized = new WeakSet();
class Widget {
  init() {
    if (initialized.has(this)) throw new Error('Already initialized');
    initialized.add(this);
    // setup work
  }
}

// WeakMap — same concept for key-value pairs
const cache = new WeakMap();
function processExpensively(obj) {
  if (cache.has(obj)) return cache.get(obj);
  const result = /* expensive computation */ {};
  cache.set(obj, result); // cached, but won't prevent obj from being GC'd
  return result;
}
```

> [!info] Interview Answer Template
> "`WeakSet` (and `WeakMap`) hold weak references to objects — meaning the garbage collector can reclaim an object even if it's in the WeakSet, as long as no other strong references to it exist. Consequences: WeakSets are not iterable, have no `.size`, and can only contain objects. Use cases are memory-safe caching and tracking object identity without creating memory leaks — for example, caching computed results keyed by DOM nodes that may later be removed."

---

## 27. Error Handling — try/catch/finally

> 🟡 Medium

### Core Answer

```js
// Basic structure
try {
  // code that might throw
  const result = JSON.parse(invalidJSON);
} catch (error) {
  // error is caught here
  console.error(error.name);    // "SyntaxError"
  console.error(error.message); // "Unexpected token..."
  console.error(error.stack);   // full stack trace
} finally {
  // ALWAYS runs — whether error occurred or not
  // Good for cleanup: close connections, hide spinners, etc.
  hideLoadingSpinner();
}

// Error types
try {
  null.property; // TypeError
} catch (e) { console.log(e instanceof TypeError); } // true

try {
  undeclaredVar; // ReferenceError
} catch (e) { console.log(e instanceof ReferenceError); }

try {
  eval('invalid syntax {{{'); // SyntaxError
} catch (e) { console.log(e instanceof SyntaxError); }

// Custom errors
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

class NetworkError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.name = 'NetworkError';
    this.statusCode = statusCode;
  }
}

// Using custom errors
function validateAge(age) {
  if (typeof age !== 'number') throw new ValidationError('Age must be a number', 'age');
  if (age < 0 || age > 150) throw new ValidationError('Age out of range', 'age');
  return true;
}

try {
  validateAge(-5);
} catch (e) {
  if (e instanceof ValidationError) {
    console.log(`Validation failed on field: ${e.field}`); // age
  } else if (e instanceof NetworkError) {
    console.log(`Network error: ${e.statusCode}`);
  } else {
    throw e; // re-throw unexpected errors
  }
}

// finally guarantees execution
function fetchData() {
  showSpinner();
  try {
    return doFetch(); // even return doesn't skip finally
  } catch (e) {
    logError(e);
    throw e; // re-throw after logging
  } finally {
    hideSpinner(); // ALWAYS runs
  }
}
```

> [!warning] Gotcha
> `finally` runs even if there's a `return` in the `try` block. If `finally` also has a `return`, it overrides the `try` block's return — a subtle source of bugs.

> [!tip] Frontend relevance
> Use `try/catch` around JSON parsing (user input), API calls, and localStorage access (can throw in private browsing mode). `finally` is ideal for hiding loading states regardless of success or failure.

> [!info] Interview Answer Template
> "`try/catch/finally` handles runtime errors. Code in `try` is monitored; if it throws, execution jumps to `catch` which receives the error object with `name`, `message`, and `stack`. `finally` always runs — after either success or failure — making it ideal for cleanup like hiding spinners or closing connections. You can throw anything in JavaScript, but best practice is to throw `Error` instances (or subclasses). Re-throw errors you can't handle: `if (!(e instanceof MyError)) throw e`."

---

## 28. Optional Chaining

> 🟢 Easy

### Core Answer

Optional chaining (`?.`) short-circuits and returns `undefined` if the value before it is `null` or `undefined`, instead of throwing a `TypeError`.

```js
const user = {
  name: 'Alice',
  address: {
    city: 'NYC',
    zip: '10001'
  },
  getFullName() {
    return `${this.name} Smith`;
  }
};

// Without optional chaining
const city = user && user.address && user.address.city; // 'NYC'

// With optional chaining
const city = user?.address?.city; // 'NYC'

// If intermediate is null/undefined — returns undefined (no throw)
const userNoAddress = { name: 'Bob' };
userNoAddress?.address?.city; // undefined — no TypeError

// With methods
user?.getFullName();   // "Alice Smith"
null?.getFullName();   // undefined — no TypeError

// With arrays / computed access
const data = { items: [1, 2, 3] };
data?.items?.[0];      // 1
data?.missing?.[0];    // undefined

// Calling potentially missing functions
const config = {};
config.onSuccess?.('data'); // undefined if onSuccess doesn't exist

// With nullish coalescing for fallback
const city = user?.address?.city ?? 'Unknown';

// DOM usage
const btn = document.querySelector('#btn');
btn?.addEventListener('click', handler); // safe if element not found

// Real-world API response
const response = {
  data: {
    user: null
  }
};
const name = response?.data?.user?.profile?.name ?? 'Guest';
// 'Guest' — no throws along the way
```

> [!info] Interview Answer Template
> "Optional chaining `?.` safely accesses deeply nested properties. If any part of the chain is `null` or `undefined`, it short-circuits and returns `undefined` rather than throwing a `TypeError`. It works on property access, method calls, and array indexing. It's often combined with `??` to provide a fallback: `user?.settings?.theme ?? 'light'`. In frontend work, it's invaluable when accessing nested API response data or DOM elements that may not exist."

---

## 29. Nullish Coalescing Operator

> 🟡 Medium

### Core Answer

The `??` operator returns the right-hand side when the left-hand side is `null` or `undefined`. Unlike `||`, it does NOT trigger for other falsy values (`0`, `""`, `false`).

```js
// ?? vs ||

// || returns right side for ANY falsy value
0     || 'default'  // 'default' — wrong if 0 is valid
''    || 'default'  // 'default' — wrong if empty string is valid
false || 'default'  // 'default' — wrong if false is valid
null  || 'default'  // 'default' ✓
undefined || 'default' // 'default' ✓

// ?? returns right side ONLY for null or undefined
0     ?? 'default'  // 0       — preserves valid falsy value!
''    ?? 'default'  // ''      — preserves valid falsy value!
false ?? 'default'  // false   — preserves valid falsy value!
null  ?? 'default'  // 'default' ✓
undefined ?? 'default' // 'default' ✓

// Real-world examples
const config = { timeout: 0, retries: null, debug: false };

// Wrong with ||
const timeout = config.timeout || 3000;  // 3000 — 0 gets overridden!
const debug = config.debug || true;      // true  — false gets overridden!

// Correct with ??
const timeout = config.timeout ?? 3000;  // 0     — correct!
const debug = config.debug ?? true;      // false  — correct!

// Combining with optional chaining
const username = user?.profile?.username ?? 'Anonymous';
const port = config?.server?.port ?? 3000;

// Nullish assignment operator ??= (ES2021)
let user = { name: null };
user.name ??= 'Guest'; // assigns only if null/undefined
console.log(user.name); // 'Guest'

user.name ??= 'Admin'; // already has 'Guest', not null/undefined
console.log(user.name); // 'Guest' — unchanged

// Can't mix ?? with && or || without parentheses (syntax error)
// a ?? b || c   // SyntaxError
(a ?? b) || c   // OK
a ?? (b || c)   // OK
```

> [!info] Interview Answer Template
> "The nullish coalescing operator `??` provides a default when a value is `null` or `undefined`. The key difference from `||` is that `??` preserves valid falsy values like `0`, empty string, and `false`. This is critical when `0` or `false` are legitimate values — like a timeout of 0, a count of 0, or a disabled flag. In practice I almost always prefer `??` over `||` for default values, reserving `||` for intentional falsy-based fallbacks."

---

## 30. Decorators in JavaScript

> 🔴 Hard | [Read more](https://javascript.info/call-apply-decorators)

### Core Answer

A **decorator** is a design pattern (and now a TC39 proposal) that wraps a function or class to modify or extend its behavior without changing the original code.

**JavaScript-style decorators (function wrapping approach):**

```js
// ── FUNCTION DECORATORS (using call/apply) ──

// 1. Memoization decorator
function memoize(fn) {
  const cache = new Map();
  return function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      console.log('cache hit');
      return cache.get(key);
    }
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

function slowSquare(n) {
  // simulate slow computation
  return n * n;
}
const fastSquare = memoize(slowSquare);
fastSquare(4); // computed: 16
fastSquare(4); // cache hit: 16

// 2. Debounce decorator (critical for frontend!)
function debounce(fn, delay) {
  let timerId;
  return function(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}
const handleSearch = debounce((query) => {
  fetch(`/api/search?q=${query}`);
}, 300);
input.addEventListener('input', (e) => handleSearch(e.target.value));

// 3. Throttle decorator
function throttle(fn, limit) {
  let lastCall = 0;
  return function(...args) {
    const now = Date.now();
    if (now - lastCall >= limit) {
      lastCall = now;
      return fn.apply(this, args);
    }
  };
}
const throttledScroll = throttle(handleScroll, 100);
window.addEventListener('scroll', throttledScroll);

// 4. Logging/timing decorator
function withLogging(fn) {
  return function(...args) {
    console.log(`Calling ${fn.name} with`, args);
    const start = performance.now();
    const result = fn.apply(this, args);
    console.log(`${fn.name} took ${(performance.now() - start).toFixed(2)}ms`);
    return result;
  };
}

// ── TC39 DECORATOR SYNTAX (Stage 3, supported in TypeScript/Babel) ──
// Used heavily in Angular, NestJS, MobX

function readonly(target, key, descriptor) {
  descriptor.writable = false;
  return descriptor;
}

function log(target, key, descriptor) {
  const original = descriptor.value;
  descriptor.value = function(...args) {
    console.log(`${key} called with`, args);
    return original.apply(this, args);
  };
  return descriptor;
}

class MathService {
  @log
  @readonly
  double(n) {
    return n * 2;
  }
}
```

> [!tip] Frontend relevance
> Debounce and throttle decorators are essential frontend patterns — debounce for search inputs, throttle for scroll/resize handlers. They dramatically reduce the number of expensive operations triggered by rapid events.

> [!info] Interview Answer Template
> "A decorator wraps a function or class to add behavior without modifying the original. In JavaScript, this is done by returning a new function that calls the original with `fn.apply(this, args)`. The most practically important examples in frontend work are debounce (delays execution until a pause in events — great for search) and throttle (limits execution rate — great for scroll/resize). TC39 also has a formal decorator proposal (Stage 3) using `@` syntax, which TypeScript and Angular support today."

---

## 31. Event Loop in JavaScript

> 🔴 Hard | [Read more](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif)

### Core Answer

JavaScript is **single-threaded** but handles async operations through the event loop, which coordinates between the call stack, Web APIs, and task queues.

```
┌────────────────────────────────────────────────────────────────┐
│                     EVENT LOOP ARCHITECTURE                     │
│                                                                  │
│  ┌─────────────┐    ┌──────────────────┐                        │
│  │ CALL STACK  │    │    WEB APIs      │                        │
│  │             │    │                  │                        │
│  │ [main()]    │───▶│ setTimeout       │                        │
│  │ [fn()]      │    │ fetch/XHR        │                        │
│  │             │    │ addEventListener  │                        │
│  └──────┬──────┘    │ requestAnimation │                        │
│         │           └────────┬─────────┘                        │
│         │ (stack empty?)     │                                  │
│         ▼                    ▼                                  │
│  ┌──────────────────────────────────────────────────┐          │
│  │              TASK QUEUES                          │          │
│  │                                                    │          │
│  │  Microtask Queue (HIGH PRIORITY)                  │          │
│  │  ┌──────────────────────────────────────┐         │          │
│  │  │ Promise callbacks (.then/.catch)     │         │          │
│  │  │ queueMicrotask()                     │         │          │
│  │  │ MutationObserver                     │         │          │
│  │  └──────────────────────────────────────┘         │          │
│  │                                                    │          │
│  │  Macrotask Queue (LOWER PRIORITY)                 │          │
│  │  ┌──────────────────────────────────────┐         │          │
│  │  │ setTimeout / setInterval callbacks   │         │          │
│  │  │ DOM events (click, load, etc.)        │         │          │
│  │  │ MessageChannel                       │         │          │
│  │  └──────────────────────────────────────┘         │          │
│  └──────────────────────────────────────────────────┘          │
│                                                                  │
│  EVENT LOOP CYCLE:                                              │
│  1. Run synchronous code (call stack until empty)               │
│  2. Drain ALL microtasks (until microtask queue empty)          │
│  3. Pick ONE macrotask → run it                                 │
│  4. Drain ALL microtasks again                                  │
│  5. Render (browser may repaint)                               │
│  6. Repeat                                                      │
└────────────────────────────────────────────────────────────────┘
```

```js
console.log('1 - sync start');

setTimeout(() => console.log('4 - macrotask'), 0);

Promise.resolve()
  .then(() => console.log('3 - microtask 1'))
  .then(() => console.log('3b - microtask 2'));

console.log('2 - sync end');

// Output order:
// 1 - sync start
// 2 - sync end
// 3 - microtask 1
// 3b - microtask 2
// 4 - macrotask

// More complex example
console.log('start');

setTimeout(() => {
  console.log('setTimeout 1');
  Promise.resolve().then(() => console.log('Promise inside setTimeout'));
}, 0);

Promise.resolve().then(() => {
  console.log('Promise 1');
  setTimeout(() => console.log('setTimeout inside Promise'), 0);
});

setTimeout(() => console.log('setTimeout 2'), 0);

console.log('end');

// Output:
// start
// end
// Promise 1
// setTimeout 1
// Promise inside setTimeout  ← microtask runs before next macrotask!
// setTimeout 2
// setTimeout inside Promise
```

> [!tip] Frontend relevance
> Understanding the event loop explains:
> - Why `setTimeout(fn, 0)` doesn't run immediately
> - Why DOM updates aren't visible until JavaScript finishes (call stack empties)
> - Why long synchronous code freezes the UI (blocks the event loop)
> - How to use `queueMicrotask()` or `setTimeout(fn, 0)` to defer work
> - Why `requestAnimationFrame` is preferred for animations (syncs with browser repaint)

> [!info] Interview Answer Template
> "JavaScript is single-threaded with one call stack. Async operations are offloaded to Web APIs (browser built-ins). When an async operation completes, its callback is placed in a queue. The event loop monitors the call stack: when it's empty, it first drains all pending microtasks (Promise callbacks, MutationObserver), then picks one macrotask (setTimeout, DOM events), then drains microtasks again, potentially repaints, and repeats. The key insight is that microtasks have priority — all microtasks run before the next macrotask. This is why Promise chains complete before a `setTimeout(fn, 0)` callback."

---

## 32. Microtasks vs Macrotasks

> 🟢 Easy | [Read more](https://javascript.info/event-loop#macrotasks-and-microtasks)

### Core Answer

| | Microtasks | Macrotasks |
|---|---|---|
| Priority | Higher — runs before next macrotask | Lower |
| When drained | After every task, completely | One per event loop tick |
| Sources | `Promise.then/catch/finally`, `queueMicrotask()`, `MutationObserver` | `setTimeout`, `setInterval`, DOM events, `MessageChannel`, I/O |

```js
// Execution order demo
console.log('sync 1');

setTimeout(() => console.log('macrotask: setTimeout'), 0);

Promise.resolve().then(() => console.log('microtask: Promise'));

queueMicrotask(() => console.log('microtask: queueMicrotask'));

console.log('sync 2');

// Output:
// sync 1
// sync 2
// microtask: Promise
// microtask: queueMicrotask
// macrotask: setTimeout

// Infinite microtask danger
function loopMicrotasks() {
  Promise.resolve().then(loopMicrotasks); // starves macrotasks!
  // Never reaches setTimeout, DOM events, etc.
}

// async/await is microtask-based
async function demo() {
  console.log('A');
  await Promise.resolve();
  console.log('C'); // scheduled as microtask after await
}
demo();
console.log('B');
// A, B, C
```

> [!info] Interview Answer Template
> "Microtasks (Promise callbacks, `queueMicrotask`) have higher priority than macrotasks (setTimeout, DOM events). After each piece of synchronous code runs, the engine drains the entire microtask queue before executing even a single macrotask. This means all your Promise `.then` chains complete before any `setTimeout` callback runs. A practical consequence: never create an infinite microtask loop — it will starve DOM events and make the page unresponsive."

---

## 33. Promise / then() / catch() / async await

> 🟡 Medium | [Read more](https://javascript.info/promise-basics)

### Core Answer

A `Promise` represents an asynchronous operation that will eventually **resolve** (success) or **reject** (failure).

```
Promise States:
┌─────────┐                     ┌──────────┐
│ pending │ ──── resolve() ───▶ │fulfilled │
└─────────┘                     └──────────┘
     │
     └──────── reject() ────▶   ┌──────────┐
                                 │ rejected │
                                 └──────────┘
Once settled (fulfilled or rejected), state cannot change.
```

```js
// Creating a Promise
const promise = new Promise((resolve, reject) => {
  // async work here
  setTimeout(() => {
    const success = true;
    if (success) {
      resolve({ data: 'result' });
    } else {
      reject(new Error('Something went wrong'));
    }
  }, 1000);
});

// Consuming with .then() / .catch() / .finally()
promise
  .then(result => {
    console.log(result.data); // 'result'
    return result.data.toUpperCase(); // passes to next .then
  })
  .then(upper => console.log(upper)) // 'RESULT'
  .catch(error => console.error(error.message))
  .finally(() => console.log('always runs'));

// Promise chaining — each .then returns a new Promise
fetch('/api/user/1')
  .then(response => response.json())     // returns Promise
  .then(user => fetch(`/api/posts/${user.id}`)) // chained async call
  .then(response => response.json())
  .then(posts => console.log(posts))
  .catch(error => console.error(error));

// async/await — syntactic sugar over Promises
async function loadUser(id) {
  try {
    const response = await fetch(`/api/user/${id}`);
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    const user = await response.json();
    return user;
  } catch (error) {
    console.error('Failed to load user:', error);
    throw error; // re-throw to caller
  }
}

// Calling async functions
loadUser(1).then(user => console.log(user));
// or inside another async function:
async function main() {
  const user = await loadUser(1);
  console.log(user);
}

// await can only be used inside async functions
// (or at top-level of ES modules)

// Promise.resolve / Promise.reject — create already-settled promises
const resolved = Promise.resolve(42);
const rejected = Promise.reject(new Error('oops'));

// Promisifying callback-based APIs
function readFilePromise(path) {
  return new Promise((resolve, reject) => {
    fs.readFile(path, 'utf8', (err, data) => {
      if (err) reject(err);
      else resolve(data);
    });
  });
}
```

> [!info] Interview Answer Template
> "A Promise wraps an async operation and has three states: pending, fulfilled, or rejected. `.then()` handles the success value and returns a new Promise enabling chaining. `.catch()` handles errors (equivalent to `.then(null, errorFn)`). `.finally()` runs regardless of outcome. `async/await` is syntactic sugar: `await` pauses the async function until the Promise settles, and errors from rejected Promises are caught with `try/catch`. Under the hood, code after `await` is scheduled as a microtask."

---

## 34. Promise.all, Promise.race, Promise.any

> 🟡 Medium

### Core Answer

| Method | Resolves when | Rejects when | Returns |
|---|---|---|---|
| `Promise.all` | ALL resolve | ANY rejects | Array of results |
| `Promise.allSettled` | ALL settle (any result) | Never | Array of `{status, value/reason}` |
| `Promise.race` | FIRST settles (any) | First settles with rejection | First value |
| `Promise.any` | FIRST resolves | ALL reject | First resolved value |

```js
const p1 = fetch('/api/user').then(r => r.json());
const p2 = fetch('/api/posts').then(r => r.json());
const p3 = fetch('/api/comments').then(r => r.json());

// Promise.all — parallel, fails fast
// Use when: all results needed, any failure is fatal
try {
  const [user, posts, comments] = await Promise.all([p1, p2, p3]);
  // All three resolved — use all three
} catch (error) {
  // One of them failed — all results discarded
}

// Promise.allSettled — parallel, never fails
// Use when: you want ALL results regardless of failures
const results = await Promise.allSettled([p1, p2, p3]);
results.forEach(result => {
  if (result.status === 'fulfilled') {
    console.log('Success:', result.value);
  } else {
    console.log('Failed:', result.reason);
  }
});

// Promise.race — first to settle wins (resolve OR reject)
// Use when: timeout logic, taking fastest of multiple sources
const timeout = new Promise((_, reject) =>
  setTimeout(() => reject(new Error('Timeout')), 5000)
);
try {
  const result = await Promise.race([fetch('/api/data'), timeout]);
} catch (e) {
  if (e.message === 'Timeout') { /* handle timeout */ }
}

// Promise.any — first to RESOLVE wins (ignores rejections)
// Use when: redundant sources, take fastest success
const mirrors = [
  fetch('https://mirror1.cdn.com/file'),
  fetch('https://mirror2.cdn.com/file'),
  fetch('https://mirror3.cdn.com/file')
];
try {
  const fastestResponse = await Promise.any(mirrors);
} catch (e) {
  // AggregateError — all rejected
  console.log('All mirrors failed:', e.errors);
}

// Performance: sequential vs parallel
// Sequential — total time = t1 + t2 + t3
async function sequential() {
  const user = await fetchUser();
  const posts = await fetchPosts();
  const settings = await fetchSettings();
  return { user, posts, settings };
}

// Parallel — total time = max(t1, t2, t3)
async function parallel() {
  const [user, posts, settings] = await Promise.all([
    fetchUser(), fetchPosts(), fetchSettings()
  ]);
  return { user, posts, settings };
}
```

> [!info] Interview Answer Template
> "These static methods handle multiple promises. `Promise.all` runs all in parallel and resolves when all succeed — if any fails, it rejects immediately (fail-fast). Use it when all results are required. `Promise.allSettled` also runs all in parallel but waits for every promise to settle and never rejects — useful when you want all results including partial failures. `Promise.race` resolves/rejects with the first settled promise — useful for timeouts. `Promise.any` resolves with the first successful promise and only rejects if all fail — useful for redundant sources."

---

## 35. Error Handling with Promises

> 🟡 Medium | [Read more](https://javascript.info/promise-error-handling)

### Core Answer

```js
// ── .catch() chains ──

// .catch at the end catches all errors in the chain
fetch('/api/data')
  .then(r => r.json())         // if this throws, jumps to catch
  .then(data => process(data)) // if this throws, jumps to catch
  .catch(error => {
    console.error('Chain failed:', error);
  });

// .catch in the middle — can RECOVER from errors
fetch('/api/primary')
  .catch(() => fetch('/api/fallback')) // fallback if primary fails
  .then(r => r.json())                 // continues with fallback result
  .catch(error => console.error('Both failed:', error));

// Unhandled rejections — dangerous!
// Old: uncaught rejection crashes in Node, shows warning in browser
const p = Promise.reject(new Error('Unhandled!'));
// p has no .catch() — triggers unhandledrejection event

// Global handler for unhandled rejections
window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled rejection:', event.reason);
  event.preventDefault(); // prevents default browser behavior
});

// ── async/await error handling ──

// try/catch for async errors
async function fetchUser(id) {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    return await response.json();
  } catch (error) {
    if (error.name === 'TypeError') {
      throw new Error('Network error — no internet connection?');
    }
    throw error; // re-throw unknown errors
  }
}

// Handling at call site
async function loadPage() {
  try {
    const user = await fetchUser(currentUserId);
    renderUser(user);
  } catch (error) {
    showErrorMessage(error.message);
  } finally {
    hideLoadingSpinner();
  }
}

// Multiple async operations with error handling
async function loadDashboard() {
  const [userResult, statsResult] = await Promise.allSettled([
    fetchUser(id),
    fetchStats(id)
  ]);

  if (userResult.status === 'rejected') {
    showUserError(userResult.reason);
    return;
  }

  const user = userResult.value;
  const stats = statsResult.status === 'fulfilled'
    ? statsResult.value
    : null; // graceful degradation

  renderDashboard(user, stats);
}

// Utility: wrap async to never throw (go-style error handling)
async function to(promise) {
  try {
    const data = await promise;
    return [null, data];
  } catch (error) {
    return [error, null];
  }
}

const [error, user] = await to(fetchUser(1));
if (error) { /* handle */ }
else { /* use user */ }
```

> [!warning] Common mistake
> Forgetting to `await` a Promise inside `try/catch` — the rejection escapes the `catch` block because the function returns before the Promise settles.
> ```js
> // WRONG — catch won't catch this
> async function bad() {
>   try {
>     doAsyncWork(); // no await!
>   } catch (e) {
>     // unreachable for doAsyncWork's rejection
>   }
> }
> ```

> [!info] Interview Answer Template
> "Promise errors propagate down the chain until they hit a `.catch()`. In async/await, rejected promises throw and are caught by `try/catch`. Key patterns: put `.catch()` at the end of chains for general error handling, use `.catch()` mid-chain for recovery/fallback, and always handle rejections to avoid unhandled rejection warnings. With `Promise.allSettled` you can handle partial failures gracefully instead of failing everything. The most common bug is forgetting `await` inside `try/catch`, which lets the rejection escape."

---

## 36. Callback Hell

> 🟢 Easy

### Core Answer

**Callback hell** (also called "pyramid of doom") occurs when multiple nested asynchronous callbacks create deeply indented, hard-to-read code.

```js
// ── CALLBACK HELL ──
getUserData(userId, function(error, user) {
  if (error) { handleError(error); return; }
  getOrders(user.id, function(error, orders) {
    if (error) { handleError(error); return; }
    getOrderDetails(orders[0].id, function(error, details) {
      if (error) { handleError(error); return; }
      getShippingInfo(details.shippingId, function(error, shipping) {
        if (error) { handleError(error); return; }
        // Finally! Nested 4 levels deep.
        displayOrderInfo(user, orders, details, shipping);
      });
    });
  });
});

// Problems:
// - Hard to read and reason about
// - Error handling duplicated at every level
// - Hard to refactor or test individual steps
// - Exception in inner callback not caught by outer
// - Can't use return to exit cleanly

// ── SOLUTION 1: Named functions (intermediate fix) ──
function handleShipping(error, shipping) { /* ... */ }
function handleDetails(error, details) {
  if (error) return handleError(error);
  getShippingInfo(details.shippingId, handleShipping);
}
// Still complex, function definitions scattered

// ── SOLUTION 2: Promises ──
getUserData(userId)
  .then(user => getOrders(user.id))
  .then(orders => getOrderDetails(orders[0].id))
  .then(details => getShippingInfo(details.shippingId))
  .then(shipping => displayOrderInfo(shipping))
  .catch(handleError); // single error handler for all steps!

// ── SOLUTION 3: async/await (best readability) ──
async function loadOrderInfo(userId) {
  try {
    const user = await getUserData(userId);
    const orders = await getOrders(user.id);
    const details = await getOrderDetails(orders[0].id);
    const shipping = await getShippingInfo(details.shippingId);
    displayOrderInfo(user, orders, details, shipping);
  } catch (error) {
    handleError(error);
  }
}

// Parallel where possible (don't await unnecessarily)
async function loadDashboard(userId) {
  const user = await getUser(userId);
  // These don't depend on each other — run in parallel!
  const [orders, notifications, settings] = await Promise.all([
    getOrders(user.id),
    getNotifications(user.id),
    getSettings(user.id)
  ]);
  return { user, orders, notifications, settings };
}
```

> [!info] Interview Answer Template
> "Callback hell is deeply nested callbacks that make code hard to read, maintain, and debug. The problems are visual complexity (pyramid shape), duplicated error handling at each level, and difficulty in following the control flow. Promises flatten the chain into sequential `.then()` calls with a single `.catch()`. `async/await` goes further, making async code read like synchronous code with straightforward `try/catch` error handling. The key upgrade from callbacks to async/await is both syntactic clarity and proper error propagation."

---

## Quick Reference

### Complexity Cheatsheet

| Topic | Difficulty | Key Concept |
|---|---|---|
| var/let/const | 🟢 | Scope + TDZ + hoisting |
| Falsy values | 🟢 | `[]` and `{}` are truthy! |
| == vs === | 🟢 | Always use `===` |
| null vs undefined | 🟢 | Engine vs developer intent |
| call/apply/bind | 🟢 | `call`=args, `apply`=array, `bind`=new fn |
| find/some/every | 🟢 | Return type differences |
| String methods | 🟢 | Immutable, all return new strings |
| Set vs Array | 🟢 | Unique values, O(1) lookup |
| Optional chaining | 🟢 | Short-circuits on null/undefined |
| Callback hell | 🟢 | Solve with Promises / async-await |
| Microtasks vs Macrotasks | 🟢 | Microtasks drain first |
| "use strict" | 🟡 | Changes `this`, undeclared vars |
| Event bubbling | 🟡 | 3 phases, delegation pattern |
| Primitive vs reference | 🟡 | Stack vs heap, mutation |
| Function types | 🟡 | Hoisting + `this` differences |
| Hoisting | 🟡 | Declarations moved up |
| ES6+ changes | 🟡 | Arrow, destructuring, modules |
| Closures | 🟡 | Function + outer scope reference |
| Array methods | 🟡 | Mutating vs non-mutating |
| sort() features | 🟡 | Lexicographic default! |
| Error handling | 🟡 | finally always runs |
| Nullish coalescing | 🟡 | `??` vs `||` for falsy values |
| Promise/async-await | 🟡 | States, chaining, error handling |
| Promise.all/race/any | 🟡 | Parallel execution strategies |
| Promise error handling | 🟡 | `.catch()` chain, unhandled rejections |
| Arrow fn features | 🔴 | No `this`, no args, no constructor |
| Arrow vs regular | 🔴 | When to use which |
| `this` — 5 contexts | 🔴 | Call site determines `this` |
| Scope (3 types) | 🔴 | Lexical scoping, scope chain |
| Prototypes | 🔴 | Chain lookup, classes = sugar |
| Shallow vs deep copy | 🔴 | `structuredClone` vs spread |
| Map vs Object | 🔴 | Key types, ordering, API |
| Set vs WeakSet | 🔴 | Weak refs, GC, no iteration |
| Decorators | 🔴 | Wrappers: memoize, debounce, throttle |
| Event Loop | 🔴 | Stack → microtasks → macrotask → render |

---

*Last updated: 2026-03-21 | Tags: #javascript #interview #frontend #async*
