> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Тестирование]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Frontend Interview Prep — Testing, Code Quality & Git

> **File purpose:** Interview preparation covering Testing strategies, Code Quality principles, and Git workflows.
> **Related files:** [[interview-architecture]] | [[interview-general]] | [[interview-README]]

---

## Table of Contents

### Testing

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#1. Testing Pyramid\|Testing Pyramid]] | 🔴 Hard |
| 2 | [[#2. Unit Testing\|Unit Testing]] | 🟡 Medium |
| 3 | [[#3. Integration Testing\|Integration Testing]] | 🟡 Medium |
| 4 | [[#4. White vs Black vs Gray Box Testing\|White vs Black vs Gray Box Testing]] | 🟡 Medium |
| 5 | [[#5. Smoke Testing\|Smoke Testing]] | 🟡 Medium |

### Code Quality

| # | Topic | Difficulty |
|---|-------|------------|
| 6 | [[#6. Style Guides — Airbnb\|Style Guides — Airbnb]] | 🟡 Medium |
| 7 | [[#7. CI/CD\|CI/CD]] | 🔴 Hard |
| 8 | [[#8. DRY Principle\|DRY Principle]] | 🟡 Medium |
| 9 | [[#9. KISS Principle\|KISS Principle]] | 🟡 Medium |
| 10 | [[#10. SOLID\|SOLID]] | 🔴 Hard |
| 11 | [[#11. YAGNI\|YAGNI]] | 🟡 Medium |
| 12 | [[#12. Design Patterns — Factory, Singleton, Observer\|Design Patterns — Factory, Singleton, Observer]] | 🔴 Hard |
| 13 | [[#13. Clean Code Tools — Git Hooks, ESLint, Prettier, SonarLint\|Clean Code Tools]] | 🟡 Medium |

### Git

| # | Topic | Difficulty |
|---|-------|------------|
| 14 | [[#14. GitFlow Branching Strategy\|GitFlow Branching Strategy]] | 🟡 Medium |
| 15 | [[#15. Trunk-Based Development\|Trunk-Based Development]] | 🔴 Hard |
| 16 | [[#16. Git Rebase vs Merge\|Git Rebase vs Merge]] | 🟡 Medium |
| 17 | [[#17. Git Cherry Pick\|Git Cherry Pick]] | 🟡 Medium |
| 18 | [[#18. Git Fetch vs Git Pull\|Git Fetch vs Git Pull]] | 🟡 Medium |
| 19 | [[#19. Why Husky is Useful\|Why Husky is Useful]] | 🟡 Medium |

---

## Testing

---

## 1. Testing Pyramid
**Difficulty:** 🔴 Hard

### The model

```
         /\
        /  \
       / E2E\          ← Few, slow, expensive
      /------\
     /  Integ. \       ← Some, moderate speed/cost
    /------------\
   /  Unit Tests  \    ← Many, fast, cheap
  /________________\
```

The pyramid describes the **recommended distribution** of test types:
- **Unit tests** (base) — largest quantity, fastest execution, cheapest to write and maintain.
- **Integration tests** (middle) — test how units work together; moderate cost.
- **E2E tests** (apex) — test the full user journey in a real browser; fewest, slowest, most brittle.

### Why the pyramid shape matters
- Inverting it (more E2E than unit) creates a slow, fragile test suite ("ice cream cone anti-pattern").
- Skipping the base means bugs aren't caught early, making them more expensive to fix.

### Practical ratios (rough guideline)
| Layer | Rough ratio | Tools |
|---|---|---|
| Unit | ~70% | Jest, Vitest |
| Integration | ~20% | React Testing Library, MSW |
| E2E | ~10% | Playwright, Cypress |

### The testing trophy (Kent C. Dodds variation)
```
        /E2E\
     /----------\
    / Integration \   ← largest layer, emphasised more than classic pyramid
     \----------/
      /  Unit  \
   /--------------\
  /     Static     \  ← TypeScript, ESLint (added base layer)
 /__________________\
```

> [!tip] Interview Answer Template
> "The testing pyramid says you should have many fast unit tests at the base, fewer integration tests in the middle, and very few E2E tests at the top. The rationale is cost and speed: unit tests are cheap to write and run in milliseconds, while E2E tests are brittle and slow. Inverting the pyramid — relying on E2E for coverage — creates a maintenance nightmare. In practice I aim for roughly 70% unit, 20% integration, 10% E2E."

---

## 2. Unit Testing
**Difficulty:** 🟡 Medium

### What it tests
A single unit of code (function, class, component) in isolation, with external dependencies mocked.

### Key principles
- **Isolation** — mock all external dependencies (APIs, databases, timers).
- **Fast** — each test should run in milliseconds.
- **Deterministic** — no randomness, no network, no time dependence.
- **One assertion focus** — each test verifies one specific behaviour.

### Jest example — pure function
```js
// utils/math.js
export const clamp = (value, min, max) => Math.min(Math.max(value, min), max);

// utils/math.test.js
import { clamp } from './math';

describe('clamp', () => {
  it('returns value when within range', () => {
    expect(clamp(5, 0, 10)).toBe(5);
  });
  it('returns min when value is below range', () => {
    expect(clamp(-5, 0, 10)).toBe(0);
  });
  it('returns max when value is above range', () => {
    expect(clamp(15, 0, 10)).toBe(10);
  });
});
```

### React component — React Testing Library
```jsx
// Button.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Button from './Button';

it('calls onClick when clicked', () => {
  const handleClick = jest.fn();
  render(<Button onClick={handleClick}>Submit</Button>);
  fireEvent.click(screen.getByRole('button', { name: /submit/i }));
  expect(handleClick).toHaveBeenCalledTimes(1);
});
```

### Mocking
```js
// Mock a module
jest.mock('../api/userApi', () => ({
  fetchUser: jest.fn().mockResolvedValue({ id: 1, name: 'Alice' }),
}));

// Mock a timer
jest.useFakeTimers();
jest.advanceTimersByTime(1000);
```

> [!tip] Interview Answer Template
> "Unit tests verify a single function or component in complete isolation, with all dependencies mocked. I write them with Jest and React Testing Library, following the AAA pattern: Arrange (set up test data), Act (call the function or interact with the component), Assert (verify the output). I focus on behaviour, not implementation details — test what the user sees, not which internal function was called."

---

## 3. Integration Testing
**Difficulty:** 🟡 Medium

### What it tests
How multiple units work **together** — for example, a React component tree that fetches data, renders a list, and handles user interaction. External APIs are typically mocked at the network level.

### What makes it different from unit testing
| | Unit | Integration |
|---|---|---|
| Scope | Single function/component | Multiple components + hooks + state |
| Mocking | Mock all dependencies | Mock only external services (network) |
| Speed | Milliseconds | Tens–hundreds of milliseconds |
| Confidence | Low-level correctness | Feature behaviour is correct |

### React Testing Library + MSW example
```jsx
// handlers.js (MSW)
import { http, HttpResponse } from 'msw'; // MSW v2 API
export const handlers = [
  http.get('/api/users', () =>
    HttpResponse.json([{ id: 1, name: 'Alice' }])
  ),
];

// UserList.test.jsx
import { render, screen } from '@testing-library/react';
import { setupServer } from 'msw/node';
import { handlers } from './handlers';
import UserList from './UserList';

const server = setupServer(...handlers);
beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

it('fetches and displays users', async () => {
  render(<UserList />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  expect(await screen.findByText('Alice')).toBeInTheDocument(); // findBy* = getBy* + waitFor
});
```

> [!tip] Interview Answer Template
> "Integration tests verify that multiple parts of the application work together correctly. I use React Testing Library to render a full component tree and MSW to intercept real fetch calls at the network level instead of mocking module imports. This gives high confidence that the data fetching, state management, and rendering all integrate correctly, without the fragility of E2E tests."

---

## 4. White vs Black vs Gray Box Testing
**Difficulty:** 🟡 Medium

### White Box Testing
The tester has **full knowledge** of the internal implementation.

- Tests are written based on internal logic, code paths, branches.
- Goal: 100% code coverage, test all branches.
- Examples: unit tests written by developers.

```js
// White box — testing a specific internal branch
function discount(price, isVIP) {
  if (isVIP) return price * 0.8; // ← tester knows this branch exists
  return price;
}
it('applies 20% discount for VIP', () => expect(discount(100, true)).toBe(80));
it('no discount for non-VIP',     () => expect(discount(100, false)).toBe(100));
```

### Black Box Testing
The tester has **no knowledge** of the internal implementation — only inputs and expected outputs.

- Tests are based on specifications and requirements.
- Examples: QA engineers testing through a UI, E2E tests.
- Advantage: unbiased, tests what the user actually experiences.

### Gray Box Testing
**Partial knowledge** of internals — the tester knows the data structures and algorithms but not all implementation details.

- Integration tests often fall here: the tester knows the API contract but not the exact SQL queries.
- Useful for security testing, API testing.

### Comparison table
| | White Box | Black Box | Gray Box |
|---|---|---|---|
| Internal knowledge | Full | None | Partial |
| Written by | Developers | QA / testers | Mixed |
| Tests | Unit, code coverage | E2E, acceptance | Integration, API |
| Finds | Logic bugs, missed branches | UX bugs, missing features | Integration bugs |

> [!tip] Interview Answer Template
> "White box testing is written with knowledge of the implementation — the tester deliberately exercises specific code paths. Black box testing treats the system as an opaque box and tests based only on inputs and expected outputs, which is how users experience the product. Gray box sits in between — you know enough about the internals to write better integration tests without coupling to implementation details."

---

## 5. Smoke Testing
**Difficulty:** 🟡 Medium

### What it is
A **quick, shallow** test suite that verifies the most critical paths of an application work after a new deployment. The name comes from electronics: if a new circuit board doesn't emit smoke when first powered on, it passes the smoke test.

### Characteristics
- Small number of tests covering core user journeys.
- Runs immediately after every deployment (CI/CD gate).
- Not meant to be comprehensive — just confirms the app is alive.
- Fast execution (target: under 5 minutes).

### What smoke tests cover
```
✓ Application loads without crashing
✓ Home page renders
✓ User can log in
✓ Core navigation works
✓ Critical API endpoints respond (200 OK)
✓ Key conversion flow (e.g. checkout) is functional
```

### Example (Playwright)
```js
test('smoke: app loads and auth works', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveTitle(/MyApp/);

  await page.click('[data-testid="login-btn"]');
  await page.fill('[name="email"]',    'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('[type="submit"]');

  await expect(page.locator('[data-testid="dashboard"]')).toBeVisible();
});
```

### Smoke vs Sanity vs Regression
| | Smoke | Sanity | Regression |
|---|---|---|---|
| When | After every deployment | After a bug fix | After any change |
| Depth | Shallow, broad | Deep, narrow | Full suite |
| Purpose | Is the app alive? | Did the fix work? | Did anything break? |

> [!tip] Interview Answer Template
> "Smoke tests are a small, fast set of tests that verify the critical paths of an application work after a deployment. They answer the question 'is the app alive?' rather than 'is everything correct?' I run them as a CI/CD gate — if smoke tests fail, the deployment is rolled back automatically before anyone reports the outage. A good smoke suite covers login, core navigation, and one critical user journey, and completes in under five minutes."

---

## Code Quality

---

## 6. Style Guides — Airbnb
**Difficulty:** 🟡 Medium

### What a style guide does
Enforces consistent code formatting and patterns across a team, reducing cognitive load during code reviews and preventing common mistakes.

### Airbnb JavaScript Style Guide — key rules
```js
// ✅ Use const by default; let only if reassignment needed; never var
const MAX_SIZE = 100;
let counter = 0;

// ✅ Arrow functions for anonymous callbacks
const doubled = [1, 2, 3].map((n) => n * 2);

// ✅ Destructuring
const { name, age } = user;
const [first, ...rest] = items;

// ✅ Template literals over string concatenation
const msg = `Hello, ${name}!`;

// ✅ Prefer === over ==
if (value === null) { /* ... */ }

// ✅ Named exports (avoids import aliasing confusion)
export const UserCard = () => { /* ... */ };
```

### Airbnb ESLint config
```bash
npm install --save-dev eslint-config-airbnb
```
```json
// .eslintrc.json — legacy (eslintrc) format; ESLint 9 defaults to flat config (eslint.config.js),
// and eslint-config-airbnb ships only eslintrc configs (use FlatCompat from @eslint/eslintrc to load it)
{
  "extends": ["airbnb", "airbnb/hooks"]
}
```

> [!tip] Interview Answer Template
> "Style guides like Airbnb's establish coding conventions that all team members follow, so code reviews focus on logic rather than formatting debates. I enforce them with ESLint — the eslint-config-airbnb package applies the rules automatically and fails the CI build if violations are found. The most impactful rules in practice are preferring const over let, using destructuring, and mandating === instead of ==."

---

## 7. CI/CD
**Difficulty:** 🔴 Hard
**Reference:** https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment

### Definitions

| Term | What it means |
|---|---|
| **Continuous Integration (CI)** | Automatically build and test every code change on merge/push to a shared branch |
| **Continuous Delivery (CD)** | Automatically prepare a deployable artefact; release is triggered manually |
| **Continuous Deployment (CD)** | Every passing build is automatically deployed to production without human approval |

### CI Pipeline — typical stages
```
Code Push
    ↓
1. Lint & type-check     (ESLint, TypeScript)
2. Unit tests            (Jest)
3. Integration tests     (React Testing Library + MSW)
4. Build                 (Vite / webpack)
5. Smoke / E2E tests     (Playwright)
6. Security scan         (Snyk, SonarQube)
7. Artefact upload       (S3, container registry)
    ↓
Deploy to staging
    ↓
Deploy to production (manual gate or automatic)
```

### GitHub Actions example
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - run: npm run build
```

### Benefits
- Catches bugs immediately, before they reach production.
- Enforces code quality gates (tests must pass, lint must be clean).
- Provides fast feedback loop (developers know within minutes if something broke).
- Reduces integration hell — small, frequent merges rather than one large merge.

> [!tip] Interview Answer Template
> "CI means every commit is automatically built and tested — it's a safety net that catches bugs before they reach teammates. CD extends this to automatically prepare and optionally deploy that build. The key distinction is that Continuous Delivery stops before production (a human approves the release) while Continuous Deployment goes all the way to production automatically. In practice I configure GitHub Actions pipelines with stages for linting, testing, building, and deploying to a staging environment, with a manual approval step for production."

---

## 8. DRY Principle
**Difficulty:** 🟡 Medium

### Definition
**Don't Repeat Yourself** — every piece of knowledge should have a single, authoritative representation in the codebase.

### Examples
```js
// BAD — duplicated logic
function getAdminUsers(users) {
  return users.filter(u => u.role === 'admin' && u.isActive);
}
function getEditorUsers(users) {
  return users.filter(u => u.role === 'editor' && u.isActive);
}

// GOOD — extracted abstraction
const getActiveUsersByRole = (users, role) =>
  users.filter(u => u.role === role && u.isActive);
```

### In React
```jsx
// BAD — same card markup duplicated
<div className="card">...</div>
<div className="card">...</div>

// GOOD — reusable component
const Card = ({ children }) => <div className="card">{children}</div>;
```

### When NOT to apply DRY
> [!warning] Don't over-abstract prematurely.
> Two pieces of code that look similar but serve different business purposes should stay separate. Premature abstraction ("WET trap") creates the wrong abstraction — when one requirement changes, you have to untangle the shared abstraction. The rule of three: only extract when you see the same logic three times.

> [!tip] Interview Answer Template
> "DRY means having a single source of truth for each piece of logic. Duplication is a problem because when the logic changes you must update multiple places, which inevitably leads to bugs. In React I apply DRY by extracting shared logic into custom hooks, shared utility functions, and reusable components. However, I avoid premature DRY — two pieces of code that look similar but serve different business domains should stay separate until the pattern is proven."

---

## 9. KISS Principle
**Difficulty:** 🟡 Medium

### Definition
**Keep It Simple, Stupid** — prefer the simplest solution that works. Complexity is a liability, not an asset.

### Examples
```js
// Over-engineered (violates KISS)
class UserNameFormatter {
  constructor(options = {}) {
    this.separator = options.separator ?? ' ';
    this.transform = options.transform ?? (s => s);
  }
  format(first, last) {
    return [first, last]
      .filter(Boolean)
      .map(this.transform)
      .join(this.separator);
  }
}
const fmt = new UserNameFormatter({ transform: s => s.trim() });
fmt.format('Alice', 'Smith');

// Simple (KISS)
const fullName = (first, last) => `${first} ${last}`.trim();
```

### In component design
```jsx
// KISS violated — generic do-everything component
<DataDisplay
  mode="user"
  layout="card"
  actions={['edit', 'delete']}
  onAction={handleAction}
  renderHeader={(data) => <h2>{data.name}</h2>}
/>

// KISS applied — purpose-built component
<UserCard user={user} onEdit={handleEdit} onDelete={handleDelete} />
```

### Connection to other principles
- KISS and YAGNI are related: don't add complexity for features you don't need yet.
- KISS doesn't mean "write no abstractions" — it means don't add abstraction layers without clear value.

> [!tip] Interview Answer Template
> "KISS means choosing the simplest implementation that satisfies the requirements. Complexity costs: it slows onboarding, makes debugging harder, and increases the chance of bugs. In code reviews I flag over-engineering — unnecessary abstractions, configurable options that are never used, or clever one-liners that need a comment to explain. The right level of complexity is the minimum needed to solve the problem clearly."

---

## 10. SOLID
**Difficulty:** 🔴 Hard

> [!info] Full coverage in [[interview-architecture#2. SOLID Principles]]
> SOLID is also a Code Quality topic. See the full treatment with code examples in the Architecture file.

### Quick reference for interviews
| Letter | Principle | One-liner |
|---|---|---|
| **S** | Single Responsibility | A module has one reason to change |
| **O** | Open/Closed | Extend by adding code, not changing it |
| **L** | Liskov Substitution | Subtypes must be replaceable for their base type |
| **I** | Interface Segregation | Keep interfaces small and focused |
| **D** | Dependency Inversion | Depend on abstractions, not concrete classes |

---

## 11. YAGNI
**Difficulty:** 🟡 Medium

### Definition
**You Aren't Gonna Need It** — don't implement functionality until it is actually needed. Building speculative features is waste.

### Examples
```js
// BAD — adding configuration nobody asked for
function createButton(label, options = {}) {
  const {
    size = 'medium',
    variant = 'primary',
    loading = false,
    disabled = false,
    leftIcon = null,
    rightIcon = null,
    fullWidth = false,
    ariaLabel,         // ← needed? maybe
    testId,            // ← needed? maybe
    analyticsEvent,    // ← nobody asked for this yet
    tooltipText,       // ← nobody asked for this yet
  } = options;
  // ...
}

// GOOD — build what's needed now; extend when the requirement arrives
function createButton(label, onClick) {
  const btn = document.createElement('button');
  btn.textContent = label;
  btn.addEventListener('click', onClick);
  return btn;
}
```

### Why it matters
- Unused code still has a maintenance cost — it must be read, understood, and tested.
- Speculative features are often wrong — requirements change, and you built the wrong thing.
- YAGNI pairs with iterative development: build → ship → learn → extend.

> [!tip] Interview Answer Template
> "YAGNI means only building what is required right now. Developers often gold-plate solutions with features or abstractions 'for the future' — but that future rarely arrives in the expected form. The cost is real: every unused line of code must be read, understood, and maintained. I apply YAGNI by implementing the minimal solution for the current requirement, then refactoring when a second use case actually appears."

---

## 12. Design Patterns — Factory, Singleton, Observer
**Difficulty:** 🔴 Hard

> [!info] Full coverage in [[interview-architecture#5. Design Patterns — Observer, Singleton, Factory]]
> See the Architecture file for complete code examples of all three patterns.

### Quick interview reference

**Factory** — when you need to create objects of different types based on a condition, without the caller knowing which concrete class is used.
```js
const getValidator = (type) => ({
  email:    new EmailValidator(),
  phone:    new PhoneValidator(),
  password: new PasswordValidator(),
}[type]);
```

**Singleton** — when exactly one instance must exist globally (store, logger, analytics).
```js
// ES module — the module system guarantees a singleton automatically!
export const analytics = new AnalyticsService(); // imported once, shared everywhere
```

**Observer** — when changes in one object should notify many others without tight coupling.
```js
// DOM is observer pattern
button.addEventListener('click', handler1);
button.addEventListener('click', handler2); // multiple observers
```

---

## 13. Clean Code Tools — Git Hooks, ESLint, Prettier, SonarLint
**Difficulty:** 🟡 Medium

### ESLint
Static analysis that finds and flags code quality issues before runtime.
```bash
npm install --save-dev eslint @eslint/js typescript-eslint
```
```js
// eslint.config.js — flat config, the default since ESLint 9 (.eslintrc.* is legacy)
import js from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  js.configs.recommended,
  tseslint.configs.recommended,
  {
    rules: {
      'no-console': 'warn',
      'prefer-const': 'error',
    },
  },
);
```

### Prettier
Opinionated code **formatter** — enforces consistent style (indentation, quotes, semicolons). Unlike ESLint, Prettier never changes logic.
```bash
npm install --save-dev prettier eslint-config-prettier
```
```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "all"
}
```

> [!important]
> Use `eslint-config-prettier` to disable ESLint formatting rules that conflict with Prettier.

### Git Hooks
Scripts that run automatically at specific Git events.

| Hook | When it runs | Common use |
|---|---|---|
| `pre-commit` | Before a commit is created | lint-staged, type-check |
| `commit-msg` | After commit message is written | Validate commit message format |
| `pre-push` | Before pushing to remote | Run full test suite |

### Husky + lint-staged
```bash
npm install --save-dev husky lint-staged
npx husky init
```
```json
// package.json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{css,scss}":       ["prettier --write"]
  }
}
```
```sh
# .husky/pre-commit
npx lint-staged
```

### SonarLint / SonarQube
IDE plugin (SonarLint) and CI server (SonarQube) that detects:
- Code smells (overly complex functions, duplications).
- Security vulnerabilities (SQL injection, XSS risks).
- Bugs (null dereferences, dead code).

> [!tip] Interview Answer Template
> "My clean code toolchain is: ESLint for catching logical errors and enforcing style rules, Prettier for automatic formatting (so nobody debates tabs vs spaces), Husky for running both via Git pre-commit hooks with lint-staged (only lints changed files for speed), and SonarQube in CI for deeper static analysis covering security and complexity metrics. This catches most quality issues before code is ever reviewed."

---

## Git

---

## 14. GitFlow Branching Strategy
**Difficulty:** 🟡 Medium

### Branch structure
```
main         ← production-ready code only; every commit is a release
develop      ← integration branch; features merge here
feature/*    ← one branch per feature, branched from develop
release/*    ← prepare a release; bug fixes only; merges to main + develop
hotfix/*     ← urgent fix branched from main; merges back to main + develop
```

### Workflow diagram
```
main:      ──────●─────────────────────────●──────────●──────
                  \                        ↑          ↑
hotfix:            \                  ─●───┘      ────┘
                    ↓
develop:   ─────────●───────────●──────────────────────────────
                     \         ↑
feature/x:            ─────────┘
```

### Commands
```bash
# Start a feature
git checkout develop
git checkout -b feature/user-auth

# Finish a feature
git checkout develop
git merge --no-ff feature/user-auth  # --no-ff preserves the branch history

# Start a release
git checkout -b release/1.2.0 develop

# Finish a release
git checkout main && git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release 1.2.0"
git checkout develop && git merge --no-ff release/1.2.0
```

### When to use GitFlow
- Projects with scheduled release cycles (e.g. monthly releases).
- Teams that maintain multiple versions simultaneously.
- **Not recommended** for continuous deployment — too many long-lived branches.

> [!tip] Interview Answer Template
> "GitFlow defines five branch types: main (production), develop (integration), feature branches, release branches, and hotfix branches. Features merge into develop; when develop is stable, a release branch is cut for final QA; then it merges to both main and develop. It works well for teams with scheduled releases but adds overhead for teams doing continuous deployment — those teams should use trunk-based development instead."

---

## 15. Trunk-Based Development
**Difficulty:** 🔴 Hard

### What it is
All developers integrate their work into a single shared branch (trunk/main) **at least once per day**. Feature branches are short-lived (hours, not days).

### Core practices
- **Short-lived branches** — feature branches live less than 24 hours; merged before end of day.
- **Feature flags** — incomplete features are deployed behind a flag, not in a separate branch.
- **CI at every commit** — the trunk is always in a deployable state.
- **Pair programming / small PRs** — reduces the need for long-lived branches.

### Trunk-based vs GitFlow

| | Trunk-Based | GitFlow |
|---|---|---|
| Branch lifespan | Hours | Days/weeks |
| Release model | Continuous | Scheduled |
| Merge conflicts | Rare (frequent integration) | Common (long-lived branches) |
| CI/CD suitability | Excellent | Moderate |
| Team size | Works at any scale | Better for larger, release-based teams |

### Feature flags example
```js
// flags.js
export const FLAGS = {
  newCheckoutFlow: process.env.REACT_APP_FLAG_NEW_CHECKOUT === 'true',
};

// CheckoutPage.jsx
import { FLAGS } from './flags';

export function CheckoutPage() {
  return FLAGS.newCheckoutFlow
    ? <NewCheckout />
    : <LegacyCheckout />;
}
```

> [!tip] Interview Answer Template
> "Trunk-based development means everyone commits to main at least daily, keeping branches short-lived — hours, not days. This prevents merge conflicts and ensures CI always validates the latest integrated code. Incomplete features are hidden with feature flags rather than sitting in long-lived branches. Google and Facebook use trunk-based development at massive scale. The hardest part is cultural: developers must commit smaller, more frequent changes."

---

## 16. Git Rebase vs Merge
**Difficulty:** 🟡 Medium
**Reference:** https://www.atlassian.com/git/tutorials/merging-vs-rebasing

### Merge
Combines two branches by creating a **merge commit** that has two parents. Preserves the full history.

```bash
git checkout main
git merge feature/login
# Creates a merge commit: "Merge branch 'feature/login'"
```

```
Before:  A─B─C  (main)
              \─D─E  (feature)

After:   A─B─C─────M  (main)
              \─D─E─┘
```

### Rebase
Moves commits from the feature branch onto the tip of the target branch. **Rewrites history** — each commit gets a new SHA.

```bash
git checkout feature/login
git rebase main
# Replays D and E on top of C
```

```
Before:  A─B─C  (main)
              \─D─E  (feature)

After:   A─B─C─D'─E'  (feature, rebased)
               (D' and E' are new commits with same changes but new SHAs)
```

### When to use each

| Scenario | Use |
|---|---|
| Integrating a finished feature into main | `merge` (preserves context) |
| Keeping a feature branch up to date with main | `rebase` (cleaner history) |
| Public/shared branches | **Never rebase** (rewrites history for collaborators) |
| Cleaning up local commits before PR | `rebase -i` (interactive) |

### Interactive rebase — cleaning up commits
```bash
git rebase -i HEAD~3  # opens editor for last 3 commits
# Commands: pick, squash (s), fixup (f), reword (r), drop (d)
```

> [!warning]
> Never rebase commits that have been pushed to a shared remote branch. It rewrites SHAs and forces collaborators to reset their local branches.

> [!tip] Interview Answer Template
> "Merge creates a new merge commit that preserves the full branch history — great for integrating a feature because you can see exactly when it was merged. Rebase replays your commits on top of the target branch, producing a linear history that's easier to read but rewrites commit SHAs. My rule: rebase local feature branches onto main to keep them up to date, and merge (with --no-ff) when the feature is done. Never rebase shared branches."

---

## 17. Git Cherry Pick
**Difficulty:** 🟡 Medium

### What it does
Applies the changes from one specific commit to the current branch, creating a new commit with the same changes but a different SHA.

```bash
# Apply commit abc1234 to current branch
git cherry-pick abc1234

# Apply a range of commits
git cherry-pick abc1234..def5678

# Cherry-pick without auto-committing (review first)
git cherry-pick abc1234 --no-commit
```

### When to use it
- **Hotfix back-porting** — a critical fix was committed to main; you need it on the release/1.x branch.
- **Selective feature inclusion** — only include one specific commit from a feature branch.
- **Recovering a commit** — you dropped a commit during a bad rebase.

### Example workflow
```bash
# A bug was fixed on main (commit hash a1b2c3d)
# You need to apply it to the release/2.x support branch

git checkout release/2.x
git cherry-pick a1b2c3d
# If conflicts: resolve → git add . → git cherry-pick --continue
```

> [!warning]
> Cherry-picking creates duplicate commits. If the original branch is later merged, you'll have the same change applied twice. Use sparingly.

> [!tip] Interview Answer Template
> "Cherry-pick applies a specific commit from one branch to another. I use it most for back-porting hotfixes: the fix lands on main, then I cherry-pick it onto the release support branch. It's also useful if a useful commit got buried in a messy feature branch — I can extract just that commit. The risk is creating duplicate commits if that branch is later merged normally."

---

## 18. Git Fetch vs Git Pull
**Difficulty:** 🟡 Medium

### Git Fetch
Downloads remote changes **without integrating** them into your working branch. Safe — it never modifies your local files.

```bash
git fetch origin         # fetch all branches from origin
git fetch origin main    # fetch only main

# After fetch, you can inspect before merging
git log HEAD..origin/main   # see what's new on remote
git diff HEAD origin/main   # diff your branch vs remote
```

### Git Pull
`git pull` = `git fetch` + `git merge` (or `git rebase` if configured). Immediately integrates remote changes.

```bash
git pull origin main         # fetch + merge
git pull --rebase origin main # fetch + rebase (cleaner history)
```

### Which to use

| Situation | Command |
|---|---|
| Want to inspect before integrating | `git fetch` |
| Routine sync on a clean branch | `git pull --rebase` |
| Never want surprise merge commits | Configure: `git config pull.rebase true` |

```bash
# Recommended global setting
git config --global pull.rebase true
```

> [!tip] Interview Answer Template
> "git fetch downloads new commits and branches from the remote but doesn't touch your working branch — it's always safe. git pull does a fetch plus merge (or rebase), immediately updating your branch. I prefer git fetch followed by inspection when I'm in the middle of work, and git pull --rebase for routine syncing since it keeps a linear history without creating unnecessary merge commits."

---

## 19. Why Husky is Useful
**Difficulty:** 🟡 Medium

### What Husky does
Husky makes it easy to manage **Git hooks** in a project. Without Husky, Git hooks are just shell scripts in `.git/hooks/` that are not tracked by version control — every developer has to set them up manually.

With Husky, hooks are:
- Stored in the repository (`.husky/` directory).
- Installed automatically when anyone runs `npm install`.
- Shareable across the entire team.

### Setup
```bash
npm install --save-dev husky
npx husky init  # creates .husky/pre-commit with an example hook
```

### Common hooks with Husky

#### pre-commit — lint and format changed files
```sh
# .husky/pre-commit
npx lint-staged
```
```json
// package.json
{
  "lint-staged": {
    "*.{ts,tsx,js,jsx}": ["eslint --fix", "prettier --write"],
    "*.{css,scss,md}":   ["prettier --write"]
  }
}
```

#### commit-msg — enforce conventional commits
```sh
# .husky/commit-msg
npx commitlint --edit "$1"
```
```js
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  // Enforces: feat:, fix:, docs:, chore:, refactor:, test:
};
```

#### pre-push — run tests before pushing
```sh
# .husky/pre-push
npm test -- --passWithNoTests
```

### Value proposition
| Without Husky | With Husky |
|---|---|
| Hooks in `.git/hooks/` are not committed | Hooks in `.husky/` are version-controlled |
| Every developer must set up hooks manually | `npm install` sets up everything |
| Inconsistent enforcement | Every developer runs the same checks |
| Linting runs only in CI (slow feedback) | Linting runs locally before commit (fast feedback) |

> [!tip] Interview Answer Template
> "Husky brings Git hooks into version control. Without it, pre-commit hooks are scripts that each developer has to configure locally — they're not shared, so enforcement is inconsistent. With Husky, hooks are committed to the repository and installed automatically on npm install. I use it to run lint-staged before every commit (so only changed files are linted, keeping it fast) and commitlint to enforce conventional commit message format, which powers automatic changelogs."
