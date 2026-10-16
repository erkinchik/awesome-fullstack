> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 TypeScript]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# TypeScript Interview Prep

> [!important]
> This file covers the most commonly asked TypeScript questions in backend/fullstack interviews. Focus on practical understanding — interviewers want to see you can apply concepts, not just define them.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Q1 — TypeScript vs JavaScript]] | 🟢 Easy |
| 2 | [[#Q2 — Type vs Interface]] | 🟡 Medium |
| 3 | [[#Q3 — Generics]] | 🟡 Medium |
| 4 | [[#Q4 — Union Types and Intersection Types]] | 🟢 Easy |
| 5 | [[#Q5 — Type Guards]] | 🟡 Medium |
| 6 | [[#Q6 — Utility Types]] | 🔴 High priority |
| 7 | [[#Q7 — Decorators and NestJS]] | 🔴 High priority |
| 8 | [[#Q8 — Strict Mode]] | 🟢 Easy |
| 9 | [[#Q9 — Declaration Files (.d.ts)]] | 🟡 Medium |
| 10 | [[#Q10 — Enums vs Const Objects vs Union String Types]] | 🟡 Medium |
| 11 | [[#Q11 — keyof and typeof Operators]] | 🟡 Medium |
| 12 | [[#Q12 — Conditional Types and infer]] | 🔴 High priority |
| 13 | [[#Q13 — Mapped Types]] | 🔴 High priority |
| 14 | [[#Q14 — Template Literal Types]] | 🟡 Medium |
| 15 | [[#Q15 — Module Augmentation]] | 🔴 High priority |
| 16 | [[#Q16 — Structural vs Nominal Typing and Branded Types]] | 🔴 High priority |
| 17 | [[#Q17 — Runtime Validation and `unknown` in catch]] | 🔴 High priority |

---

## Q1 — TypeScript vs JavaScript

🟢 **Difficulty: Easy** | High frequency question

### What are the key differences and benefits of TypeScript over JavaScript?

TypeScript is a statically-typed superset of JavaScript developed by Microsoft. It compiles down to plain JavaScript and adds an optional type system on top of JS.

**Key differences:**

| Feature | TypeScript | JavaScript |
|---|---|---|
| Typing | Static (compile-time) | Dynamic (runtime) |
| Compilation | Required (tsc) | None |
| Error detection | Compile-time | Runtime |
| IDE support | Excellent (autocomplete, refactoring) | Good |
| OOP features | Interfaces, abstract classes, access modifiers | Prototypal inheritance |

**Core benefits:**
- **Catch errors early** — type mismatches surface at compile time, not in production
- **Self-documenting code** — function signatures describe their contracts explicitly
- **Superior IDE tooling** — IntelliSense, automated refactoring, find-all-references
- **Safer refactoring** — renaming a property propagates across the entire codebase
- **Better collaboration** — types serve as contracts between team members

```typescript
// JavaScript — you only discover the bug at runtime
function greet(user) {
  return "Hello, " + user.name.toUpperCase(); // crashes if user is null
}

// TypeScript — compile-time safety
function greet(user: { name: string } | null): string {
  if (!user) return "Hello, stranger";
  return "Hello, " + user.name.toUpperCase(); // safe
}
```

> [!tip]
> Interviewers often ask: "Would you use TypeScript on a small solo project?" Good answer: Yes, because the upfront cost is low and the long-term benefits (even for solo work) outweigh it. The tooling alone is worth it.

---

## Q2 — Type vs Interface

🟡 **Difficulty: Medium** | Very common in TypeScript-focused interviews

### What is the difference between `type` and `interface`? When do you use each?

Both `type` aliases and `interface` declarations describe the shape of objects, but they have meaningful differences.

**Capabilities comparison:**

| Feature | `interface` | `type` |
|---|---|---|
| Object shapes | Yes | Yes |
| Primitive aliases | No | Yes (`type ID = string`) |
| Union/Intersection | No / via `extends` | Yes (`A \| B`, `A & B`) |
| Declaration merging | Yes (additive) | No (error on redeclaration) |
| `implements` in class | Yes | Yes (object types only) |
| Computed keys | Limited | Yes (mapped types) |
| Conditional types | No | Yes |

**Declaration merging** — the biggest practical difference:

```typescript
// Interfaces merge automatically (useful for extending third-party types)
interface Window {
  analytics: Analytics;
}
interface Window {
  featureFlags: Record<string, boolean>;
}
// Result: Window has both analytics and featureFlags

// Types do NOT merge — this is a compile error
type Config = { host: string };
type Config = { port: number }; // Error: Duplicate identifier 'Config'
```

**When to use `interface`:**
- Defining public API contracts (classes, libraries)
- When you expect consumers to extend the type via declaration merging
- Object shapes that represent entities (User, Order, Product)

**When to use `type`:**
- Union types: `type Status = 'active' | 'inactive' | 'pending'`
- Intersection types: `type AdminUser = User & AdminPermissions`
- Utility type compositions: `type PartialUser = Partial<User>`
- Tuple types, function types, conditional types

```typescript
// Prefer interface for entity shapes
interface User {
  id: number;
  email: string;
  role: Role;
}

// Prefer type for unions and compositions
type Role = 'admin' | 'editor' | 'viewer';
type CreateUserDTO = Pick<User, 'email' | 'role'>;
type ApiResponse<T> = { data: T; status: number; message: string };
```

> [!tip]
> Safe default: **use `interface` for object shapes, `type` for everything else**. If asked "which is better?" — explain the trade-offs rather than giving a dogmatic answer. Many style guides (including the TypeScript team's) now consider them largely interchangeable for object shapes.

---

## Q3 — Generics

🟡 **Difficulty: Medium** | Essential concept — always asked in senior interviews

### How do generics work in TypeScript? What are constraints?

Generics allow you to write reusable code that works with multiple types while preserving type safety. Instead of using `any`, generics let the type be a parameter.

**Basic syntax:**

```typescript
// Without generics — loses type information
function identity(value: any): any {
  return value;
}

// With generics — preserves type information
function identity<T>(value: T): T {
  return value;
}

const str = identity("hello"); // type: string
const num = identity(42);      // type: number
```

**Generic interfaces and classes:**

```typescript
interface Repository<T> {
  findById(id: number): Promise<T>;
  findAll(): Promise<T[]>;
  save(entity: T): Promise<T>;
  delete(id: number): Promise<void>;
}

class UserRepository implements Repository<User> {
  async findById(id: number): Promise<User> { /* ... */ }
  async findAll(): Promise<User[]> { /* ... */ }
  async save(user: User): Promise<User> { /* ... */ }
  async delete(id: number): Promise<void> { /* ... */ }
}
```

**Constraints with `extends`:**

```typescript
// T must have a .length property
function logLength<T extends { length: number }>(item: T): T {
  console.log(item.length);
  return item;
}

logLength("hello");    // OK — string has .length
logLength([1, 2, 3]);  // OK — array has .length
logLength(42);         // Error — number has no .length

// Constraining to keys of an object
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: "Alice" };
getProperty(user, "name");  // OK, returns string
getProperty(user, "age");   // Error: "age" is not a key of user
```

**Multiple type parameters:**

```typescript
function merge<T extends object, U extends object>(first: T, second: U): T & U {
  return { ...first, ...second };
}

const result = merge({ name: "Alice" }, { age: 30 });
// result: { name: string; age: number }
```

**Default type parameters:**

```typescript
interface ApiResponse<T = unknown> {
  data: T;
  status: number;
}

const genericResponse: ApiResponse = { data: "anything", status: 200 };
const typedResponse: ApiResponse<User> = { data: user, status: 200 };
```

> [!tip]
> A great interview answer shows you know the **why**: "Generics let us write DRY code without sacrificing type safety. The alternative — `any` — erases all type information and defeats the purpose of TypeScript."

---

## Q4 — Union Types and Intersection Types

🟢 **Difficulty: Easy** | Frequently tested

### What are union types and intersection types?

**Union types (`A | B`)** — a value that can be one of several types. Think of it as "OR".

```typescript
type StringOrNumber = string | number;

function format(value: string | number): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return value.toFixed(2);
}

// Discriminated unions — the most powerful pattern
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rectangle"; width: number; height: number }
  | { kind: "triangle"; base: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return 0.5 * shape.base * shape.height;
  }
}
```

**Intersection types (`A & B`)** — a value that satisfies all types simultaneously. Think of it as "AND".

```typescript
interface Timestamped {
  createdAt: Date;
  updatedAt: Date;
}

interface SoftDeletable {
  deletedAt: Date | null;
}

type BaseEntity = Timestamped & SoftDeletable;
// Must have: createdAt, updatedAt, AND deletedAt

type User = BaseEntity & {
  id: number;
  email: string;
};
```

> [!tip]
> **Discriminated unions** are a key interview topic. Explain that adding a literal type field (`kind`, `type`, `__typename`) to each variant lets TypeScript narrow the type automatically in switch/if statements. This is much more type-safe than nullable fields.

---

## Q5 — Type Guards

🟡 **Difficulty: Medium** | Important for real-world TypeScript

### What are type guards and how do you write them?

Type guards are expressions that narrow the type of a variable within a conditional block.

**Built-in type guards:**

```typescript
// typeof — for primitives
function processInput(input: string | number) {
  if (typeof input === "string") {
    // input is narrowed to string here
    return input.toUpperCase();
  }
  // input is narrowed to number here
  return input * 2;
}

// instanceof — for class instances
class ApiError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message);
  }
}

function handleError(error: unknown) {
  if (error instanceof ApiError) {
    // error is narrowed to ApiError
    console.error(`API Error ${error.statusCode}: ${error.message}`);
  } else if (error instanceof Error) {
    console.error(`Error: ${error.message}`);
  }
}

// in operator — checks for property existence
type Cat = { meow(): void };
type Dog = { bark(): void };

function makeSound(animal: Cat | Dog) {
  if ("meow" in animal) {
    animal.meow(); // narrowed to Cat
  } else {
    animal.bark(); // narrowed to Dog
  }
}
```

**User-defined type guards (type predicates):**

```typescript
// Syntax: parameter is Type
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function isUser(value: unknown): value is User {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value &&
    "email" in value &&
    typeof (value as User).id === "number" &&
    typeof (value as User).email === "string"
  );
}

// Usage
const data: unknown = fetchFromApi();
if (isUser(data)) {
  // data is narrowed to User — full type safety
  console.log(data.email);
}
```

**Assertion functions (TypeScript 3.7+):**

```typescript
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== "string") {
    throw new Error(`Expected string, got ${typeof value}`);
  }
}

// After the call, TypeScript knows value is a string
assertIsString(someValue);
console.log(someValue.toUpperCase()); // safe
```

> [!tip]
> User-defined type guards are great for validating API responses. Show you know the difference between a type predicate (`value is T`, returns boolean) and an assertion function (`asserts value is T`, throws on failure).

---

## Q6 — Utility Types

🔴 **High Priority** | You will be asked to name and explain several of these

### What are TypeScript's built-in utility types?

Utility types are generic types provided by TypeScript's standard library that transform existing types.

**Partial and Required:**

```typescript
interface User {
  id: number;
  email: string;
  name: string;
  age: number;
}

// Partial<T> — all properties become optional
type UpdateUserDTO = Partial<User>;
// { id?: number; email?: string; name?: string; age?: number }

// Required<T> — all properties become required
type StrictUser = Required<Partial<User>>;
// Same as User
```

**Pick and Omit:**

```typescript
// Pick<T, K> — keep only specified keys
type UserPreview = Pick<User, 'id' | 'name'>;
// { id: number; name: string }

// Omit<T, K> — remove specified keys
type CreateUserDTO = Omit<User, 'id'>;
// { email: string; name: string; age: number }
```

**Record:**

```typescript
// Record<K, V> — object type with keys K and values V
type RolePermissions = Record<Role, string[]>;
// { admin: string[]; editor: string[]; viewer: string[] }

const permissions: Record<string, boolean> = {
  canRead: true,
  canWrite: false,
};
```

**Readonly:**

```typescript
// Readonly<T> — all properties become readonly
type ImmutableUser = Readonly<User>;

const user: ImmutableUser = { id: 1, email: "a@b.com", name: "Alice", age: 30 };
user.email = "new@email.com"; // Error: Cannot assign to 'email' (readonly)
```

**ReturnType, Parameters, Awaited:**

```typescript
async function fetchUser(id: number): Promise<User> { /* ... */ }

// ReturnType<T> — extracts return type of a function
type FetchReturn = ReturnType<typeof fetchUser>; // Promise<User>

// Awaited<T> — unwraps Promise (TS 4.5+)
type UnwrappedReturn = Awaited<ReturnType<typeof fetchUser>>; // User

// Parameters<T> — extracts parameter types as a tuple
type FetchParams = Parameters<typeof fetchUser>; // [id: number]

// ConstructorParameters<T> — for class constructors
class UserService {
  constructor(private repo: UserRepository, private config: Config) {}
}
type ServiceArgs = ConstructorParameters<typeof UserService>;
// [repo: UserRepository, config: Config]
```

**Exclude and Extract:**

```typescript
type AllStatuses = 'active' | 'inactive' | 'banned' | 'pending';

// Exclude<T, U> — remove types from union
type ActiveStatuses = Exclude<AllStatuses, 'banned' | 'inactive'>;
// 'active' | 'pending'

// Extract<T, U> — keep only types assignable to U
type NegativeStatuses = Extract<AllStatuses, 'inactive' | 'banned'>;
// 'inactive' | 'banned'
```

**NonNullable:**

```typescript
type MaybeUser = User | null | undefined;
type DefiniteUser = NonNullable<MaybeUser>; // User
```

> [!important]
> Know at minimum: `Partial`, `Required`, `Pick`, `Omit`, `Record`, `Readonly`, `ReturnType`, `Awaited`. Be able to explain the difference between `Omit` and `Exclude` — `Omit` works on object keys, `Exclude` works on union members.

---

## Q7 — Decorators and NestJS

🔴 **High Priority** | Critical for NestJS interviews

### What are decorators? How does NestJS use them?

Decorators are a TypeScript (and Stage 3 TC39) feature that allows you to attach metadata or modify the behavior of classes, methods, properties, and parameters using an `@expression` syntax.

TypeScript supports decorators via the `experimentalDecorators` compiler option (legacy) or the new TC39 decorator spec (TS 5.0+).

**Types of decorators:**

```typescript
// Class decorator — modifies or replaces a class
function Injectable(): ClassDecorator {
  return (target) => {
    Reflect.defineMetadata('injectable', true, target);
  };
}

// Method decorator
function Log(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(`Calling ${key} with`, args);
    const result = original.apply(this, args);
    console.log(`${key} returned`, result);
    return result;
  };
  return descriptor;
}

// Property decorator
function Validate(target: any, propertyKey: string) {
  // attach metadata to the property
}

// Parameter decorator
function Body(target: any, methodName: string, parameterIndex: number) {
  // mark a parameter for request body injection
}
```

**How NestJS uses decorators extensively:**

```typescript
import { Controller, Get, Post, Body, Param, UseGuards } from '@nestjs/common';

@Controller('users')           // Marks class as a controller, sets route prefix
@UseGuards(AuthGuard)          // Applies guard middleware to all routes
export class UsersController {

  constructor(private readonly usersService: UsersService) {}

  @Get()                       // Maps GET /users
  findAll() {
    return this.usersService.findAll();
  }

  @Get(':id')                  // Maps GET /users/:id
  findOne(@Param('id') id: string) {    // Extracts route param
    return this.usersService.findOne(+id);
  }

  @Post()                      // Maps POST /users
  create(@Body() createUserDto: CreateUserDto) {  // Extracts request body
    return this.usersService.create(createUserDto);
  }
}

// Service with dependency injection
@Injectable()                  // Marks class as injectable provider
export class UsersService {
  constructor(
    @InjectRepository(User)    // Injects TypeORM repository
    private usersRepo: Repository<User>,
  ) {}
}
```

**Reflect Metadata** — NestJS uses `reflect-metadata` to store and retrieve type information at runtime, enabling its IoC container to automatically inject the right dependencies.

```typescript
// Under the hood, @Injectable() does roughly:
Reflect.defineMetadata('design:paramtypes', [UserRepository], UsersService);
// NestJS reads this metadata to know what to inject
```

> [!tip]
> Interviewers love asking "how does NestJS dependency injection actually work?" Answer: NestJS uses `reflect-metadata` (via `emitDecoratorMetadata: true`) to read constructor parameter types at runtime. The `@Injectable()` decorator marks a class as a provider, and NestJS's IoC container resolves the dependency graph automatically.

---

## Q8 — Strict Mode

🟢 **Difficulty: Easy** | Quick but important question

### What does TypeScript's strict mode enable and why does it matter?

`"strict": true` in `tsconfig.json` is a shorthand that enables a group of strictness checks simultaneously.

**What `strict: true` enables:**

| Flag | What it does |
|---|---|
| `strictNullChecks` | `null` and `undefined` are not assignable to other types |
| `strictFunctionTypes` | Stricter checking of function parameter types (contravariance) |
| `strictBindCallApply` | Correct types for `.bind()`, `.call()`, `.apply()` |
| `strictPropertyInitialization` | Class properties must be initialized in constructor |
| `noImplicitAny` | Error when type is inferred as `any` |
| `noImplicitThis` | Error when `this` has implicit `any` type |
| `alwaysStrict` | Emits `"use strict"` in every file |
| `useUnknownInCatchVariables` | Catch clause variables typed as `unknown` (TS 4.4+) |

```typescript
// Without strictNullChecks
let name: string = null; // allowed, dangerous

// With strictNullChecks
let name: string = null; // Error: Type 'null' is not assignable to type 'string'
let name: string | null = null; // Correct

// Without noImplicitAny
function process(data) { // data is silently 'any'
  return data.something; // no type checking
}

// With noImplicitAny
function process(data: UserData) { // forced to be explicit
  return data.something;
}
```

> [!important]
> Always start new projects with `"strict": true`. Retrofitting it onto large codebases is painful. When inheriting a codebase without strict mode, enable flags one at a time — start with `strictNullChecks` as it catches the most bugs.

---

## Q9 — Declaration Files (.d.ts)

🟡 **Difficulty: Medium**

### What are `.d.ts` declaration files and when do you need them?

Declaration files (`*.d.ts`) describe the shape of JavaScript code to TypeScript. They contain only type information — no runtime code — and allow TypeScript to type-check JavaScript libraries.

**When they're needed:**
1. A third-party JavaScript library has no built-in types
2. You want to type global variables injected at runtime
3. You're publishing a TypeScript library (generated by `tsc`)

```typescript
// math-utils.d.ts — describes a JavaScript file
declare function add(a: number, b: number): number;
declare function multiply(a: number, b: number): number;

// globals.d.ts — augment global scope
declare global {
  interface Window {
    __APP_VERSION__: string;
  }
  const __DEV__: boolean;
}
```

**@types packages** — The DefinitelyTyped project (`@types/*`) provides community-maintained declaration files:

```bash
npm install --save-dev @types/express @types/node @types/lodash
```

**Generating declaration files** from TypeScript source:

```json
// tsconfig.json
{
  "compilerOptions": {
    "declaration": true,       // generates .d.ts files
    "declarationDir": "./dist/types"
  }
}
```

> [!tip]
> Know the difference: `.ts` files contain implementation code, `.d.ts` files contain only type declarations. When TypeScript resolves a module, it looks for `.ts` first, then `.d.ts`. The `types` field in `package.json` points consumers to your declaration file.

---

## Q10 — Enums vs Const Objects vs Union String Types

🟡 **Difficulty: Medium** | Practical decision-making question

### When should you use enums, const objects, or union string types?

```typescript
// Option 1: Enum
enum Direction {
  Up = "UP",
  Down = "DOWN",
  Left = "LEFT",
  Right = "RIGHT",
}

// Option 2: Const object
const Direction = {
  Up: "UP",
  Down: "DOWN",
  Left: "LEFT",
  Right: "RIGHT",
} as const;
type Direction = typeof Direction[keyof typeof Direction]; // "UP" | "DOWN" | "LEFT" | "RIGHT"

// Option 3: Union string type
type Direction = "UP" | "DOWN" | "LEFT" | "RIGHT";
```

**Comparison:**

| | Enum | Const Object | Union String Type |
|---|---|---|---|
| Runtime value exists | Yes (object) | Yes | No (type only) |
| Tree-shakeable | No | Yes | N/A |
| Iterable values | Yes | Yes (`Object.values`) | No |
| Refactorable | Yes | Yes | Harder |
| Compiled output | Extra JS | Minimal | None |
| Reverse mapping | Numeric enums only | No | No |

**Recommendation:**
- **Union string types** — simplest, no runtime cost, great for function parameters
- **Const objects** — when you need to iterate values at runtime or use them as a lookup table
- **Enums** — avoid numeric enums; string enums are OK but const objects are generally preferred in modern TypeScript

> [!warning]
> Avoid **numeric enums** — `const enum` and regular numeric enums have surprising behavior (reverse mapping, ambient module issues). String enums or const objects are safer and more explicit.

---

## Q11 — keyof and typeof Operators

🟡 **Difficulty: Medium**

### What do `keyof` and `typeof` do in the type system?

**`keyof T`** — produces a union type of all keys of type `T`:

```typescript
interface User {
  id: number;
  email: string;
  name: string;
}

type UserKeys = keyof User; // "id" | "email" | "name"

// Practical use: type-safe property access
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const email = getProperty(user, "email"); // type: string
const id = getProperty(user, "id");       // type: number
```

**`typeof`** — in type positions, extracts the type of a value:

```typescript
const config = {
  host: "localhost",
  port: 3000,
  ssl: false,
} as const;

type Config = typeof config;
// { readonly host: "localhost"; readonly port: 3000; readonly ssl: false }

// Very useful for function types
function createUser(name: string, role: Role) { /* ... */ }
type CreateUserFn = typeof createUser;
// (name: string, role: Role) => void
```

**Combining `keyof` and `typeof`:**

```typescript
const ROUTES = {
  home: "/",
  users: "/users",
  settings: "/settings",
} as const;

type Route = typeof ROUTES[keyof typeof ROUTES]; // "/" | "/users" | "/settings"
type RouteName = keyof typeof ROUTES;            // "home" | "users" | "settings"
```

---

## Q12 — Conditional Types and infer

🔴 **High Priority** | Advanced — separates senior from mid-level

### What are conditional types and the `infer` keyword?

Conditional types allow you to express type-level if/else logic: `T extends U ? X : Y`.

```typescript
// Basic conditional type
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false

// Extracting types from generics with infer
type UnpackPromise<T> = T extends Promise<infer U> ? U : T;

type A = UnpackPromise<Promise<string>>;  // string
type B = UnpackPromise<Promise<User>>;    // User
type C = UnpackPromise<number>;           // number (not a Promise, returns T itself)

// Extract return type manually (how ReturnType<T> works internally)
type MyReturnType<T extends (...args: any) => any> =
  T extends (...args: any) => infer R ? R : never;

// Extract array element type
type ElementType<T> = T extends (infer U)[] ? U : never;
type StrEl = ElementType<string[]>; // string
type NumEl = ElementType<number[]>; // number

// Distributive conditional types — apply to each union member
type ToArray<T> = T extends any ? T[] : never;
type StrOrNumArray = ToArray<string | number>; // string[] | number[]
```

**Practical example — unwrapping nested types:**

```typescript
type DeepReadonly<T> = T extends object
  ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;

type ReadonlyConfig = DeepReadonly<{
  database: { host: string; port: number };
  redis: { url: string };
}>;
// All nested properties become readonly
```

> [!tip]
> The `infer` keyword can only be used in the `extends` clause of a conditional type. It "captures" an unknown part of a type for use in the true branch. This is how the standard library implements `ReturnType`, `Parameters`, `Awaited`, etc.

---

## Q13 — Mapped Types

🔴 **High Priority** | Powerful feature, frequently asked at senior level

### What are mapped types and how do you write them?

Mapped types create new types by transforming each property of an existing type.

```typescript
// Syntax: { [K in keyof T]: transformation }

// Manual implementation of Partial<T>
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

// Manual implementation of Readonly<T>
type MyReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

// Manual implementation of Record<K, V>
type MyRecord<K extends string | number | symbol, V> = {
  [P in K]: V;
};
```

**Modifiers — adding and removing `readonly` and `?`:**

```typescript
// Add readonly
type Freeze<T> = { +readonly [K in keyof T]: T[K] };

// Remove readonly (mutable version)
type Mutable<T> = { -readonly [K in keyof T]: T[K] };

// Remove optional (make all required)
type MyRequired<T> = { [K in keyof T]-?: T[K] };
```

**Remapping keys with `as`:**

```typescript
// Rename all keys with a prefix
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<User>;
// { getId: () => number; getEmail: () => string; getName: () => string }

// Filter keys using conditional types
type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};

type StringFields = PickByValue<User, string>;
// { email: string; name: string }
```

---

## Q14 — Template Literal Types

🟡 **Difficulty: Medium**

### What are template literal types?

Template literal types work like JavaScript template literals but at the type level.

```typescript
type EventName = "click" | "focus" | "blur";
type HandlerName = `on${Capitalize<EventName>}`;
// "onClick" | "onFocus" | "onBlur"

// Building typed event systems
type DomEvents = {
  [K in EventName as `on${Capitalize<K>}`]: (event: Event) => void;
};

// Type-safe CSS-in-JS
type CSSUnit = "px" | "rem" | "em" | "%";
type CSSValue = `${number}${CSSUnit}`;
const size: CSSValue = "16px";  // OK
const bad: CSSValue = "16vw";   // Error

// HTTP method + path combinations
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type ApiPath = "/users" | "/posts" | "/comments";
type Endpoint = `${HttpMethod} ${ApiPath}`;
// "GET /users" | "GET /posts" | ... (12 combinations)
```

---

## Q15 — Module Augmentation

🔴 **High Priority** | Important for library authoring and extending third-party types

### What is module augmentation and when do you use it?

Module augmentation lets you add types to existing modules without modifying their source. It's essential for extending third-party library types.

```typescript
// Extending Express's Request object
// src/types/express.d.ts
import 'express';

declare module 'express' {
  interface Request {
    user?: {
      id: number;
      email: string;
      roles: string[];
    };
    correlationId: string;
  }
}

// Now you can use req.user throughout your app with full type safety
app.get('/profile', (req, res) => {
  if (!req.user) return res.status(401).send();
  res.json({ id: req.user.id }); // typed
});
```

**Augmenting global scope:**

```typescript
// globals.d.ts
declare global {
  interface Array<T> {
    first(): T | undefined;
    last(): T | undefined;
  }

  var __APP_CONFIG__: {
    version: string;
    environment: 'development' | 'staging' | 'production';
  };
}

export {}; // Must be a module (have at least one import/export)
```

> [!warning]
> Module augmentation only adds type information — you're still responsible for providing the runtime implementation. If you augment `Array.prototype.first`, you need to also polyfill it in JavaScript. Forgetting this is a common source of runtime errors.

---

## Q16 — Structural vs Nominal Typing and Branded Types

🔴 **High Priority** | Reveals whether you truly understand TypeScript's type system

### Is TypeScript nominally or structurally typed? What are branded types?

TypeScript is **structurally typed** (a form of duck typing): type compatibility is decided by **shape** — the set of properties a value has — not by the declared type **name**. If a value has everything the target type needs, it's assignable, even if it was never declared to be that type.

This contrasts with **nominal typing** in C#, Java, or Swift, where the type *name* must match: a `Customer` is not a `User` unless it explicitly declares `Customer extends User`.

```typescript
interface User {
  name: string;
  email: string;
}

interface Customer {
  name: string;
  email: string;
  orders: Order[];
}

function sendWelcome(u: User) { /* ... */ }

const customer: Customer = { name: "Alice", email: "a@b.com", orders: [] };
sendWelcome(customer); // OK — Customer has everything User needs (plus extras)
```

`Customer` and `User` are unrelated by name, but `Customer` has all of `User`'s fields, so it's assignable. Extra properties are fine.

**The excess-property-check exception** — object **literals** passed directly are the one place TypeScript checks for *unknown* extra keys:

```typescript
sendWelcome({ name: "Bob", email: "b@b.com", orders: [] });
// Error: 'orders' does not exist in type 'User' (fresh literal → excess property check)

const c = { name: "Bob", email: "b@b.com", orders: [] };
sendWelcome(c); // OK — c is a variable of a wider type, no excess-property check
```

A fresh `{...}` literal is checked because an unexpected key is usually a typo or mistake. Assign it to a variable first (a wider type) and the check disappears — normal structural rules apply.

**Branded / nominal types** — sometimes structural typing is *too* permissive. Two IDs might both be `string`, so nothing stops you passing an `OrderId` where a `UserId` is expected. A **brand** (a.k.a. opaque/tagged type) emulates nominal typing to make them incompatible:

```typescript
type UserId = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };

const toUserId = (s: string) => s as UserId;

function getUser(id: UserId) { /* ... */ }

const uid = toUserId("u_123");
getUser(uid);            // OK
getUser("u_123");        // Error — plain string is not a UserId
getUser("o_999" as OrderId); // Error — OrderId is not a UserId
```

The phantom `__brand` field exists only in the type system — it makes two otherwise-identical `string` types incompatible, so mixing a `UserId` and an `OrderId` is caught at **compile time**. There's **zero runtime cost**: the brand is erased, the value is still just a string. A small constructor (`toUserId`) is the single, auditable place where the `as` cast lives.

> [!tip]
> Brands shine for **IDs** (`UserId` vs `OrderId`), **validated/sanitized strings** (`Email`, `SafeHtml`, `NonEmptyString`), and **units** (`Meters` vs `Feet`). The type name then encodes an invariant — "this string has already been validated" — that the compiler enforces for free.

---

## Q17 — Runtime Validation and `unknown` in catch

🔴 **High Priority** | Critical for real backends — types don't exist at runtime

### TypeScript types are erased at compile time — how do you stay safe with external data?

**The gap:** TS types are a compile-time fiction; they're **erased** in the emitted JavaScript. Any data crossing a runtime **boundary** — an HTTP request body, an external API response, a queue message, `JSON.parse(...)` — arrives as `any`/`unknown`. The compiler cannot protect you there; a type annotation is just a *promise* you're making, not a guarantee. You must **validate at the boundary**.

```typescript
const body = JSON.parse(raw) as CreateUserDTO; // a LIE — no runtime check happens
// If the payload is missing `email`, TS still thinks body.email is a string.
```

**Validation libraries (compare):**

| Library | Style | TS type inference | Ecosystem |
|---|---|---|---|
| **Zod** | Schema-first (code) | Yes — `z.infer<>` | Framework-agnostic, modern |
| **Joi** | Schema-first (code) | No | Express / Hapi |
| **class-validator** + **class-transformer** | Decorator-based (classes) | N/A (type is the class) | NestJS default |

**Zod** — define a schema once and *infer* the TypeScript type from it, so the schema is the **single source of truth**. `.parse()` throws on invalid input; `.safeParse()` returns a discriminated result you can branch on.

```typescript
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
  age: z.number().int().positive(),
});

type CreateUserDTO = z.infer<typeof CreateUserSchema>; // { email: string; name: string; age: number }

const result = CreateUserSchema.safeParse(JSON.parse(raw));
if (!result.success) return res.status(400).json(result.error.issues);
const user = result.data; // fully typed AND runtime-validated
```

**Joi** — mature and battle-tested, popular in Express/Hapi. Schema-based like Zod, but has **no automatic TS type inference** — you declare the interface separately and keep it in sync by hand.

```typescript
import Joi from 'joi';

const schema = Joi.object({
  email: Joi.string().email().required(),
  age: Joi.number().integer().positive().required(),
});
const { error, value } = schema.validate(payload);
```

**class-validator + class-transformer** — the **NestJS default**. `class-transformer` turns a plain object into a class instance; `class-validator` checks the decorators on that instance. NestJS wires both together via the built-in `ValidationPipe`.

```typescript
import { IsEmail, IsInt, IsPositive, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsEmail()   email: string;
  @MinLength(1) name: string;
  @IsInt() @IsPositive() age: number;
}

// With app.useGlobalPipes(new ValidationPipe()), NestJS validates the body automatically.
@Post()
create(@Body() dto: CreateUserDto) { /* dto is validated before this runs */ }
```

See [[nestjs]] for how `ValidationPipe` and DTOs are wired into the request lifecycle.

**`unknown` in `catch`** (TS 4.4+ with `useUnknownInCatchVariables`, included in `strict`) — a caught error is typed `unknown`, not `any`. You **must narrow** before touching it:

```typescript
try {
  doRisky();
} catch (err: unknown) {
  if (err instanceof Error) log(err.message); // narrowed to Error
  else log(String(err));                       // could be anything thrown
}
```

Why `unknown` is safer than `any`: JavaScript lets you `throw` *anything* — a string, a number, `null`, an object — not just `Error` instances. With `any`, `err.message` compiles and then explodes at runtime when someone `throw`s a string. `unknown` **forces** the `instanceof` check, so the compiler makes you handle the non-`Error` case. Validate genuinely unknown external payloads the same way — with a Zod `safeParse` or a type guard (see [[#Q5 — Type Guards]]) — rather than trusting the shape with an `as` cast.

> [!tip]
> **"Type at the boundary."** Validate once at the edge (controller, message handler, config loader) and convert `unknown` into a known, typed value there. Everything downstream can then trust the type — no defensive re-checking scattered through the codebase. Also relevant: [[javascript]] — `JSON.parse` returns `any`, which is exactly the hole validation plugs.

---

> [!tip]
> **Final preparation tips:**
> - Be ready to write code on a whiteboard/shared editor — don't just memorize definitions
> - Connect TypeScript concepts to real-world problems: "I used mapped types to auto-generate validation schemas from my entity types"
> - Know the TypeScript release notes — being aware of TS 4.x/5.x features (satisfies operator, const type parameters) signals you stay current
