> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 TypeScript]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# TypeScript — Interview Prep (Frontend)

> 8 core questions + keyof / typeof / conditional types / mapped types | Comprehensive type system coverage

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#TypeScript pros and cons 🟡\|TypeScript pros and cons]] | 🟡 Medium |
| 2 | [[#Type guards 🟢\|Type guards]] | 🟢 Easy |
| 3 | [[#Enums 🟡\|Enums]] | 🟡 Medium |
| 4 | [[#unknown vs any vs never 🟡\|unknown vs any vs never]] | 🟡 Medium |
| 5 | [[#Interface vs Type 🔴\|Interface vs Type]] | 🔴 Hard |
| 6 | [[#Decorators 🔴\|Decorators]] | 🔴 Hard |
| 7 | [[#Generics 🔴\|Generics]] | 🔴 Hard |
| 8 | [[#Utility Types (Partial, Required, Pick, Omit, Record, etc.) 🟡\|Utility Types]] | 🟡 Medium |
| 9 | [[#keyof and typeof 🟡\|keyof and typeof]] | 🟡 Medium |
| 10 | [[#Conditional Types 🔴\|Conditional Types]] | 🔴 Hard |
| 11 | [[#Mapped Types 🔴\|Mapped Types]] | 🔴 Hard |

---

## TypeScript pros and cons 🟡

> **Difficulty:** Medium | **Category:** TypeScript fundamentals

### One-sentence answer
TypeScript adds static typing to JavaScript, catching errors at compile time and enabling superior tooling — at the cost of an additional compilation step and some initial complexity.

### Full answer

#### Pros

**1. Compile-time error detection**
```typescript
function add(a: number, b: number): number {
  return a + b;
}

add(1, '2'); // Error: Argument of type 'string' is not assignable to parameter of type 'number'
// Caught before running the code
```

**2. Superior IDE tooling**
- Precise autocomplete — knows what methods/properties are available
- Safe refactoring — rename a property and all usages update
- Inline documentation via types

**3. Self-documenting code**
```typescript
// The function signature documents itself
function fetchUser(id: string): Promise<User> { ... }

// Without TypeScript, you need to read the implementation
function fetchUser(id) { ... }
```

**4. Enables large-scale refactoring**
Types act as a safety net — the compiler finds all places that break when you change a signature.

**5. Gradual adoption**
TypeScript is a superset of JavaScript — you can rename `.js` to `.ts` and add types incrementally. `allowJs` lets you mix both.

**6. Better team collaboration**
Explicit types serve as contracts between team members and between codebases.

#### Cons

**1. Build step required**
TypeScript must be compiled (`tsc`, `babel`, `esbuild`, `swc`) before it runs in browsers/Node. Adds tooling complexity.

**2. Verbose for simple scripts**
Adding types to a 20-line utility script can double the line count.

**3. Learning curve**
Advanced type system features (conditional types, mapped types, infer) have a steep learning curve.

**4. False sense of security**
TypeScript types only exist at compile time — they're erased at runtime. Runtime type errors (API response shapes, JSON parsing) are still possible.

```typescript
const data = JSON.parse(response) as User; // No runtime check — unsafe!
// You should use a runtime validator: zod, io-ts, yup
```

**5. `any` escape hatch can undermine safety**
Overuse of `any` nullifies the benefits.

#### TypeScript compile-time vs runtime

```typescript
// TypeScript types are ERASED at runtime:
interface User { id: number; name: string; }

// This compiles to:
// (nothing — the interface disappears)

// Runtime type checking needs explicit code:
import { z } from 'zod';
const UserSchema = z.object({ id: z.number(), name: z.string() });
const user = UserSchema.parse(apiResponse); // throws if invalid
```

> [!tip] Interview answer template
> "TypeScript's main wins are catching errors at compile time, enabling precise IDE tooling, and making large codebases refactorable with confidence. The main costs are the build step and verbosity for simple cases. The subtle trap is that types are erased at runtime — if you're consuming external data (APIs, JSON), you still need runtime validation with something like Zod."

---

## Type guards 🟢

> **Difficulty:** Easy | **Category:** TypeScript type narrowing
> **Reference:** [TypeScript Handbook — Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)

### One-sentence answer
Type guards are expressions or functions that narrow a variable's type within a conditional block, allowing TypeScript to know the specific type at that point in the code.

### Full answer

#### Built-in type guards

```typescript
// typeof — for primitive types
function process(value: string | number) {
  if (typeof value === 'string') {
    console.log(value.toUpperCase()); // TypeScript knows: string
  } else {
    console.log(value.toFixed(2));    // TypeScript knows: number
  }
}

// instanceof — for class instances
function handleError(error: Error | string) {
  if (error instanceof TypeError) {
    console.log(error.message);  // TypeScript knows: TypeError
  } else if (error instanceof Error) {
    console.log(error.stack);    // TypeScript knows: Error
  } else {
    console.log(error);          // TypeScript knows: string
  }
}

// in — for object property checks
interface Cat { meow(): void; }
interface Dog { bark(): void; }

function makeSound(animal: Cat | Dog) {
  if ('meow' in animal) {
    animal.meow(); // TypeScript knows: Cat
  } else {
    animal.bark(); // TypeScript knows: Dog
  }
}

// Truthiness narrowing
function processInput(value: string | null | undefined) {
  if (value) {
    console.log(value.trim()); // TypeScript knows: string (not null/undefined)
  }
}
```

#### User-defined type guard (type predicate)

```typescript
// The return type "value is Fish" is the type predicate
function isFish(animal: Fish | Bird): animal is Fish {
  return (animal as Fish).swim !== undefined;
}

interface Fish { swim(): void; name: string; }
interface Bird { fly(): void; name: string; }

function move(animal: Fish | Bird) {
  if (isFish(animal)) {
    animal.swim(); // TypeScript knows: Fish
  } else {
    animal.fly();  // TypeScript knows: Bird
  }
}
```

#### Assertion functions (TypeScript 3.7+)

```typescript
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== 'string') {
    throw new Error(`Expected string, got ${typeof value}`);
  }
}

function processValue(value: unknown) {
  assertIsString(value);
  console.log(value.toUpperCase()); // TypeScript knows: string after assertion
}
```

#### Discriminated unions (most powerful pattern)

```typescript
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'rectangle'; width: number; height: number }
  | { kind: 'triangle'; base: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;   // TypeScript knows the full type
    case 'rectangle':
      return shape.width * shape.height;
    case 'triangle':
      return 0.5 * shape.base * shape.height;
    default:
      // Exhaustiveness check
      const _exhaustive: never = shape;
      throw new Error(`Unknown shape: ${_exhaustive}`);
  }
}
```

> [!tip] Interview answer template
> "Type guards are how TypeScript learns more specific types inside a conditional branch. Built-in ones: typeof for primitives, instanceof for classes, in for property checks. For custom logic, you write a function with a type predicate (`value is T`) as its return type. The most powerful pattern is discriminated unions — a shared literal field (like `kind`) that the switch statement narrows on, with exhaustiveness checking via `never`."

---

## Enums 🟡

> **Difficulty:** Medium | **Category:** TypeScript types

### One-sentence answer
Enums define a set of named constants and come in two flavors: numeric enums (default, values are auto-incrementing numbers) and string enums (values are explicit strings) — with string enums being preferred for readability and safety.

### Full answer

#### Numeric enums

```typescript
enum Direction {
  Up,    // 0
  Down,  // 1
  Left,  // 2
  Right  // 3
}

// With explicit values
enum StatusCode {
  OK = 200,
  NotFound = 404,
  ServerError = 500,
}

console.log(Direction.Up);     // 0
console.log(Direction[0]);     // "Up" (reverse mapping)
console.log(StatusCode.OK);    // 200
```

#### String enums (preferred)

```typescript
enum Direction {
  Up = 'UP',
  Down = 'DOWN',
  Left = 'LEFT',
  Right = 'RIGHT',
}

// No reverse mapping for string enums
console.log(Direction.Up);   // 'UP'
// Direction['UP'] → undefined  (no reverse mapping)
```

#### Const enums (compile-time inlining — no runtime object)

```typescript
const enum Color {
  Red,
  Green,
  Blue,
}

let c = Color.Red; // Compiled to: let c = 0; (no enum object in output)
```

#### What enums compile to

```typescript
// TypeScript:
enum Role { Admin = 'ADMIN', User = 'USER' }

// Compiled JavaScript:
var Role;
(function (Role) {
  Role["Admin"] = "ADMIN";
  Role["User"] = "USER";
})(Role || (Role = {}));
```

#### Enum alternatives (modern TypeScript style)

Many TypeScript teams prefer `as const` objects over enums:

```typescript
// Instead of enum:
const DIRECTION = {
  Up: 'UP',
  Down: 'DOWN',
  Left: 'LEFT',
  Right: 'RIGHT',
} as const;

type Direction = typeof DIRECTION[keyof typeof DIRECTION];
// type Direction = 'UP' | 'DOWN' | 'LEFT' | 'RIGHT'

function move(dir: Direction) { ... }
move(DIRECTION.Up);  // 'UP'
move('UP');          // also valid
```

> [!warning] Enum pitfalls
> - Numeric enums are loosely typed: since TypeScript 5.0 `let d: Direction = 99` is an error (99 is not a member), but any `number` variable is still assignable: `const n: number = 99; let d: Direction = n` — no error!
> - Enums generate runtime code (except `const enum`) — unlike most TypeScript
> - String enums require the enum value, not the raw string: `Direction.Up` not `'UP'` (unless using `as const` pattern)

> [!tip] Interview answer template
> "Enums define a set of named constants. Numeric enums are the default and have reverse mapping. String enums are explicit and safer — the values appear in compiled code and logs, making debugging easier. I prefer the `as const` object pattern over enums because it doesn't generate extra runtime code, works well with `typeof`, and the resulting union type accepts both the constant and the raw string value."

---

## unknown vs any vs never 🟡

> **Difficulty:** Medium | **Category:** TypeScript type system

### One-sentence answer
`any` disables type checking entirely; `unknown` is a type-safe alternative to `any` that forces you to narrow before using the value; `never` represents a type that can never occur — used for exhaustiveness checking and unreachable code.

### Full answer

#### `any` — escape hatch (avoid when possible)

```typescript
let value: any = 42;
value.toUpperCase();    // No error — TypeScript stops checking
value.foo.bar.baz();   // No error — even if it will crash at runtime
value = 'hello';       // Fine
value = {};            // Fine

// any is contagious:
function process(x: any) {
  return x.name; // return type is also 'any'
}
const result = process(42);
result.toUpperCase(); // No error, but crashes at runtime
```

#### `unknown` — safe top type

`unknown` is like `any` but you MUST narrow the type before using it.

```typescript
let value: unknown = fetchFromAPI();

// TypeScript FORCES you to check the type:
value.toUpperCase(); // Error: Object is of type 'unknown'

// You must narrow first:
if (typeof value === 'string') {
  value.toUpperCase(); // OK — narrowed to string
}

if (value instanceof Error) {
  console.log(value.message); // OK — narrowed to Error
}

// Use for: API responses, JSON.parse, catch blocks
try {
  riskyOperation();
} catch (err: unknown) {
  if (err instanceof Error) {
    console.error(err.message); // safe access
  }
}
```

#### `never` — bottom type (empty set of values)

`never` represents a value that can never exist. A function returning `never` either throws or loops forever.

```typescript
// Function that always throws
function throwError(message: string): never {
  throw new Error(message); // never returns
}

// Infinite loop
function infiniteLoop(): never {
  while (true) {}
}

// Exhaustiveness checking — the most common use case
type Status = 'active' | 'inactive' | 'pending';

function handleStatus(status: Status): string {
  switch (status) {
    case 'active':   return 'Active';
    case 'inactive': return 'Inactive';
    case 'pending':  return 'Pending';
    default:
      // If all cases are handled, status is 'never' here
      // If you add 'suspended' to Status and forget to handle it,
      // TypeScript will error: Type 'suspended' is not assignable to type 'never'
      const _exhaustiveCheck: never = status;
      throw new Error(`Unhandled status: ${status}`);
  }
}
```

#### Comparison table

| | `any` | `unknown` | `never` |
|---|---|---|---|
| Assignable from | Anything | Anything | Nothing |
| Assignable to | Anything | Only `any`/`unknown` | Anything |
| Type checking | Disabled | Enforced | N/A |
| Use case | Legacy code, escape hatch | Safe dynamic values | Exhaustiveness, unreachable code |
| Operations without narrowing | Allowed | Error | N/A |

> [!tip] Interview answer template
> "Think of them as positions on the type hierarchy. `any` is outside the system entirely — it opts out of type checking in both directions. `unknown` is the type-safe top: you can assign anything to it, but you can't do anything with it until you narrow. `never` is the bottom: nothing can be assigned to it — I use it for exhaustiveness checks in switch statements to ensure all union cases are handled."

---

## Interface vs Type 🔴

> **Difficulty:** Hard | **Category:** TypeScript type system
> **Reference:** [TypeScript Handbook — Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)

### One-sentence answer
Both `interface` and `type` can describe object shapes, but interfaces support declaration merging and are open (extendable), while type aliases are closed and can represent any type — primitives, unions, intersections, tuples, and more.

### Full answer

#### What they share

```typescript
// Both can describe object shapes
interface UserInterface {
  id: number;
  name: string;
}

type UserType = {
  id: number;
  name: string;
};

// Both can be extended/composed
interface AdminInterface extends UserInterface {
  permissions: string[];
}

type AdminType = UserType & { permissions: string[] };

// Both can be used as function parameter types
function greet(user: UserInterface) { ... }
function greet(user: UserType) { ... }

// Both can be generic
interface ApiResponse<T> {
  data: T;
  status: number;
}

type ApiResponse<T> = {
  data: T;
  status: number;
};
```

#### Key differences

**1. Declaration merging (interface only)**

```typescript
// Interface can be declared multiple times — TypeScript merges them
interface Window {
  customProp: string;
}
interface Window {
  anotherProp: number;
}
// Result: Window has both customProp and anotherProp

// Type alias CANNOT be redeclared:
type Window = { customProp: string };
type Window = { anotherProp: number }; // Error: Duplicate identifier 'Window'
```

**2. Type aliases can express things interfaces cannot**

```typescript
// Union types
type ID = string | number;
type Status = 'active' | 'inactive' | 'pending';

// Intersection of non-objects
type Nullable<T> = T | null;

// Tuples
type Pair = [string, number];
type RGB = [red: number, green: number, blue: number];

// Conditional types
type IsString<T> = T extends string ? true : false;

// Mapped types
type Readonly<T> = { readonly [K in keyof T]: T[K] };

// Template literal types
type EventName = `on${Capitalize<string>}`;
```

**3. Error messages**

Interfaces tend to produce cleaner, more readable error messages because TypeScript shows the interface name rather than expanding its structure.

#### When to use which

| Use case | Recommendation |
|---|---|
| Object shapes in a library/public API | `interface` (declaration merging, extensibility) |
| React component props | `interface` (convention in most codebases) |
| Union or intersection types | `type` (interfaces can't do this) |
| Tuples | `type` |
| Utility/computed types | `type` |
| Extending third-party types | `interface` (declaration merging) |
| Anything else | Either — pick one and be consistent |

```typescript
// Practical example: component props
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
}

// Practical example: API response shape (type for the union)
type ApiResult<T> =
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };
```

> [!tip] Interview answer template
> "The main practical differences: interfaces support declaration merging (useful for augmenting third-party types), while type aliases can represent unions, intersections, tuples, conditional types, and mapped types — things interfaces simply can't do. For object shapes, I use interfaces by convention; for anything involving unions or computed/utility types, I use `type`. The key is consistency within a codebase."

---

## Decorators 🔴

> **Difficulty:** Hard | **Category:** TypeScript / Metaprogramming

### One-sentence answer
Decorators are a TypeScript (and stage-3 JavaScript) feature that let you add metadata and modify the behavior of classes, methods, properties, and parameters using the `@expression` syntax.

### Full answer

#### Enable decorators

```json
// tsconfig.json (legacy experimental decorators)
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

> [!note] Decorators in 2024+
> TypeScript 5.0 added support for the TC39 Stage 3 decorators proposal — a new, cleaner API. The examples below use legacy decorators (still widely used in NestJS, Angular, TypeORM).

#### Types of decorators

**Class decorator**

```typescript
// A decorator is a function that receives the target it decorates
function Sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

function Injectable(constructor: Function) {
  // Register class for dependency injection
  DIContainer.register(constructor);
}

@Sealed
@Injectable
class BankAccount {
  constructor(public balance: number) {}
}
```

**Method decorator**

```typescript
function Log(target: any, key: string, descriptor: PropertyDescriptor) {
  const originalMethod = descriptor.value;

  descriptor.value = function (...args: any[]) {
    console.log(`Calling ${key} with`, args);
    const result = originalMethod.apply(this, args);
    console.log(`${key} returned`, result);
    return result;
  };

  return descriptor;
}

function Throttle(ms: number) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    let lastRun = 0;
    const original = descriptor.value;

    descriptor.value = function (...args: any[]) {
      const now = Date.now();
      if (now - lastRun >= ms) {
        lastRun = now;
        return original.apply(this, args);
      }
    };
    return descriptor;
  };
}

class UserService {
  @Log
  @Throttle(1000)
  getUser(id: string) {
    return fetch(`/api/users/${id}`);
  }
}
```

**Property decorator**

```typescript
function Required(target: any, propertyKey: string) {
  // Store metadata that this property is required
  Reflect.defineMetadata('required', true, target, propertyKey);
}

class User {
  @Required
  name: string;

  @Required
  email: string;
}
```

**Parameter decorator**

```typescript
function Validate(target: any, methodName: string, paramIndex: number) {
  // Mark which parameter needs validation
  Reflect.defineMetadata('validate:param', paramIndex, target, methodName);
}

class UserController {
  createUser(@Validate name: string, email: string) { ... }
}
```

#### Real-world usage

```typescript
// NestJS — decorators as the core building blocks
@Controller('users')
@UseGuards(AuthGuard)
export class UsersController {
  constructor(private usersService: UsersService) {}

  @Get(':id')
  @Roles('admin')
  findOne(@Param('id') id: string): Promise<User> {
    return this.usersService.findOne(id);
  }
}

// TypeORM
@Entity()
class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true })
  email: string;

  @CreateDateColumn()
  createdAt: Date;
}
```

> [!tip] Interview answer template
> "Decorators are annotations that modify or extend the behavior of classes, methods, properties, or parameters. They're functions that receive metadata about what they're decorating. I use them most often via frameworks — NestJS uses them for routing and dependency injection, TypeORM for entity mapping. Under the hood, they're function factories that wrap or augment the target and can store metadata via `Reflect.metadata`."

---

## Generics 🔴

> **Difficulty:** Hard | **Category:** TypeScript type system

### One-sentence answer
Generics are type parameters that let you write reusable, type-safe functions, classes, and interfaces that work with multiple types while preserving the specific type information throughout — rather than resorting to `any`.

### Full answer

#### Basic generics

```typescript
// Without generics — loses type information
function identity(value: any): any {
  return value;
}
const result = identity(42); // result: any — type info lost

// With generics — type is preserved
function identity<T>(value: T): T {
  return value;
}
const n = identity(42);       // n: number (inferred)
const s = identity('hello');  // s: string (inferred)
const b = identity<boolean>(true); // explicit type argument
```

#### Generic functions

```typescript
// Generic array utilities
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

function last<T>(arr: T[]): T | undefined {
  return arr[arr.length - 1];
}

function zip<A, B>(arrA: A[], arrB: B[]): [A, B][] {
  return arrA.map((a, i) => [a, arrB[i]]);
}

zip(['a', 'b'], [1, 2]); // [['a', 1], ['b', 2]] — typed as [string, number][]

// Practical: type-safe API wrapper
async function fetchJSON<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as Promise<T>;
}

interface User { id: number; name: string; }
const user = await fetchJSON<User>('/api/users/1'); // user: User
```

#### Generic constraints

```typescript
// T must have a .length property
function logLength<T extends { length: number }>(value: T): T {
  console.log(value.length);
  return value;
}

logLength('hello');         // OK — string has .length
logLength([1, 2, 3]);       // OK — array has .length
logLength({ length: 5 });   // OK
logLength(42);              // Error — number has no .length

// T must be a key of U
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: 'Alice' };
getProperty(user, 'name');  // string
getProperty(user, 'id');    // number
getProperty(user, 'foo');   // Error — 'foo' is not a key of user
```

#### Generic interfaces and classes

```typescript
// Generic interface
interface Repository<T, ID = number> {
  findById(id: ID): Promise<T | null>;
  findAll(): Promise<T[]>;
  save(entity: T): Promise<T>;
  delete(id: ID): Promise<void>;
}

// Implementation
class UserRepository implements Repository<User> {
  async findById(id: number): Promise<User | null> { ... }
  async findAll(): Promise<User[]> { ... }
  async save(user: User): Promise<User> { ... }
  async delete(id: number): Promise<void> { ... }
}

// Generic class
class Stack<T> {
  private items: T[] = [];

  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
  isEmpty(): boolean { return this.items.length === 0; }
  get size(): number { return this.items.length; }
}

const numStack = new Stack<number>();
numStack.push(1);
numStack.push(2);
numStack.pop(); // number
```

#### Default type parameters

```typescript
interface ApiResponse<T = unknown> {
  data: T;
  status: number;
  message: string;
}

// With default, T is unknown when not specified
const res: ApiResponse = { data: {}, status: 200, message: 'OK' };
// With explicit T
const res: ApiResponse<User> = { data: { id: 1, name: 'Alice' }, status: 200, message: 'OK' };
```

> [!tip] Interview answer template
> "Generics let you write code that works with multiple types while preserving type information — the type equivalent of function parameters. The classic case is a typed fetch wrapper: `fetchJSON<User>(url)` returns `Promise<User>` instead of `Promise<any>`. Constraints (`extends`) let you restrict what types are allowed — `K extends keyof T` is the foundation of most utility types. I think of `<T>` as a placeholder the compiler fills in at each call site."

---

## Utility Types (Partial, Required, Pick, Omit, Record, etc.) 🟡

> **Difficulty:** Medium | **Category:** TypeScript utility types
> **Reference:** [TypeScript Handbook — Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

### Full answer

#### `Partial<T>` — all properties optional

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

type PartialUser = Partial<User>;
// { id?: number; name?: string; email?: string; role?: 'admin' | 'user'; }

// Practical use: update function (only send changed fields)
function updateUser(id: number, changes: Partial<User>): Promise<User> {
  return api.patch(`/users/${id}`, changes);
}
updateUser(1, { name: 'Alice' }); // OK — no need to send all fields
```

#### `Required<T>` — all properties required

```typescript
interface Config {
  host?: string;
  port?: number;
  timeout?: number;
}

type RequiredConfig = Required<Config>;
// { host: string; port: number; timeout: number; }
```

#### `Pick<T, K>` — select specific properties

```typescript
type UserPreview = Pick<User, 'id' | 'name'>;
// { id: number; name: string; }

// Practical: API response DTOs
type CreateUserDto = Pick<User, 'name' | 'email'>;
```

#### `Omit<T, K>` — exclude specific properties

```typescript
type UserWithoutRole = Omit<User, 'role'>;
// { id: number; name: string; email: string; }

type PublicUser = Omit<User, 'id' | 'role'>;
// { name: string; email: string; }
```

#### `Record<K, V>` — dictionary/map type

```typescript
type PageViews = Record<string, number>;
// { [key: string]: number }

type RolePermissions = Record<'admin' | 'user' | 'guest', string[]>;
// { admin: string[]; user: string[]; guest: string[]; }

const permissions: RolePermissions = {
  admin: ['read', 'write', 'delete'],
  user: ['read', 'write'],
  guest: ['read'],
};
```

#### `Readonly<T>` — immutable

```typescript
type ImmutableUser = Readonly<User>;
// All properties become readonly

const user: ImmutableUser = { id: 1, name: 'Alice', email: 'a@b.com', role: 'user' };
user.name = 'Bob'; // Error: Cannot assign to 'name' because it is a read-only property
```

#### `Exclude<T, U>` and `Extract<T, U>`

```typescript
type StringOrNumber = string | number | boolean;

type OnlyStringOrNumber = Exclude<StringOrNumber, boolean>;
// string | number

type OnlyBoolean = Extract<StringOrNumber, boolean>;
// boolean

// Practical: filter union types
type NonNullable<T> = Exclude<T, null | undefined>; // built-in utility type
```

#### `NonNullable<T>`

```typescript
type MaybeString = string | null | undefined;
type DefinitelyString = NonNullable<MaybeString>; // string
```

#### `ReturnType<T>` and `Parameters<T>`

```typescript
function fetchUser(id: string, options?: RequestInit): Promise<User> { ... }

type FetchUserReturn = ReturnType<typeof fetchUser>; // Promise<User>
type FetchUserParams = Parameters<typeof fetchUser>; // [id: string, options?: RequestInit]

// Practical: extract return type from complex function
type RouterHandler = (req: Request, res: Response) => void;
type HandlerParams = Parameters<RouterHandler>; // [req: Request, res: Response]
```

#### `Awaited<T>` — unwrap Promise

```typescript
async function fetchUsers(): Promise<User[]> { ... }

type Users = Awaited<ReturnType<typeof fetchUsers>>; // User[]
```

> [!tip] Interview answer template
> "Utility types are pre-built generic types in TypeScript's standard library. The ones I use most: `Partial` for update payloads (make everything optional), `Pick`/`Omit` to derive subset types from a base (DRY principle — one source of truth), `Record` for dictionaries, and `ReturnType`/`Awaited` to extract types from functions. They're all implemented with mapped types and conditional types under the hood."

---

## keyof and typeof 🟡

> **Difficulty:** Medium | **Category:** TypeScript type operators

### One-sentence answer
`keyof` produces a union of all keys of a type as string/number literals; `typeof` (in type position) extracts the TypeScript type of a value.

### Full answer

#### `keyof` — key union type

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

type UserKeys = keyof User;
// 'id' | 'name' | 'email'

// Practical: safe property access
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user: User = { id: 1, name: 'Alice', email: 'alice@example.com' };
getProperty(user, 'name');  // string — TypeScript knows the exact return type
getProperty(user, 'id');    // number
getProperty(user, 'foo');   // Error: 'foo' is not keyof User

// keyof with index signatures
type Dict = { [key: string]: number };
type DictKey = keyof Dict; // string | number (number because JS converts numeric keys)

// keyof any = string | number | symbol
```

#### `typeof` in type position

```typescript
// typeof at runtime (JavaScript): returns a string
console.log(typeof 42);         // 'number'
console.log(typeof 'hello');    // 'string'

// typeof in TYPE position (TypeScript): extracts the type
const config = {
  host: 'localhost',
  port: 3000,
  debug: true,
};

type Config = typeof config;
// { host: string; port: number; debug: boolean; }

// Very useful for functions
function createUser(name: string, role: 'admin' | 'user') {
  return { name, role, createdAt: new Date() };
}

type User = ReturnType<typeof createUser>;
// { name: string; role: 'admin' | 'user'; createdAt: Date; }
```

#### `keyof typeof` — the most common combo

```typescript
const COLORS = {
  Red: '#FF0000',
  Green: '#00FF00',
  Blue: '#0000FF',
} as const;

type ColorName = keyof typeof COLORS;
// 'Red' | 'Green' | 'Blue'

type ColorValue = typeof COLORS[keyof typeof COLORS];
// '#FF0000' | '#00FF00' | '#0000FF'

function getColor(name: ColorName): string {
  return COLORS[name];
}

// Enum-like pattern with full type safety:
getColor('Red');    // OK
getColor('Purple'); // Error
```

#### Indexed access types

```typescript
interface Order {
  id: number;
  status: 'pending' | 'shipped' | 'delivered';
  items: { productId: string; qty: number }[];
}

type OrderStatus = Order['status'];          // 'pending' | 'shipped' | 'delivered'
type OrderItem = Order['items'][number];     // { productId: string; qty: number }
type ItemQty = Order['items'][number]['qty']; // number
```

> [!tip] Interview answer template
> "`keyof` gives you the union of all property names of a type — essential for generic property accessors. `typeof` in type position extracts the static type of any value — great for deriving types from constants or function return values rather than writing them out twice. The `keyof typeof someObject` combo is how you get a union of an object's keys as literal string types."

---

## Conditional Types 🔴

> **Difficulty:** Hard | **Category:** TypeScript advanced types

### One-sentence answer
Conditional types are TypeScript's ternary operator for types — `T extends U ? X : Y` — enabling type-level logic that resolves to different types based on whether `T` is assignable to `U`.

### Full answer

#### Basic syntax

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;  // false
type C = IsString<'hello'>; // true ('hello' extends string)
```

#### `infer` — extract types from conditional branches

`infer` lets you capture and name a type that TypeScript infers within the conditional:

```typescript
// Extract the return type of a function
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type Result = ReturnType<() => string>; // string
type Result2 = ReturnType<(x: number) => boolean>; // boolean

// Extract the element type of an array
type ElementType<T> = T extends (infer E)[] ? E : never;

type Item = ElementType<string[]>; // string
type Item2 = ElementType<number[]>; // number

// Unwrap a Promise
type Awaited<T> = T extends Promise<infer U> ? Awaited<U> : T; // recursive!

type Inner = Awaited<Promise<Promise<string>>>; // string
```

#### Distributive conditional types

When a conditional type is applied to a union, it distributes over each member:

```typescript
type NonNullable<T> = T extends null | undefined ? never : T;

type A = NonNullable<string | null | undefined>;
// = (string extends null | undefined ? never : string)
// | (null extends null | undefined ? never : null)
// | (undefined extends null | undefined ? never : undefined)
// = string | never | never
// = string

// Practical: filter union types
type OnlyStrings<T> = T extends string ? T : never;
type StringsOnly = OnlyStrings<string | number | boolean>; // string
```

#### Preventing distribution (wrap in tuple)

```typescript
// Distribute: applies per-member
type Naked<T> = T extends string ? true : false;
type D = Naked<string | number>; // boolean (true | false)

// Non-distributive: treats the whole union at once
type Wrapped<T> = [T] extends [string] ? true : false;
type E = Wrapped<string | number>; // false (string | number is not assignable to string)
```

#### Real-world conditional type examples

```typescript
// Deep readonly
type DeepReadonly<T> = T extends (infer U)[]
  ? ReadonlyArray<DeepReadonly<U>>
  : T extends object
  ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;

// Flatten nested arrays
type Flatten<T> = T extends Array<infer U> ? Flatten<U> : T;
type Flat = Flatten<string[][][]>; // string

// Get the keys of T that have values of type V
type KeysOfType<T, V> = {
  [K in keyof T]: T[K] extends V ? K : never;
}[keyof T];

interface Form {
  name: string;
  age: number;
  email: string;
  verified: boolean;
}

type StringKeys = KeysOfType<Form, string>; // 'name' | 'email'
type NumberKeys = KeysOfType<Form, number>; // 'age'
```

> [!tip] Interview answer template
> "Conditional types are the type system's ternary: `T extends U ? X : Y`. The killer feature is `infer` — it lets you capture a type inside a structural match, which is how `ReturnType` and `Awaited` are built. The other key behavior is distribution over unions: applying a conditional type to `A | B` applies it to each member. I mostly use them for utility types — filtering union members, extracting nested types, or building `DeepReadonly`."

---

## Mapped Types 🔴

> **Difficulty:** Hard | **Category:** TypeScript advanced types

### One-sentence answer
Mapped types create new types by iterating over the keys of an existing type and transforming each key's value type, modifiers (readonly/optional), or the key itself — they are the basis of most utility types like `Partial`, `Readonly`, and `Record`.

### Full answer

#### Basic syntax

```typescript
// [K in keyof T]: ... iterates over all keys of T
type Readonly<T> = {
  readonly [K in keyof T]: T[K];
};

type Partial<T> = {
  [K in keyof T]?: T[K];
};

type Required<T> = {
  [K in keyof T]-?: T[K]; // -? removes optionality
};

type Mutable<T> = {
  -readonly [K in keyof T]: T[K]; // -readonly removes readonly
};
```

#### Modifier prefixes: `+` and `-`

```typescript
// + adds a modifier (implicit default)
// - removes a modifier

type AllOptional<T>    = { [K in keyof T]+?: T[K] };  // same as Partial
type AllRequired<T>    = { [K in keyof T]-?: T[K] };  // same as Required
type AllReadonly<T>    = { +readonly [K in keyof T]: T[K] }; // same as Readonly
type AllMutable<T>     = { -readonly [K in keyof T]: T[K] };
```

#### Value type transformation

```typescript
// Make all values nullable
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

// Make all values Promises
type Promisify<T> = {
  [K in keyof T]: Promise<T[K]>;
};

// Make all values into getter functions
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface User { name: string; age: number; }
type UserGetters = Getters<User>;
// { getName: () => string; getAge: () => number; }
```

#### Key remapping with `as` (TypeScript 4.1+)

```typescript
// Rename keys with template literal types
type EventMap<T> = {
  [K in keyof T as `on${Capitalize<string & K>}`]: (value: T[K]) => void;
};

interface FormState {
  name: string;
  email: string;
  age: number;
}

type FormEvents = EventMap<FormState>;
// {
//   onName: (value: string) => void;
//   onEmail: (value: string) => void;
//   onAge: (value: number) => void;
// }

// Filter keys by type using 'as' + conditional type
type OnlyStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

type StringFields = OnlyStrings<FormState>;
// { name: string; email: string; } — age is filtered out
```

#### Combining mapped types with conditional types

```typescript
// Deep partial — makes all nested properties optional
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

interface Config {
  server: {
    host: string;
    port: number;
    tls: {
      enabled: boolean;
      cert: string;
    };
  };
  debug: boolean;
}

type PartialConfig = DeepPartial<Config>;
// All nested properties are optional
// Great for config merging / patch operations

// Practical: form validation errors
type FormErrors<T> = {
  [K in keyof T]?: T[K] extends object
    ? FormErrors<T[K]>
    : string;
};

type UserFormErrors = FormErrors<{ name: string; address: { street: string; city: string } }>;
// { name?: string; address?: { street?: string; city?: string } }
```

> [!tip] Interview answer template
> "Mapped types iterate over the keys of an existing type and transform them. The syntax is `[K in keyof T]: SomeTransformation`. With `-?` and `-readonly` you can remove modifiers. The `as` clause (TS 4.1+) lets you rename keys with template literals or filter them out with a conditional type returning `never`. Mapped types + conditional types + `infer` is the combination that powers the entire TypeScript utility type library."
