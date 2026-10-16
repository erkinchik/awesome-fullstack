> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Тестирование]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Testing Interview Prep

> [!important]
> Testing questions appear in almost every senior backend interview. Interviewers want to know you write tests habitually, understand the trade-offs between different testing strategies, and can reason about test quality — not just coverage numbers.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Q1 — Unit vs Integration vs E2E Tests]] | 🟢 Easy |
| 2 | [[#Q2 — Test Pyramid and Testing Trophy]] | 🟡 Medium |
| 3 | [[#Q3 — Mocking vs Stubbing vs Spying]] | 🟡 Medium |
| 4 | [[#Q4 — TDD — Red-Green-Refactor]] | 🟡 Medium |
| 5 | [[#Q5 — Code Coverage — What It Measures and Its Limitations]] | 🟡 Medium |
| 6 | [[#Q6 — Testing in NestJS]] | 🔴 High priority |
| 7 | [[#Q7 — Jest Basics]] | 🟢 Easy |
| 8 | [[#Q8 — Testing Async Code]] | 🟡 Medium |
| 9 | [[#Q9 — Database Testing Strategies]] | 🔴 High priority |
| 10 | [[#Q10 — Contract Testing (Pact)]] | 🔴 High priority |
| 11 | [[#Q11 — Performance and Load Testing]] | 🟡 Medium |

---

## Q1 — Unit vs Integration vs E2E Tests

🟢 **Difficulty: Easy** | Almost always the opening testing question

### What is the difference between unit, integration, and end-to-end tests?

**Unit Tests** — test a single unit of code (function, class, module) in complete isolation. All dependencies are mocked.

```typescript
// Unit test — UserService.createUser in isolation
// The repository is mocked — no real database
describe('UserService', () => {
  let service: UserService;
  let mockUserRepository: jest.Mocked<UserRepository>;

  beforeEach(() => {
    mockUserRepository = {
      findOne: jest.fn(),
      save: jest.fn(),
    } as any;

    service = new UserService(mockUserRepository);
  });

  it('should throw if email already exists', async () => {
    mockUserRepository.findOne.mockResolvedValue({ id: 1, email: 'test@test.com' });

    await expect(service.createUser({ email: 'test@test.com', password: 'pass' }))
      .rejects.toThrow(ConflictException);

    expect(mockUserRepository.save).not.toHaveBeenCalled();
  });
});
```

**Integration Tests** — test how multiple units work together. May use real dependencies (database, Redis) or test multiple layers of your application simultaneously.

```typescript
// Integration test — HTTP request goes through controller → service → real DB
describe('POST /users (integration)', () => {
  let app: INestApplication;
  let userRepo: Repository<User>;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [AppModule], // real module with real DB connection
    }).compile();

    app = module.createNestApplication();
    await app.init();
    userRepo = module.get(getRepositoryToken(User)); // real TypeORM repository
  });

  it('should create a user and return 201', async () => {
    const response = await request(app.getHttpServer())
      .post('/users')
      .send({ email: 'new@test.com', password: 'Password1!' })
      .expect(201);

    expect(response.body).toMatchObject({ id: expect.any(Number), email: 'new@test.com' });

    // Verify it's actually in the database
    const user = await userRepo.findOne({ where: { email: 'new@test.com' } });
    expect(user).not.toBeNull(); // findOne returns null (not undefined) when nothing is found
  });
});
```

**End-to-End (E2E) Tests** — test the entire application stack as a user would experience it. Often run in a browser or against a fully deployed environment.

```typescript
// E2E test with Playwright — tests the actual browser flow
test('user can register and log in', async ({ page }) => {
  await page.goto('https://app.example.com/register');
  await page.fill('[name=email]', 'user@test.com');
  await page.fill('[name=password]', 'Password1!');
  await page.click('[type=submit]');

  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('h1')).toContainText('Welcome');
});
```

**Comparison:**

| | Unit | Integration | E2E |
|---|---|---|---|
| Speed | Very fast (ms) | Moderate (seconds) | Slow (seconds–minutes) |
| Isolation | Total | Partial | None |
| Maintenance | Low | Medium | High |
| Confidence | Tests logic | Tests wiring | Tests real user flows |
| Flakiness | Very low | Low | Can be high |
| Cost to write | Low | Medium | High |

---

## Q2 — Test Pyramid and Testing Trophy

🟡 **Difficulty: Medium** | Shows strategic understanding of testing

### What is the test pyramid? What is the testing trophy?

**Test Pyramid (Martin Fowler, Mike Cohn)** — a model suggesting you should have many unit tests, fewer integration tests, and very few E2E tests.

```
        /\
       /E2E\          ← Few (slow, expensive, fragile)
      /------\
     /Integr. \       ← Some (moderate speed/cost)
    /----------\
   /   Unit     \     ← Many (fast, cheap, isolated)
  /──────────────\
```

**Rationale:**
- Unit tests are fast, cheap to write, and easy to pinpoint failures
- E2E tests are slow, flaky (network/browser issues), and expensive to maintain
- A pyramid gives fast feedback loops

**Testing Trophy (Kent C. Dodds)** — an alternative model that emphasizes **integration tests** as the sweet spot, inspired by React Testing Library's philosophy.

```
          [ E2E ]          ← Few (critical user paths)
     [  Integration  ]     ← Most tests here (high confidence, reasonable speed)
         [ Unit ]          ← Some (complex algorithms, pure functions)
   [ Static analysis ]     ← Base: TypeScript, ESLint (catch typos/type errors for free)
```

**Rationale:**
- Integration tests give more confidence per test than unit tests (test real behavior, not implementation details)
- Tests should resemble how users interact with the software
- Over-mocking in unit tests leads to tests that pass even when the real wiring is broken

> [!tip]
> When asked which you prefer, don't pick one dogmatically. A strong answer: "I lean toward the trophy model for business logic — integration tests catch the bugs that unit tests with mocks miss. But I always use unit tests for complex pure functions (algorithms, transformations) where they're faster and easier to reason about."

---

## Q3 — Mocking vs Stubbing vs Spying

🟡 **Difficulty: Medium** | Terminology precision matters here

### What is the difference between a mock, stub, and spy?

These terms come from Gerard Meszaros' book "xUnit Test Patterns" and are often used loosely. Precise definitions:

**Stub** — a pre-programmed replacement that returns canned responses. You only care about the output. No verification of how it was called.

```typescript
// Stub: just returns a fixed value, we don't assert on how it was called
const userRepositoryStub = {
  findOne: async (id: number) => ({ id, email: 'test@test.com', name: 'Alice' }),
  save: async (user: User) => user,
};

// Usage in test
const service = new UserService(userRepositoryStub as any);
const user = await service.getUser(1); // returns stub data
expect(user.email).toBe('test@test.com');
// We don't care if findOne was called once or multiple times
```

**Mock** — a replacement that has pre-programmed expectations. The test fails if the mock was not called as expected (behavior verification).

```typescript
// Mock: we assert that specific calls were made
const mockEmailService = {
  sendWelcomeEmail: jest.fn(), // jest mock function
};

// After the action:
expect(mockEmailService.sendWelcomeEmail).toHaveBeenCalledTimes(1); // toHaveBeenCalledOnce() is Vitest / jest-extended, not core Jest
expect(mockEmailService.sendWelcomeEmail).toHaveBeenCalledWith({
  to: 'new@user.com',
  name: 'Alice',
});
// If sendWelcomeEmail was not called, the test fails
```

**Spy** — wraps a real implementation, recording how it was called without replacing its behavior. Useful to verify side effects while still running real code.

```typescript
// Spy: wraps the real implementation
const emailService = new RealEmailService();
const sendSpy = jest.spyOn(emailService, 'sendWelcomeEmail');
// OR — spy and replace implementation
// const sendSpy = jest.spyOn(emailService, 'sendWelcomeEmail')
//   .mockResolvedValue(undefined); // replace to avoid real emails in tests

await userService.createUser({ email: 'alice@test.com' });

expect(sendSpy).toHaveBeenCalledWith(expect.objectContaining({ to: 'alice@test.com' }));
sendSpy.mockRestore(); // restore original implementation
```

**Fake** — a working simplified implementation (e.g., an in-memory database instead of a real one):

```typescript
// Fake: real working logic, not the production implementation
class InMemoryUserRepository implements UserRepository {
  private users: User[] = [];

  async findOne(id: number) {
    return this.users.find(u => u.id === id) ?? null;
  }

  async save(user: User) {
    const existing = this.users.findIndex(u => u.id === user.id);
    if (existing >= 0) {
      this.users[existing] = user;
    } else {
      this.users.push({ ...user, id: this.users.length + 1 });
    }
    return user;
  }
}
```

> [!tip]
> In everyday conversation, "mock" is used to mean any test double. That's fine. But in an interview, showing you know the distinctions (stub = canned output, mock = behavioral expectations, spy = wraps real code) signals depth. Also: **prefer fakes over mocks** for repositories — fakes are more realistic and less brittle.

---

## Q4 — TDD — Red-Green-Refactor

🟡 **Difficulty: Medium** | Philosophy and process question

### What is Test-Driven Development and the red-green-refactor cycle?

**TDD (Test-Driven Development)** is a development practice where you write failing tests **before** writing the implementation code.

**The cycle:**

```
  🔴 RED     → Write a failing test that describes the desired behavior
  🟢 GREEN   → Write the minimum code to make the test pass
  🔵 REFACTOR → Improve the code (extract, rename, simplify) — tests stay green
  → Repeat
```

**Worked example:**

```typescript
// Step 1 — RED: Write the test first (FizzBuzz)
describe('fizzBuzz', () => {
  it('returns "Fizz" for multiples of 3', () => {
    expect(fizzBuzz(3)).toBe('Fizz');   // fails — function doesn't exist
    expect(fizzBuzz(9)).toBe('Fizz');
  });

  it('returns "Buzz" for multiples of 5', () => {
    expect(fizzBuzz(5)).toBe('Buzz');
    expect(fizzBuzz(10)).toBe('Buzz');
  });

  it('returns "FizzBuzz" for multiples of 15', () => {
    expect(fizzBuzz(15)).toBe('FizzBuzz');
  });

  it('returns the number as string otherwise', () => {
    expect(fizzBuzz(1)).toBe('1');
    expect(fizzBuzz(7)).toBe('7');
  });
});

// Step 2 — GREEN: Minimum code to pass
function fizzBuzz(n: number): string {
  if (n % 15 === 0) return 'FizzBuzz';
  if (n % 3 === 0) return 'Fizz';
  if (n % 5 === 0) return 'Buzz';
  return String(n);
}
// All tests pass

// Step 3 — REFACTOR: Code is already clean here — no refactoring needed
// In real scenarios: extract constants, split functions, improve naming
```

**Benefits of TDD:**
- Forces you to think about the API/interface before implementation
- Tests serve as living documentation
- Immediate feedback loop — you know when you've broken something
- Encourages small, focused functions (hard-to-test code often signals poor design)
- Gives confidence to refactor

**When TDD is harder to apply:**
- Exploratory/spike code (when you don't know the shape of the solution yet)
- UI/visual components (use snapshot tests or visual regression tools)
- Integration with external systems (write the test, but run it less frequently)

> [!tip]
> Interviewers often ask: "Do you practice TDD on every feature?" Honest answer: "I use TDD most consistently for business logic and algorithms where the requirements are clear upfront. For exploratory work or complex integrations, I sometimes write tests after getting a working prototype, then refactor."

---

## Q5 — Code Coverage — What It Measures and Its Limitations

🟡 **Difficulty: Medium**

### What does code coverage measure and what are its limitations?

Code coverage is a metric indicating what percentage of your source code is executed by your test suite.

**Types of coverage:**

| Type | What it measures |
|---|---|
| **Statement** | Individual statements executed |
| **Branch** | Each branch of conditionals (if/else, ternary, switch) |
| **Function** | Functions called at least once |
| **Line** | Lines executed |

```typescript
// Example — what does 100% line coverage NOT catch?
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error('Division by zero');
  }
  return a / b;
}

// This test achieves 100% line AND branch coverage
it('divides correctly', () => {
  expect(divide(10, 2)).toBe(5);
  expect(() => divide(10, 0)).toThrow();
});

// BUT: coverage says nothing about the quality of assertions
it('achieves 100% coverage but asserts nothing meaningful', () => {
  divide(10, 2); // called — but no expect()!
  try { divide(10, 0); } catch {} // branch covered — but behavior not verified
});
```

**Limitations of coverage:**

1. **100% coverage ≠ bug-free** — you can cover every line without testing meaningful behaviors
2. **Coverage doesn't check edge cases** — `divide(0.1 + 0.2, 0.3)` might expose floating point issues
3. **Mocks skew coverage** — mocking DB calls gives coverage credit without testing real DB interaction
4. **Doesn't measure correctness** — a test that calls a function but makes no assertions still counts
5. **Gameable metric** — teams chasing coverage targets often write low-quality tests just to hit numbers

**Healthy approach:**

```typescript
// Prefer mutation testing (Stryker) to validate test quality
// Stryker mutates your source code (changes + to -, true to false, etc.)
// and verifies that your tests fail — if they don't, your tests are weak

// Good coverage thresholds for CI (not dogmatic):
// jest.config.ts
export default {
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 85,
      lines: 85,
      statements: 85,
    },
  },
};
```

> [!tip]
> Strong answer: "I use coverage as a **smell detector** — if coverage drops significantly, something is probably untested. But I don't optimize for coverage numbers. I optimize for **confidence**: can I refactor this code and trust the tests will catch regressions? That's the real measure."

---

## Q6 — Testing in NestJS

🔴 **High Priority** | Must-know for NestJS roles

### How do you test NestJS applications with `@nestjs/testing`?

NestJS provides a `TestingModule` that creates a test version of your dependency injection container, allowing you to swap real providers for mocks.

**Unit testing a service:**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Repository } from 'typeorm';

describe('UsersService', () => {
  let service: UsersService;
  let repo: jest.Mocked<Repository<User>>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        {
          provide: getRepositoryToken(User),       // override TypeORM repository
          useValue: {
            findOne: jest.fn(),
            find: jest.fn(),
            save: jest.fn(),
            delete: jest.fn(),
          },
        },
        {
          provide: EmailService,                   // override email service
          useValue: { sendWelcomeEmail: jest.fn() },
        },
      ],
    }).compile();

    service = module.get<UsersService>(UsersService);
    repo = module.get(getRepositoryToken(User));
  });

  describe('findOne', () => {
    it('returns a user when found', async () => {
      const mockUser = { id: 1, email: 'alice@test.com' } as User;
      repo.findOne.mockResolvedValue(mockUser);

      const result = await service.findOne(1);

      expect(result).toEqual(mockUser);
      expect(repo.findOne).toHaveBeenCalledWith({ where: { id: 1 } });
    });

    it('throws NotFoundException when user does not exist', async () => {
      repo.findOne.mockResolvedValue(null);

      await expect(service.findOne(999)).rejects.toThrow(NotFoundException);
    });
  });
});
```

**Integration testing a controller (HTTP layer):**

```typescript
import * as request from 'supertest';
import { INestApplication, ValidationPipe } from '@nestjs/common';

describe('UsersController (integration)', () => {
  let app: INestApplication;
  let mockUsersService: jest.Mocked<UsersService>;

  beforeAll(async () => {
    mockUsersService = {
      findAll: jest.fn(),
      findOne: jest.fn(),
      create: jest.fn(),
      update: jest.fn(),
      remove: jest.fn(),
    } as any;

    const module: TestingModule = await Test.createTestingModule({
      controllers: [UsersController],
      providers: [
        { provide: UsersService, useValue: mockUsersService },
      ],
    }).compile();

    app = module.createNestApplication();
    app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  describe('GET /users/:id', () => {
    it('returns 200 with user data', async () => {
      mockUsersService.findOne.mockResolvedValue({ id: 1, email: 'alice@test.com' } as User);

      const response = await request(app.getHttpServer())
        .get('/users/1')
        .expect(200);

      expect(response.body).toMatchObject({ id: 1, email: 'alice@test.com' });
    });

    it('returns 404 when user not found', async () => {
      mockUsersService.findOne.mockRejectedValue(new NotFoundException());

      await request(app.getHttpServer())
        .get('/users/999')
        .expect(404);
    });
  });

  describe('POST /users — validation', () => {
    it('returns 400 when email is invalid', async () => {
      await request(app.getHttpServer())
        .post('/users')
        .send({ email: 'not-an-email', password: 'Password1!' })
        .expect(400);
    });
  });
});
```

**Testing Guards and Interceptors:**

```typescript
// Testing a guard in isolation
describe('RolesGuard', () => {
  let guard: RolesGuard;
  let reflector: Reflector;

  beforeEach(() => {
    reflector = new Reflector();
    guard = new RolesGuard(reflector);
  });

  it('returns true when no roles required', () => {
    const context = createMockExecutionContext({ user: { roles: [] } });
    jest.spyOn(reflector, 'get').mockReturnValue(undefined); // no @Roles() decorator

    expect(guard.canActivate(context)).toBe(true);
  });

  it('denies access when user lacks required role', () => {
    const context = createMockExecutionContext({ user: { roles: [Role.Viewer] } });
    jest.spyOn(reflector, 'get').mockReturnValue([Role.Admin]);

    expect(guard.canActivate(context)).toBe(false);
  });
});
```

> [!tip]
> Key NestJS testing patterns to know: `Test.createTestingModule()`, `getRepositoryToken()` for TypeORM mocks, `useValue` vs `useClass` vs `useFactory` providers, and `supertest` for HTTP layer testing. Always call `app.close()` in `afterAll` to prevent open handles.

---

## Q7 — Jest Basics

🟢 **Difficulty: Easy** | Foundation — must be fluent

### What are the key Jest APIs?

```typescript
// Test organization
describe('UserService', () => {           // logical grouping
  describe('createUser', () => {          // nested describe for method
    it('should create a user', () => {}); // individual test (alias: test())
    it.skip('pending test', () => {});    // skip a test
    it.only('run only this test', () => {}); // focus on one test (don't commit!)
  });
});

// Lifecycle hooks
beforeAll(async () => {  /* runs once before all tests in this describe */ });
afterAll(async () => {   /* runs once after all tests in this describe */ });
beforeEach(() => {       /* runs before each test — reset state here */ });
afterEach(() => {        /* runs after each test — cleanup */ });

// Matchers — the expect API
expect(value).toBe(42);                   // strict equality (===)
expect(value).toEqual({ a: 1 });          // deep equality
expect(value).toStrictEqual({ a: 1 });    // deep equality + checks undefined properties
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();
expect(value).toContain('substring');     // string or array contains
expect(array).toHaveLength(3);
expect(fn).toThrow();
expect(fn).toThrow(NotFoundException);
expect(fn).toThrow('specific message');
expect(object).toMatchObject({ key: 'value' }); // partial object match
expect(object).toHaveProperty('user.email');    // nested property check

// Asymmetric matchers
expect(value).toEqual(expect.any(String));
expect(value).toEqual(expect.any(Number));
expect(arr).toEqual(expect.arrayContaining([1, 2]));
expect(obj).toEqual(expect.objectContaining({ id: expect.any(Number) }));

// Mock functions
const fn = jest.fn();
const fn = jest.fn().mockReturnValue(42);
const fn = jest.fn().mockResolvedValue({ data: 'ok' }); // async
const fn = jest.fn().mockRejectedValue(new Error('fail'));
const fn = jest.fn()
  .mockReturnValueOnce(1)   // first call returns 1
  .mockReturnValueOnce(2)   // second call returns 2
  .mockReturnValue(0);      // subsequent calls return 0

// Mock assertions
expect(fn).toHaveBeenCalled();
expect(fn).toHaveBeenCalledTimes(2);
expect(fn).toHaveBeenCalledWith('arg1', 42);
expect(fn).toHaveBeenLastCalledWith('lastArg');
expect(fn).toHaveBeenNthCalledWith(2, 'secondCallArg');

// Module mocking
jest.mock('./emailService');  // auto-mock entire module
jest.mock('./config', () => ({
  get: jest.fn().mockReturnValue('test-value'), // manual factory mock
}));

// Timers
jest.useFakeTimers();
jest.runAllTimers();
jest.advanceTimersByTime(5000);
jest.useRealTimers();
```

---

## Q8 — Testing Async Code

🟡 **Difficulty: Medium**

### How do you test asynchronous code in Jest?

```typescript
// Method 1: async/await — most readable, preferred
it('fetches user data', async () => {
  const user = await userService.findOne(1);
  expect(user.email).toBe('alice@test.com');
});

// Testing async errors
it('throws NotFoundException for missing user', async () => {
  // Method A: await the rejection
  await expect(userService.findOne(999)).rejects.toThrow(NotFoundException);
  await expect(userService.findOne(999)).rejects.toThrow('User not found');

  // Method B: try/catch — expect.assertions guards against the call NOT throwing
  // (global fail() is not defined with jest-circus, the default runner since Jest 27)
  expect.assertions(3); // 2 from Method A + 1 in catch
  try {
    await userService.findOne(999);
  } catch (error) {
    expect(error).toBeInstanceOf(NotFoundException);
  }
});

// Method 2: returning promises
it('resolves with correct data', () => {
  return expect(userService.findOne(1)).resolves.toMatchObject({ id: 1 });
});

// Method 3: done callback (legacy — avoid in modern code)
it('calls callback with data', (done) => {
  legacyService.fetchUser(1, (err, user) => {
    expect(err).toBeNull();
    expect(user.id).toBe(1);
    done(); // Must call done, or test times out
  });
});

// Testing with fake timers (setTimeout, setInterval, Date)
describe('rate limiter', () => {
  beforeEach(() => {
    jest.useFakeTimers();
    jest.setSystemTime(new Date('2024-01-01T00:00:00.000Z'));
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  it('resets limit after window expires', async () => {
    const limiter = new RateLimiter({ maxRequests: 2, windowMs: 60000 });

    limiter.check('user-1'); // 1st request
    limiter.check('user-1'); // 2nd request
    expect(() => limiter.check('user-1')).toThrow('Rate limit exceeded');

    // Advance time by 1 minute
    jest.advanceTimersByTime(60000);

    // Should succeed now
    expect(() => limiter.check('user-1')).not.toThrow();
  });
});

// Testing event emitters
it('emits "created" event when user is saved', async () => {
  const emittedEvents: any[] = [];
  eventBus.on('user.created', (data) => emittedEvents.push(data));

  await userService.create({ email: 'new@test.com' });

  // Allow microtasks to process
  await Promise.resolve();

  expect(emittedEvents).toHaveLength(1);
  expect(emittedEvents[0]).toMatchObject({ email: 'new@test.com' });
});
```

> [!warning]
> A common mistake: forgetting `await` in an async test. The test passes even if the assertion would fail, because the promise rejection is unhandled. Always `await` assertions like `await expect(fn()).rejects.toThrow(...)`. Without `await`, the test completes before the rejection is evaluated.

---

## Q9 — Database Testing Strategies

🔴 **High Priority** | Practical and frequently discussed

### What are the different strategies for testing database interactions?

**Strategy 1: Mock the repository (unit tests)**

```typescript
// Fast, no real DB needed, but tests are isolated from real SQL behavior
const mockRepo = {
  findOne: jest.fn().mockResolvedValue(null),
  save: jest.fn().mockImplementation((entity) => Promise.resolve({ id: 1, ...entity })),
};

// Pro: fast, no setup needed
// Con: doesn't test actual queries, migrations, constraints
```

**Strategy 2: In-memory / SQLite database**

```typescript
// Use SQLite for tests, PostgreSQL in production
// TypeORM example
const module = await Test.createTestingModule({
  imports: [
    TypeOrmModule.forRoot({
      type: 'sqlite',
      database: ':memory:',        // in-memory — destroyed after tests
      entities: [User, Post, Tag],
      synchronize: true,           // auto-create schema from entities
    }),
    TypeOrmModule.forFeature([User]),
  ],
  providers: [UsersService],
}).compile();

// Pro: tests real SQL behavior, fast setup
// Con: SQLite ≠ PostgreSQL (different functions, behavior, constraints)
```

**Strategy 3: Real database (testcontainers)**

```typescript
import { PostgreSqlContainer, StartedPostgreSqlContainer } from '@testcontainers/postgresql';

describe('UserRepository (integration)', () => {
  let container: StartedPostgreSqlContainer;
  let dataSource: DataSource;

  beforeAll(async () => {
    // Spins up a real PostgreSQL container via Docker
    container = await new PostgreSqlContainer('postgres:16')
      .withDatabase('testdb')
      .start();

    dataSource = new DataSource({
      type: 'postgres',
      url: container.getConnectionUri(),
      entities: [User],
      synchronize: true,
    });
    await dataSource.initialize();
  }, 60000); // Allow time for container start

  afterAll(async () => {
    await dataSource.destroy();
    await container.stop();
  });

  beforeEach(async () => {
    // Clean data between tests
    await dataSource.getRepository(User).clear();
  });

  it('enforces unique email constraint', async () => {
    const repo = dataSource.getRepository(User);
    await repo.save({ email: 'alice@test.com', password: 'hash' });

    await expect(
      repo.save({ email: 'alice@test.com', password: 'hash2' })
    ).rejects.toThrow(); // Real PostgreSQL unique constraint violation
  });
});

// Pro: tests real database behavior — constraints, indexes, transactions, specific functions
// Con: slower startup, requires Docker
```

**Strategy 4: Test database with migrations**

```typescript
// Use a dedicated test database, run migrations before tests
// Clean between tests with transactions (rollback) or truncate

beforeEach(async () => {
  await queryRunner.startTransaction();
});

afterEach(async () => {
  await queryRunner.rollbackTransaction(); // undo all changes from this test
});

// Pro: uses real DB + migration state, very accurate
// Con: slower than mocks, requires DB setup in CI
```

> [!important]
> The **testcontainers** approach has become the gold standard for integration testing database code. It gives you a real database with zero manual setup. Most CI systems (GitHub Actions, GitLab CI) support Docker, making this practical. The key trade-off is startup time (~5–10 seconds for Postgres).

---

## Q10 — Contract Testing (Pact)

🔴 **High Priority** | Advanced — distinguishes senior engineers

### What is contract testing and how does Pact work?

Contract testing verifies that services in a distributed system (microservices) can communicate correctly with each other — without needing all services to be running simultaneously.

**The problem contract testing solves:**
- Service A calls Service B's API
- If B changes its API and A's tests only mock B, A's tests pass but the integration is broken
- E2E tests catch this but are slow and brittle

**How Pact works:**

```typescript
// CONSUMER SIDE (Service A — the one making the request)
// Define what you expect from the provider

import { PactV3, MatchersV3 } from '@pact-foundation/pact';

const { like, string, integer } = MatchersV3;

const provider = new PactV3({
  consumer: 'UserService',
  provider: 'AuthService',
  dir: './pacts', // contract files are saved here
});

describe('AuthService Contract — Consumer', () => {
  it('returns user profile when token is valid', async () => {
    await provider
      .addInteraction({
        states: [{ description: 'user 123 exists' }],
        uponReceiving: 'a request for user profile with valid JWT',
        withRequest: {
          method: 'GET',
          path: '/profile',
          headers: { Authorization: like('Bearer valid-token') },
        },
        willRespondWith: {
          status: 200,
          body: {
            id: integer(123),
            email: string('user@test.com'),
            roles: like(['user']),
          },
        },
      })
      .executeTest(async (mockServer) => {
        // Test runs against Pact's mock server
        const client = new AuthServiceClient(mockServer.url);
        const profile = await client.getProfile('valid-token');

        expect(profile.id).toBe(123);
        expect(profile.email).toBe('user@test.com');
      });
  });
});
// After test runs, Pact saves a contract JSON to ./pacts/

// PROVIDER SIDE (Service B — the one being called)
// Verify that the real provider fulfills the contract

describe('AuthService Contract — Provider Verification', () => {
  it('satisfies consumer contract', async () => {
    const opts: VerifierOptions = {
      provider: 'AuthService',
      providerBaseUrl: 'http://localhost:3001', // real running service
      pactUrls: ['./pacts/UserService-AuthService.json'],
      stateHandlers: {
        'user 123 exists': async () => {
          await testDb.seed({ id: 123, email: 'user@test.com' }); // setup state
        },
      },
    };

    const verifier = new Verifier(opts);
    await verifier.verifyProvider(); // replays consumer interactions against real service
  });
});
```

**Pact Broker** — a service that stores and shares contract files between teams:
```
Consumer publishes contract → Pact Broker → Provider downloads and verifies
                                           ↑
                               CI gates on: "can-i-deploy?"
```

> [!tip]
> Contract testing shines when you own both the consumer and provider, or when teams need to evolve APIs independently without breaking each other. It's not a replacement for E2E tests — it's a faster, cheaper alternative for verifying service-to-service communication contracts.

---

## Q11 — Performance and Load Testing

🟡 **Difficulty: Medium**

### What are the basics of performance and load testing?

**Types of performance testing:**

| Type | What it measures |
|---|---|
| **Load test** | System behavior under expected normal load |
| **Stress test** | System behavior under extreme load — find the breaking point |
| **Spike test** | System behavior under sudden massive traffic increase |
| **Soak/endurance test** | System behavior under sustained load over time (memory leaks) |
| **Latency test** | Response time percentiles (p50, p95, p99) |

**Key metrics to monitor:**

```
- Throughput: requests per second (RPS)
- Latency: p50, p95, p99 response times
- Error rate: % of requests returning 5xx errors
- Resource utilization: CPU, memory, DB connections
- Apdex score: user satisfaction index
```

**Tools:**

```bash
# k6 — modern load testing tool (JavaScript-based)
# k6 script example:
```

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 10 },  // ramp up to 10 users
    { duration: '1m', target: 10 },   // stay at 10 users for 1 minute
    { duration: '30s', target: 100 }, // spike to 100 users
    { duration: '1m', target: 100 },  // stay at 100 users
    { duration: '30s', target: 0 },   // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95th percentile under 500ms
    http_req_failed: ['rate<0.01'],   // error rate under 1%
  },
};

export default function () {
  const response = http.get('http://api.example.com/users');

  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });

  sleep(1); // think time between requests
}
```

```bash
# Run with: k6 run load-test.js

# Other tools:
# Artillery  — YAML/JS based, good for NestJS/Node
# Apache JMeter — Java-based, GUI, enterprise standard
# Gatling — Scala DSL, good reporting
# wrk — simple HTTP benchmarking
# autocannon — Node.js focused, lightweight
```

**What to look for in results:**
- Response time degradation under load (latency increasing)
- Error rate increase (DB connection pool exhaustion, memory pressure)
- Memory that doesn't return to baseline after load (memory leak)
- CPU saturation — where is the bottleneck? (DB? Network? CPU-bound processing?)

> [!tip]
> For interviews, show you know **why** you'd run load tests — not just how. Common answer: "After optimizing a heavily-used endpoint, I ran a k6 load test to validate the improvement held under realistic concurrent users, not just single-request benchmarks. That's when I discovered our DB connection pool was the real bottleneck, not the query itself."

---

> [!tip]
> **Final testing interview tips:**
> - Always connect testing practices to quality outcomes: "We introduced contract testing because a provider API change broke our consumer silently — integration tests didn't catch it because they mocked the HTTP client"
> - Know your Jest config: `testEnvironment`, `moduleNameMapper`, `setupFilesAfterEnv`, `coverageThreshold`
> - Be ready to discuss trade-offs honestly: "We don't have full E2E coverage because they're slow and flaky in CI. We compensate with thorough integration tests and manual exploratory testing before releases"
> - Show you think about testability during design: "I prefer injecting dependencies over importing them directly because it makes unit testing without mocking module resolution much easier"
