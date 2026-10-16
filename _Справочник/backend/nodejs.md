> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Node.js]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Node.js & Async JavaScript — Interview Prep

> [!important]
> **Difficulty legend:** 🟢 Easy &nbsp;|&nbsp; 🟡 Medium &nbsp;|&nbsp; 🔴 High priority

---

## Table of Contents

### Node.js

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Node.js History]] | 🟢 Easy |
| 2 | [[#ESM vs CommonJS Modules]] | 🟡 Low priority |
| 3 | [[#How to Choose an npm Package]] | 🟡 Low priority |
| 4 | [[#Logging with Winston]] | 🟡 Low priority |
| 5 | [[#Debugging Node.js]] | 🟡 Low priority |
| 6 | [[#PM2 — Keeping Applications Alive]] | 🟡 Low priority |
| 7 | [[#Error Handling]] | 🟡 Medium |
| 8 | [[#Async Error Handling]] | 🔴 High priority |
| 9 | [[#Event Emitter + Error Handling]] | 🔴 High priority |
| 10 | [[#Working with the File System]] | 🟡 Medium |
| 11 | [[#Event Loop in Node.js — setImmediate and nextTick]] | 🔴 High priority |
| 12 | [[#Node.js vs JavaScript — Key Differences]] | 🟢 Easy |
| 13 | [[#Async vs Parallel — How Node.js Works]] | 🟡 Medium |
| 14 | [[#Non-Blocking Event-Driven Architecture]] | 🟡 Medium |
| 15 | [[#libuv]] | 🟡 Medium |
| 16 | [[#Streams in Node.js]] | 🔴 High priority |
| 17 | [[#Buffers in Node.js]] | 🔴 High priority |
| 18 | [[#Threads vs Processes]] | 🔴 High priority |
| 19 | [[#When to Use Node.js]] | 🟡 Medium |
| 20 | [[#Worker Threads]] | 🔴 High priority |
| 21 | [[#Child Processes]] | 🟡 Medium |
| 22 | [[#Cluster Mode]] | 🟡 Medium |
| 23 | [[#Code Review Checklist and Refactoring]] | 🟡 Medium |
| 24 | [[#Package Managers — npm vs pnpm vs yarn]] | 🟢 Easy |

### Async JavaScript

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#How the JavaScript Event Loop Works]] | 🔴 High priority |
| 2 | [[#Microtasks vs Macrotasks]] | 🟢 Easy |
| 3 | [[#Promises — then catch async-await]] | 🟡 Medium |
| 4 | [[#Promise.all, Promise.race, Promise.any]] | 🟡 Medium |
| 5 | [[#Error Handling with Promises]] | 🟡 Medium |
| 6 | [[#Callback Hell]] | 🟢 Easy |

---

## Node.js

---

## Node.js History
🟢 Easy

> [!tip] Interview hint
> Keep this short. Interviewers ask this to check whether you have context, not to hear a lecture. One concise paragraph is perfect.

**Node.js** was created by **Ryan Dahl** and first released in **2009**. Dahl was frustrated by the limitations of Apache HTTP Server (which blocked on each connection) and wanted to build a platform that could handle many concurrent connections with minimal overhead.

Key milestones:
- **2009** — Ryan Dahl unveils Node.js at JSConf EU, built on Google's V8 JavaScript engine + libuv for async I/O.
- **2010** — npm (Node Package Manager) is introduced by Isaac Schlueter.
- **2011** — npm 1.0 released; Windows support added.
- **2014** — io.js forks from Node.js due to governance concerns with Joyent.
- **2015** — io.js and Node.js merge; the **Node.js Foundation** is formed; Node.js 4.0 LTS released.
- **2019** — Node.js Foundation merges with JS Foundation to form the **OpenJS Foundation**.
- **2020+** — ES Modules support stabilized, experimental worker threads promoted to stable, native fetch added (v18).

> [!note]
> The main design philosophy: **event-driven, non-blocking I/O** on a single-threaded JavaScript runtime. This makes Node.js excellent for I/O-heavy workloads (APIs, real-time apps) but not ideal for CPU-heavy computation.

---

## ESM vs CommonJS Modules
🟡 Low priority

> [!tip] Interview hint
> The key points interviewers want to hear: syntax difference, static vs dynamic, tree-shaking, `"type": "module"` in package.json, interoperability gotchas.

### CommonJS (CJS) — the original Node.js module system

```javascript
// Exporting
const greet = (name) => `Hello, ${name}`;
module.exports = { greet };
// or
module.exports.greet = greet;

// Importing
const { greet } = require('./greet');
const greet = require('./greet').greet;
```

**How it works:**
- Modules are loaded **synchronously** at runtime.
- `require()` returns a **copy** of the exported object (cached after first load).
- Works great in Node.js server environments where I/O timing doesn't matter for module loading.

### ES Modules (ESM) — the JavaScript standard

```javascript
// Exporting (named)
export const greet = (name) => `Hello, ${name}`;

// Exporting (default)
export default function greet(name) { return `Hello, ${name}`; }

// Importing
import { greet } from './greet.js'; // note: .js extension required in ESM
import greet from './greet.js';

// Dynamic import (lazy loading)
const { greet } = await import('./greet.js');
```

**How it works:**
- Imports are **static** — analyzed at parse time, not at runtime.
- Enables **tree-shaking** (bundlers can eliminate unused exports).
- Modules are loaded **asynchronously**.
- Exports are **live bindings** (not copies) — changes to the original are reflected.

### Enabling ESM in Node.js

```json
// package.json — treat all .js files as ESM
{
  "type": "module"
}
```

Or use file extensions:
- `.mjs` → always treated as ESM
- `.cjs` → always treated as CommonJS
- `.js` → depends on `"type"` in the nearest `package.json`

### Key Differences Table

| Feature | CommonJS | ESM |
|---|---|---|
| Syntax | `require()` / `module.exports` | `import` / `export` |
| Loading | Synchronous | Asynchronous |
| Analysis | Runtime | Parse time (static) |
| Exports | Copies (snapshot) | Live bindings |
| Tree-shaking | No | Yes |
| Top-level await | No | Yes |
| `__dirname` / `__filename` | Available | Not available (use `import.meta.url`) |
| Default in Node.js | Yes | Opt-in |

### Interoperability

```javascript
// ESM can import CJS (but only default export)
import packageName from 'some-cjs-package'; // works
import { named } from 'some-cjs-package'; // may not work

// CJS can require() ESM since Node.js 22.12 / 20.19 (sync ESM graphs only —
// no top-level await); older versions or ESM with top-level await need dynamic import
const { greet } = require('./esm-module.mjs');
const { greet: greet2 } = await import('./esm-module.js');
```

> [!important]
> In ESM, `__dirname` and `__filename` are not available. Use this pattern instead:
> ```javascript
> import { fileURLToPath } from 'node:url';
> import { dirname } from 'node:path';
> const __filename = fileURLToPath(import.meta.url);
> const __dirname = dirname(__filename);
> ```

**Resources:** [LogRocket — ES Modules in Node](https://blog.logrocket.com/es-modules-in-node-today/)

---

## How to Choose an npm Package
🟡 Low priority

> [!tip] Interview hint
> Show that you evaluate packages systematically, not just by star count. Mention security and maintenance.

When choosing an npm package, evaluate:

1. **Weekly downloads** — high download count = widely adopted, more community support.
2. **Last publish date** — is it actively maintained? Stale packages accumulate security debt.
3. **Open issues / PRs** — how responsive are maintainers?
4. **GitHub stars & forks** — signal of community trust.
5. **Bundle size** — use [bundlephobia.com](https://bundlephobia.com) to check impact on bundle size.
6. **Dependencies** — packages with many transitive dependencies carry more risk.
7. **License** — MIT/Apache are safe; GPL may have implications for commercial use.
8. **Security audits** — run `npm audit` after installing; check Snyk or GitHub's Dependabot alerts.
9. **TypeScript types** — does it ship types or have `@types/` definitions?
10. **Alternatives** — compare with 2-3 alternatives before committing.

```bash
npm info <package-name>   # see metadata
npm audit                 # security audit
npx bundlephobia <package-name>
```

**Resources:** [BetterProgramming — How to Choose npm Package](https://betterprogramming.pub/how-to-choose-the-right-npm-package-for-your-project-c3d1cc25285e)

---

## Logging with Winston
🟡 Low priority

> [!tip] Interview hint
> Know the difference between `console.log` and a proper logger. Mention log levels, transports, and structured logging.

**Winston** is the most popular logging library for Node.js. It supports multiple transports (console, file, HTTP, databases) and structured JSON logging.

```javascript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',  // log 'info' and above (error, warn, info)
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()       // structured JSON — great for log aggregators
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

// Usage
logger.info('Server started', { port: 3000 });
logger.warn('Deprecation warning', { method: 'oldMethod' });
logger.error('Unhandled error', { error: err.message, stack: err.stack });
```

**Log levels (severity order):** `error` > `warn` > `info` > `http` > `verbose` > `debug` > `silly`

**Why not `console.log`?**
- No log levels
- No structured output (hard to query in log aggregators like Elasticsearch/Datadog)
- No transports (can't write to file or external services)
- No timestamps built-in

**Morgan** is typically paired with Winston for HTTP request logging middleware:

```javascript
import morgan from 'morgan';
app.use(morgan('combined', { stream: { write: (msg) => logger.http(msg.trim()) } }));
```

**Resources:** [BetterStack — Winston & Morgan Guide](https://betterstack.com/community/guides/logging/how-to-install-setup-and-use-winston-and-morgan-to-log-node-js-applications/)

---

## Debugging Node.js
🟡 Low priority

> [!tip] Interview hint
> Mention at least 3 tools. Show that you go beyond `console.log`.

### Tools & Techniques

**1. Built-in Node.js Inspector**
```bash
node --inspect server.js          # attach debugger on port 9229
node --inspect-brk server.js      # break on first line
```
Open `chrome://inspect` in Chrome → DevTools debugger with breakpoints, call stack, variable inspection.

**2. VS Code Debugger**
Add `.vscode/launch.json`:
```json
{
  "type": "node",
  "request": "launch",
  "name": "Debug Server",
  "program": "${workspaceFolder}/src/server.js",
  "skipFiles": ["<node_internals>/**"]
}
```

**3. `ndb`** — enhanced Chrome DevTools for Node.js: `npx ndb node server.js`

**4. Clinic.js** — performance profiling and flame graphs:
```bash
npx clinic doctor -- node server.js   # detect bottlenecks
npx clinic flame -- node server.js    # CPU flame graph
```

**5. `node --prof`** — V8 profiler for CPU-intensive workload analysis.

**6. Environment-based logging** — use `DEBUG=app:* node server.js` with the `debug` package.

**Resources:** [BetterStack — Node.js Debugging](https://betterstack.com/community/guides/scaling-nodejs/nodejs-debugging/)

---

## PM2 — Keeping Applications Alive
🟡 Low priority

> [!tip] Interview hint
> PM2 = process manager for Node.js. Key features: auto-restart, cluster mode, log management, zero-downtime reload.

**PM2** is a production process manager. It keeps your Node.js app running, restarts it on crashes, and provides cluster mode out of the box.

```bash
# Install
npm install -g pm2

# Start app
pm2 start server.js --name my-api

# Cluster mode (utilize all CPU cores)
pm2 start server.js -i max

# Restart / Stop
pm2 restart my-api
pm2 stop my-api
pm2 delete my-api

# Monitor
pm2 status
pm2 monit       # live dashboard
pm2 logs        # tail logs

# Auto-start on system reboot
pm2 startup
pm2 save
```

**ecosystem.config.js** — declarative config:
```javascript
module.exports = {
  apps: [{
    name: 'my-api',
    script: './src/server.js',
    instances: 'max',       // cluster mode
    exec_mode: 'cluster',
    env: { NODE_ENV: 'development' },
    env_production: { NODE_ENV: 'production' },
    watch: false,
    max_memory_restart: '1G',
  }],
};
```

**Zero-downtime reload:**
```bash
pm2 reload my-api   # graceful reload (vs pm2 restart which kills all at once)
```

**Resources:** [BetterStack — PM2 Guide](https://betterstack.com/community/guides/scaling-nodejs/pm2-guide/)

---

## Error Handling
🟡 Medium

> [!tip] Interview hint
> Structure your answer around: operational errors vs programmer errors, custom error classes, centralized error handler, and never swallowing errors silently.

### Operational Errors vs Programmer Errors

| Type | Definition | Examples | How to handle |
|---|---|---|---|
| Operational | Expected failures in a correct program | DB connection lost, invalid user input, 404 | Handle gracefully, return proper response |
| Programmer | Bugs in the code | `undefined.property`, wrong argument type | Fix the bug; don't try to recover at runtime |

### Custom Error Classes

```javascript
// Base application error
class AppError extends Error {
  constructor(message, statusCode = 500, isOperational = true) {
    super(message);
    this.name = this.constructor.name;
    this.statusCode = statusCode;
    this.isOperational = isOperational;
    Error.captureStackTrace(this, this.constructor);
  }
}

// Specific error types
class NotFoundError extends AppError {
  constructor(resource = 'Resource') {
    super(`${resource} not found`, 404);
  }
}

class ValidationError extends AppError {
  constructor(message) {
    super(message, 422);
  }
}

class UnauthorizedError extends AppError {
  constructor() {
    super('Authentication required', 401);
  }
}
```

### Centralized Error Handler (Express)

```javascript
// errorHandler.js
function errorHandler(err, req, res, next) {
  const statusCode = err.statusCode || 500;
  const isOperational = err.isOperational || false;

  // Log non-operational errors (bugs) with full stack
  if (!isOperational) {
    console.error('FATAL ERROR:', err);
    // notify Sentry/Datadog here
  }

  res.status(statusCode).json({
    status: 'error',
    message: isOperational ? err.message : 'Something went wrong',
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack }),
  });
}

// Catch unhandled exceptions at process level
process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err);
  process.exit(1); // mandatory restart
});

process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
  process.exit(1);
});
```

> [!important]
> **Never swallow errors silently.** `catch(err => {})` with an empty body is one of the most dangerous patterns in Node.js. Always at minimum log the error.

**Resources:** [javascript.info — Custom Errors](https://javascript.info/custom-errors) | [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

---

## Async Error Handling
🔴 High priority

> [!tip] Interview hint
> Cover all three surfaces: unhandled promise rejections, async/await try-catch, and the Express async wrapper pattern. This is a very common interview topic.

### 1. Promise `.catch()`

```javascript
fetchUser(id)
  .then(user => processUser(user))
  .then(result => res.json(result))
  .catch(err => next(err));  // pass to Express error handler
```

### 2. `async/await` with `try/catch`

```javascript
async function getUser(req, res, next) {
  try {
    const user = await User.findById(req.params.id);
    if (!user) throw new NotFoundError('User');
    res.json(user);
  } catch (err) {
    next(err);  // always forward to error middleware
  }
}
```

### 3. Async wrapper utility (avoid try/catch repetition)

```javascript
// Utility: wraps async route handlers to catch rejections automatically
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

// Usage — no try/catch needed
router.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await User.findById(req.params.id);
  if (!user) throw new NotFoundError('User');
  res.json(user);
}));
```

### 4. Unhandled Rejection Guard

```javascript
// Any promise rejection not caught will trigger this
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection at:', promise, 'reason:', reason);
  // graceful shutdown + restart via PM2
  server.close(() => process.exit(1));
});
```

### 5. Error propagation in Promise chains

```javascript
// Errors propagate until the first .catch()
Promise.resolve()
  .then(() => { throw new Error('step 1 failed'); })
  .then(() => console.log('this is skipped'))
  .then(() => console.log('this is also skipped'))
  .catch(err => console.log('caught:', err.message)); // caught: step 1 failed
```

### 6. Re-throwing in `.catch()`

```javascript
fetch('/api/data')
  .catch(err => {
    if (err instanceof NetworkError) {
      return retryFetch('/api/data'); // recover
    }
    throw err; // re-throw unknown errors
  })
  .catch(err => console.error('Final error:', err));
```

> [!important]
> In `async/await`, an unhandled rejection in any `await`-ed promise will propagate up as a thrown error. **Always wrap top-level async calls in try/catch or `.catch()`.**

**Resources:** [javascript.info — Promise Error Handling](https://javascript.info/promise-error-handling)

---

## Event Emitter + Error Handling
🔴 High priority

> [!tip] Interview hint
> Know the core API (on, once, emit, removeListener, off), the special 'error' event behavior, and memory leak warnings. The EventEmitter pattern underpins most of Node.js internals (streams, HTTP server, etc.)

### Core API

```javascript
import { EventEmitter } from 'node:events';

const emitter = new EventEmitter();

// Subscribe (listen)
emitter.on('data', (payload) => {
  console.log('received:', payload);
});

// Subscribe once (auto-removes after first call)
emitter.once('connect', () => {
  console.log('connected — this fires only once');
});

// Emit
emitter.emit('data', { id: 1, value: 'hello' });

// Remove listener
const handler = (data) => console.log(data);
emitter.on('data', handler);
emitter.off('data', handler);      // same as removeListener

// List listeners
emitter.eventNames();              // ['data', 'connect']
emitter.listenerCount('data');     // 1
```

### Error Event — Special Behavior

```javascript
// ⚠️ If 'error' is emitted without a listener, Node.js THROWS an uncaught exception
emitter.emit('error', new Error('something broke'));
// → This crashes the process if no 'error' listener is registered!

// ✅ Always register an error listener
emitter.on('error', (err) => {
  console.error('EventEmitter error:', err.message);
});
```

### Custom EventEmitter Class

```javascript
import { EventEmitter } from 'node:events';

class DataPipeline extends EventEmitter {
  constructor() {
    super();
    this.processed = 0;
  }

  process(data) {
    try {
      const result = this._transform(data);
      this.processed++;
      this.emit('data', result);
      this.emit('progress', { count: this.processed });
    } catch (err) {
      this.emit('error', err);  // proper error emission
    }
  }

  _transform(data) {
    if (!data) throw new Error('Empty data');
    return data.toString().toUpperCase();
  }
}

const pipeline = new DataPipeline();
pipeline.on('data', (result) => console.log('Result:', result));
pipeline.on('error', (err) => console.error('Pipeline error:', err.message));
pipeline.on('progress', ({ count }) => console.log(`Processed: ${count}`));

pipeline.process('hello');  // Result: HELLO
```

### Memory Leak Warning

```javascript
// Node.js warns if >10 listeners are added for the same event
emitter.setMaxListeners(20);  // increase limit
emitter.setMaxListeners(0);   // unlimited (use with caution)

// Check current max
emitter.getMaxListeners();
```

> [!important]
> Not removing listeners (especially in long-running processes) is a **common source of memory leaks**. Always call `off()` or use `once()` when the listener is no longer needed.

### process.nextTick with EventEmitter

```javascript
class MyEmitter extends EventEmitter {
  constructor() {
    super();
    // ✅ Defer emit so consumers can attach listeners first
    process.nextTick(() => this.emit('ready'));
  }
}

const e = new MyEmitter();
e.on('ready', () => console.log('ready!')); // this works
// Without nextTick, 'ready' fires before .on() is called → missed
```

---

## Working with the File System
🟡 Medium

> [!tip] Interview hint
> Always prefer async `fs.promises` (or the `fs/promises` module) over callback-based `fs` in modern Node.js. Mention streams for large files.

### Modern async API (`fs/promises`)

```javascript
import { readFile, writeFile, appendFile, unlink, mkdir, readdir, stat } from 'node:fs/promises';

// Read file
const content = await readFile('./data.txt', { encoding: 'utf-8' });

// Write file (overwrites)
await writeFile('./output.txt', 'Hello World', { encoding: 'utf-8' });

// Append
await appendFile('./log.txt', `${new Date().toISOString()} — event\n`);

// Delete
await unlink('./temp.txt');

// Create directory
await mkdir('./uploads', { recursive: true }); // recursive: won't throw if exists

// List directory
const files = await readdir('./src');

// File metadata
const info = await stat('./data.txt');
console.log(info.size, info.mtime, info.isDirectory());
```

### Checking if a file exists (modern pattern)

```javascript
import { access, constants } from 'node:fs/promises';

async function fileExists(path) {
  try {
    await access(path, constants.F_OK);
    return true;
  } catch {
    return false;
  }
}
```

### Watching for file changes

```javascript
import { watch } from 'node:fs';

const watcher = watch('./config.json', { encoding: 'utf-8' }, (eventType, filename) => {
  console.log(`${filename} changed: ${eventType}`);
});

// Cleanup
watcher.close();
```

> [!note]
> For large files, always use **streams** instead of `readFile`. `readFile` loads the entire file into memory. A 1GB log file would allocate 1GB of RAM.

**Resources:** [DigitalOcean — Node.js fs Module](https://www.digitalocean.com/community/tutorials/how-to-work-with-files-using-the-fs-module-in-node-js)

---

## Event Loop in Node.js — setImmediate and nextTick
🔴 High priority

> [!tip] Interview hint
> This is one of the most asked Node.js questions. Nail the 6 phases, then explain nextTick vs setImmediate vs setTimeout(0). Draw the diagram if you can. Use the I/O cycle example to prove you really understand it.

### What is the Event Loop?

The event loop allows Node.js to perform **non-blocking I/O** despite running JavaScript on a **single thread**. Instead of blocking while waiting for I/O, Node.js offloads operations to the OS/libuv thread pool, then processes the callbacks when results are ready.

### The 6 Phases

```
┌───────────────────────────┐
┌─>│         1. TIMERS         │  ← setTimeout, setInterval callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │   2. PENDING CALLBACKS    │  ← deferred system errors (e.g. TCP ECONNREFUSED)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     3. IDLE, PREPARE      │  ← internal use only
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │         4. POLL           │  ← retrieve new I/O events; execute I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │         5. CHECK          │  ← setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤    6. CLOSE CALLBACKS     │  ← socket.on('close', ...) etc.
   └───────────────────────────┘
```

**After EACH phase** (and between callbacks), Node.js drains:
1. `process.nextTick()` queue (nextTickQueue)
2. Microtask queue (resolved Promises)

### Phase Deep-Dives

**Timers Phase:** Runs callbacks from `setTimeout()` and `setInterval()` whose threshold time has passed. Note: the delay is a *minimum*, not a guarantee — system load can delay execution.

**Poll Phase:** The heart of the event loop.
- If the poll queue has callbacks → execute them all.
- If poll queue is empty:
  - If `setImmediate()` is scheduled → move to check phase.
  - Otherwise → block here waiting for new I/O events (up to a calculated timeout).

**Check Phase:** Runs `setImmediate()` callbacks.

### setImmediate() vs setTimeout(0)

```javascript
// Outside I/O — ORDER IS NON-DETERMINISTIC
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
// May print either order depending on OS scheduler + startup time

// Inside an I/O callback — ORDER IS ALWAYS DETERMINISTIC
import { readFile } from 'node:fs';

readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
  // Always: "immediate" first, then "timeout"
  // Because: we're in poll phase → check phase (setImmediate) comes before next timers phase
});
```

### process.nextTick() — Not Part of the Event Loop

`process.nextTick()` fires **immediately after the current operation completes**, before the event loop continues to the next phase. It uses a separate `nextTickQueue`.

```javascript
console.log('1 - synchronous');

process.nextTick(() => console.log('2 - nextTick'));

setImmediate(() => console.log('4 - setImmediate'));

setTimeout(() => console.log('5 - setTimeout'), 0);

Promise.resolve().then(() => console.log('3 - microtask (Promise)'));

console.log('1b - synchronous');

// Output:
// 1 - synchronous
// 1b - synchronous
// 2 - nextTick          ← nextTick fires before microtasks
// 3 - microtask (Promise)
// 4 - setImmediate OR 5 - setTimeout  (non-deterministic outside I/O)
```

### process.nextTick() vs setImmediate()

| | `process.nextTick()` | `setImmediate()` |
|---|---|---|
| Runs | After current operation, before any I/O | After poll phase (check phase) |
| Part of event loop | No — own queue | Yes — check phase |
| Priority | Higher (runs first) | Lower |
| Risk | Can starve event loop if recursive | Safe |
| Use case | Error handling, ensure async API contract | Defer work after I/O |

```javascript
// ⚠️ This starves the event loop — I/O callbacks never run!
function infinite() {
  process.nextTick(infinite);
}
infinite();

// ✅ This does NOT starve — setImmediate yields to I/O between calls
function safe() {
  setImmediate(safe);
}
safe();
```

### Real-world use of process.nextTick()

```javascript
// Ensure EventEmitter fires AFTER listeners are attached
class Server extends EventEmitter {
  constructor() {
    super();
    process.nextTick(() => this.emit('ready'));
    // Without nextTick: emit fires before .on('ready') is called
  }
}

// Validate arguments asynchronously (before next I/O tick)
function readData(path, callback) {
  if (typeof path !== 'string') {
    return process.nextTick(callback, new TypeError('path must be a string'));
  }
  fs.readFile(path, callback);
}
```

**Resources:** [Node.js Docs — Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) | [Builder.io — Visual Guide](https://www.builder.io/blog/visual-guide-to-nodejs-event-loop)

---

## Node.js vs JavaScript — Key Differences
🟢 Easy

> [!tip] Interview hint
> JavaScript is the language; Node.js is a runtime. Briefly: browser APIs vs Node APIs, global objects, module system.

| | JavaScript (Browser) | Node.js |
|---|---|---|
| **Runtime** | V8 inside the browser | V8 + libuv + Node APIs |
| **Global object** | `window` | `global` (or `globalThis` in both) |
| **DOM/BOM** | Available (`document`, `navigator`, etc.) | Not available |
| **File system** | No access | `fs` module |
| **Networking** | Fetch API, WebSocket | `http`, `net`, `dgram` modules |
| **Module system** | ESM (native in modern browsers) | CJS (default) + ESM (opt-in) |
| **Threading** | Web Workers | Worker Threads |
| **Process control** | No | `process` object (env vars, exit, argv) |
| **Package manager** | None built-in | npm / yarn / pnpm |

**Node.js adds:**
- `process` — environment variables, CLI args, `process.exit()`, signals
- `Buffer` — binary data handling
- `EventEmitter` — pub/sub pattern
- Built-in modules: `fs`, `path`, `http`, `stream`, `crypto`, `os`, `child_process`, `worker_threads`

---

## Async vs Parallel — How Node.js Works
🟡 Medium

> [!tip] Interview hint
> Key distinction: Node.js is **asynchronous and concurrent** but **not parallel** for JavaScript code. Offloaded I/O operations run in parallel in the OS/thread pool. This is the core mental model.

### Asynchronous (Non-blocking)
JavaScript code in Node.js executes on **a single thread**. When an async operation (like reading a file) is initiated, Node.js hands it off to libuv/OS and moves on. The callback runs later when the operation completes.

This is **concurrency** — many tasks are in progress at the same time, but only one JavaScript callback runs at any moment.

### Parallel
Multiple operations **literally execute simultaneously** on multiple CPU cores/threads.

Node.js achieves parallelism via:
- **libuv thread pool** (default 4 threads) — handles file I/O, DNS lookups, crypto operations
- **Worker Threads** — run JavaScript in parallel threads
- **Child Processes** — separate OS processes
- **Cluster Mode** — multiple Node.js processes on different cores

```javascript
// These three file reads run IN PARALLEL in libuv's thread pool
// Even though Node.js is single-threaded for JS
Promise.all([
  fs.promises.readFile('file1.txt'),
  fs.promises.readFile('file2.txt'),
  fs.promises.readFile('file3.txt'),
]).then(([f1, f2, f3]) => console.log('all done'));

// Adjust libuv thread pool size (default: 4)
process.env.UV_THREADPOOL_SIZE = 8;
```

> [!note]
> **Node.js is single-threaded for JavaScript but multi-threaded for I/O under the hood.** This is why it handles thousands of concurrent connections efficiently without spawning a thread per connection (unlike traditional Apache-style servers).

**Resources:** [LevelUp — Concurrency and Parallelism in Node.js](https://levelup.gitconnected.com/concurrency-and-parallelism-in-nodejs-techniques-and-considerations-dde2ecf28bcb)

---

## Non-Blocking Event-Driven Architecture
🟡 Medium

> [!tip] Interview hint
> Explain why this matters: compare to blocking (thread-per-request) model. The analogy: a waiter who takes orders and serves multiple tables vs a waiter who stands at one table until the food arrives.

### Blocking vs Non-Blocking

```javascript
// ❌ BLOCKING — the thread waits idle during I/O
const data = fs.readFileSync('./large-file.txt'); // blocks 200ms
doNextTask(); // waits until above completes

// ✅ NON-BLOCKING — the thread is free during I/O
fs.readFile('./large-file.txt', (err, data) => {
  // callback runs when I/O completes
  doSomethingWithData(data);
});
doNextTask(); // runs immediately, doesn't wait
```

### Event-Driven Pattern

The **event-driven** model means Node.js reacts to events rather than polling. An event loop continuously listens for events (HTTP requests, file I/O completion, timers firing) and dispatches them to registered callbacks.

```
Client Request
      │
      ▼
  Event Queue ──→ Event Loop ──→ Execute Callback ──→ Response
                      │
                      └──→ Offload I/O to libuv ──→ (callback queued when done)
```

### Why This Matters for Performance

Traditional thread-per-request server (Apache):
- 10,000 concurrent connections = 10,000 threads
- Each thread uses ~1-2MB RAM → 10-20GB RAM
- Context-switching overhead

Node.js event-driven server:
- 10,000 concurrent connections = 1 JS thread
- I/O handled by small libuv thread pool
- Excellent for I/O-bound workloads

**Resources:** [freeCodeCamp — Node.js Event-Driven Architecture](https://www.freecodecamp.org/news/understanding-node-js-event-driven-architecture-223292fcbc2d/)

---

## libuv
🟡 Medium

> [!tip] Interview hint
> libuv is the C library that gives Node.js its superpower — async I/O across platforms. Mention the thread pool and its size (4 by default).

**libuv** is a multi-platform C library that provides Node.js with:
- **Asynchronous I/O** — file system, DNS, networking
- **Event loop** implementation
- **Thread pool** for operations that can't be done asynchronously by the OS (file I/O, DNS resolution, crypto)
- **Cross-platform abstraction** — same code works on Linux (epoll), macOS (kqueue), Windows (IOCP)

### libuv Thread Pool

```
Node.js (V8, single JS thread)
          │
          │ delegates I/O
          ▼
  libuv Thread Pool (4 threads by default)
    Thread 1: readFile('a.txt')
    Thread 2: readFile('b.txt')
    Thread 3: DNS lookup
    Thread 4: crypto.pbkdf2()
          │
          │ callback queued when done
          ▼
     Event Loop (poll phase)
```

Operations using the thread pool:
- File system operations (`fs.readFile`, etc.)
- DNS lookups (`dns.lookup`)
- CPU-heavy crypto (`crypto.pbkdf2`, `crypto.randomBytes`)
- Custom C++ add-ons using thread pool

Network I/O (TCP, UDP) does **not** use the thread pool — it uses the OS kernel's native async mechanisms (epoll/kqueue/IOCP).

```javascript
// Increase thread pool for heavy crypto or file I/O workloads
// Must be set before requiring any modules
process.env.UV_THREADPOOL_SIZE = '16';
```

**Resources:** [GeeksforGeeks — libuv in Node.js](https://www.geeksforgeeks.org/node-js/libuv-in-node-js/)

---

## Streams in Node.js
🔴 High priority

> [!tip] Interview hint
> The key insight: streams process data **chunk by chunk** instead of loading everything into memory. This is critical for large files, video streaming, and real-time data. Know the 4 types and pipe().

### Why Streams?

```javascript
// ❌ Without streams — loads entire file into memory
const file = await fs.promises.readFile('./10gb-video.mp4');
res.send(file); // needs 10GB of RAM

// ✅ With streams — chunks flow through, minimal memory
const readStream = fs.createReadStream('./10gb-video.mp4');
readStream.pipe(res); // uses ~64KB at a time
```

### 4 Types of Streams

| Type | Description | Example |
|---|---|---|
| **Readable** | Source of data | `fs.createReadStream`, `http.IncomingMessage` |
| **Writable** | Destination for data | `fs.createWriteStream`, `http.ServerResponse` |
| **Duplex** | Both readable and writable | TCP socket (`net.Socket`) |
| **Transform** | Duplex that modifies data | `zlib.createGzip()`, `crypto.createCipher()` |

### Readable Stream

```javascript
import { createReadStream } from 'node:fs';

const readStream = createReadStream('./large-file.txt', {
  encoding: 'utf-8',
  highWaterMark: 64 * 1024,  // 64KB chunks
});

readStream.on('data', (chunk) => {
  console.log(`Received ${chunk.length} bytes`);
});

readStream.on('end', () => console.log('Done reading'));
readStream.on('error', (err) => console.error('Stream error:', err));
```

### Writable Stream

```javascript
import { createWriteStream } from 'node:fs';

const writeStream = createWriteStream('./output.txt');

writeStream.write('Hello ');
writeStream.write('World\n');
writeStream.end(); // signal end of writing

writeStream.on('finish', () => console.log('Write complete'));
writeStream.on('error', (err) => console.error(err));
```

### Piping — Composing Streams

```javascript
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';
import { pipeline } from 'node:stream/promises';

// Compress a file using streams + pipeline (error-safe piping)
await pipeline(
  createReadStream('./input.txt'),
  createGzip(),
  createWriteStream('./input.txt.gz')
);
console.log('Compressed successfully');
```

> [!important]
> Use `stream.pipeline()` instead of `.pipe()` in production — `pipe()` does not automatically handle errors or cleanup, while `pipeline()` does.

### Transform Stream (Custom)

```javascript
import { Transform } from 'node:stream';

class UpperCaseTransform extends Transform {
  _transform(chunk, encoding, callback) {
    this.push(chunk.toString().toUpperCase());
    callback();
  }
}

await pipeline(
  createReadStream('./input.txt'),
  new UpperCaseTransform(),
  createWriteStream('./output.txt')
);
```

### Backpressure

```javascript
const writable = getWritableStream();
const readable = getReadableStream();

readable.on('data', (chunk) => {
  const ok = writable.write(chunk);
  if (!ok) {
    // Writable buffer full — pause reading
    readable.pause();
    writable.once('drain', () => readable.resume());
  }
});
// Note: pipeline() handles backpressure automatically
```

**Resources:** [DigitalOcean — Streams in Node.js](https://www.digitalocean.com/community/tutorials/how-to-work-with-files-using-streams-in-node-js)

---

## Buffers in Node.js
🔴 High priority

> [!tip] Interview hint
> Buffers represent raw binary data. They exist because JavaScript strings are UTF-16, but network/file I/O works with bytes. Know Buffer.from(), Buffer.alloc(), and encoding conversions.

### What is a Buffer?

A `Buffer` is a fixed-size chunk of memory allocated **outside the V8 heap**, used to store raw binary data. Introduced because:
- JavaScript `string` type is UTF-16 encoded (2 bytes per char) — inefficient for binary data
- Network packets, files, images, etc. are raw bytes
- Buffers are stored in C++ land for performance

### Creating Buffers

```javascript
// From a string
const buf1 = Buffer.from('Hello World', 'utf-8');
console.log(buf1);          // <Buffer 48 65 6c 6c 6f ...>
console.log(buf1.length);   // 11 (bytes)

// Allocate a zeroed buffer (safe — zeros out memory)
const buf2 = Buffer.alloc(10);          // 10 bytes, all zeros

// Allocate uninitialized buffer (faster, may contain old data)
const buf3 = Buffer.allocUnsafe(10);    // ⚠️ don't use without filling

// From array of bytes
const buf4 = Buffer.from([0x48, 0x65, 0x6c, 0x6c, 0x6f]); // "Hello"
```

### Converting Buffers

```javascript
const buf = Buffer.from('Hello World', 'utf-8');

// To string
buf.toString('utf-8');    // 'Hello World'
buf.toString('hex');      // '48656c6c6f20576f726c64'
buf.toString('base64');   // 'SGVsbG8gV29ybGQ='

// Supported encodings: 'utf8', 'ascii', 'base64', 'hex', 'latin1', 'binary', 'ucs2'
```

### Buffer Operations

```javascript
// Concatenate buffers
const a = Buffer.from('Hello ');
const b = Buffer.from('World');
const combined = Buffer.concat([a, b]);
combined.toString(); // 'Hello World'

// Copy
const src = Buffer.from('Hello');
const dest = Buffer.alloc(5);
src.copy(dest);

// Slice (creates a view — shares memory!)
const full = Buffer.from('Hello World');
const slice = full.slice(0, 5);  // 'Hello'
// ⚠️ Modifying slice modifies full too (shared memory)
const safeCopy = Buffer.from(full.slice(0, 5)); // independent copy

// Compare
Buffer.compare(buf1, buf2); // -1, 0, or 1
buf1.equals(buf2);          // true/false
```

### Buffers and Streams

```javascript
// Streams emit Buffers in 'data' events by default
readStream.on('data', (chunk) => {
  // chunk is a Buffer
  console.log(chunk instanceof Buffer); // true
  console.log(chunk.toString('utf-8')); // convert to string
});

// Set encoding to receive strings directly
readStream.setEncoding('utf-8');
readStream.on('data', (chunk) => {
  // chunk is now a string
});
```

> [!note]
> `Buffer.allocUnsafe()` is faster than `Buffer.alloc()` because it skips zeroing memory, but it may contain sensitive data from previous allocations. Only use it when you immediately write all bytes.

**Resources:** [DigitalOcean — Buffers in Node.js](https://www.digitalocean.com/community/tutorials/using-buffers-in-node-js)

---

## Threads vs Processes
🔴 High priority

> [!tip] Interview hint
> This is a CS fundamentals question in a Node.js context. Key points: threads share memory (fast communication, risk of race conditions), processes are isolated (safe, but IPC is expensive).

### Processes

A **process** is an independent program instance with its own:
- Memory space (heap, stack)
- File descriptors
- Environment variables
- PID (process ID)

Processes communicate via **IPC** (inter-process communication): pipes, sockets, shared memory (complex).

### Threads

A **thread** runs within a process and shares:
- Memory (heap) with other threads in the same process
- File descriptors
- Environment

Threads communicate via **shared memory** — fast, but requires synchronization (mutexes, locks) to avoid race conditions.

| Feature | Process | Thread |
|---|---|---|
| Memory | Isolated | Shared |
| Startup cost | High | Low |
| Communication | IPC (slower) | Shared memory (fast) |
| Crash isolation | Yes (other processes unaffected) | No (crash can affect whole process) |
| Use in Node.js | Child processes, Cluster | Worker Threads |

### In Node.js Context

```
Main Node.js Process
├── JS Thread (V8) ← your code runs here
├── libuv Thread Pool (4 threads) ← I/O offloading
└── V8 Internal Threads ← garbage collection, JIT compilation

// You can add:
Worker Thread 1 ← shares nothing by default; communicate via postMessage
Worker Thread 2
Child Process 1 ← separate OS process; communicate via IPC/stdio
```

### When to Use Each

- **Worker Threads** — CPU-intensive JS work (image processing, ML inference, JSON parsing of huge files). Shares memory via `SharedArrayBuffer`.
- **Child Processes** — running other programs/scripts, isolation needed, shell commands.
- **Cluster** — multiple Node.js process instances to handle HTTP load across CPU cores.

---

## When to Use Node.js
🟡 Medium

> [!tip] Interview hint
> Node.js excels at I/O-bound work. Be honest about its weakness: CPU-heavy tasks. Show you understand the trade-offs.

### Node.js is the right choice for:

1. **REST APIs / GraphQL APIs** — high concurrency, mostly I/O (DB queries, external HTTP calls)
2. **Real-time applications** — chat apps, live notifications, collaborative tools (WebSockets)
3. **Microservices** — small, fast, lightweight services
4. **BFF (Backend for Frontend)** — aggregating multiple APIs for a specific client
5. **Streaming applications** — video streaming, file upload/download services
6. **CLI tools** — npm, ESLint, webpack are all Node.js
7. **Serverless functions** — fast cold start, great for AWS Lambda/Vercel

### Node.js is NOT ideal for:

1. **CPU-intensive computation** — video encoding, ML training, scientific computing → better use Go, Rust, Python
2. **Heavy computation per request** — each CPU-intensive request blocks the event loop for all other users
3. **Applications requiring relational data with complex queries** — not a Node.js issue per se, but consider the full stack

```javascript
// ❌ This blocks the event loop for ALL users
app.get('/fibonacci', (req, res) => {
  const result = computeHugeFibonacci(50); // CPU: 10 seconds!
  res.json({ result }); // all other requests wait 10 seconds
});

// ✅ Offload to Worker Thread
app.get('/fibonacci', async (req, res) => {
  const result = await runInWorkerThread(computeHugeFibonacci, 50);
  res.json({ result });
});
```

---

## Worker Threads
🔴 High priority

> [!tip] Interview hint
> Worker Threads solve Node.js's CPU-blocking problem while keeping memory sharing possible via SharedArrayBuffer. Know the basic setup, communication via postMessage/on('message'), and when to use them vs child processes.

### Why Worker Threads?

Node.js is single-threaded for JavaScript. A CPU-intensive task (e.g., image resizing, crypto hashing, ML inference) **blocks the event loop** — making the server unresponsive for all other users while the task runs.

Worker Threads run JavaScript in **separate V8 instances** on separate threads, without blocking the main thread.

### Basic Usage

```javascript
// worker.js
import { workerData, parentPort } from 'node:worker_threads';

function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

const result = fibonacci(workerData.n);
parentPort.postMessage(result);
```

```javascript
// main.js
import { Worker } from 'node:worker_threads';

function runFibonacciInWorker(n) {
  return new Promise((resolve, reject) => {
    const worker = new Worker('./worker.js', {
      workerData: { n }
    });
    worker.on('message', resolve);
    worker.on('error', reject);
    worker.on('exit', (code) => {
      if (code !== 0) reject(new Error(`Worker exited with code ${code}`));
    });
  });
}

// Main thread stays responsive!
app.get('/fib/:n', async (req, res) => {
  const result = await runFibonacciInWorker(parseInt(req.params.n));
  res.json({ result });
});
```

### Sharing Memory with SharedArrayBuffer

```javascript
// main.js — share memory between threads (zero-copy)
const shared = new SharedArrayBuffer(4 * 4); // 4 x int32
const arr = new Int32Array(shared);
arr[0] = 42;

const worker = new Worker('./worker.js', {
  workerData: { shared }
});

// worker.js
import { workerData } from 'node:worker_threads';
const arr = new Int32Array(workerData.shared);
console.log(arr[0]); // 42 — same memory, no copying
arr[0] = 100;
// main thread sees arr[0] === 100 too (use Atomics for safe concurrent access)
```

### Worker Thread Pool Pattern

```javascript
import { Worker } from 'node:worker_threads';
import os from 'node:os';

class WorkerPool {
  constructor(workerFile, size = os.cpus().length) {
    this.workers = Array.from({ length: size }, () => ({
      worker: new Worker(workerFile),
      busy: false,
    }));
  }

  run(data) {
    return new Promise((resolve, reject) => {
      const available = this.workers.find(w => !w.busy);
      if (!available) return reject(new Error('No available workers'));

      available.busy = true;
      available.worker.postMessage(data);
      available.worker.once('message', (result) => {
        available.busy = false;
        resolve(result);
      });
      available.worker.once('error', reject);
    });
  }
}
```

**Worker Threads vs Child Processes:**

| | Worker Threads | Child Processes |
|---|---|---|
| Memory | Can share via SharedArrayBuffer | Fully isolated |
| Communication | `postMessage` / SharedArrayBuffer | IPC / stdio |
| Startup | Fast | Slower |
| Crash isolation | Low (can affect main) | High (isolated process) |
| Use case | CPU-heavy JS tasks | Shell commands, other languages |

**Resources:** [DigitalOcean — Worker Threads](https://www.digitalocean.com/community/tutorials/how-to-use-multithreading-in-node-js)

---

## Child Processes
🟡 Medium

> [!tip] Interview hint
> Know the 4 methods: exec, execFile, spawn, fork. spawn is most versatile (streaming). fork is for Node.js scripts with built-in IPC.

### 4 Ways to Create Child Processes

**`exec()`** — runs a shell command, buffers entire output:
```javascript
import { exec } from 'node:child_process';

exec('ls -la', (err, stdout, stderr) => {
  if (err) return console.error(err);
  console.log(stdout);
});

// Promisified
import { promisify } from 'node:util';
const execAsync = promisify(exec);
const { stdout } = await execAsync('git log --oneline -5');
```

**`execFile()`** — like exec but without a shell (safer, no shell injection):
```javascript
import { execFile } from 'node:child_process';
execFile('/usr/bin/git', ['status'], (err, stdout) => console.log(stdout));
```

**`spawn()`** — streams output, best for long-running processes or large output:
```javascript
import { spawn } from 'node:child_process';

const proc = spawn('ffmpeg', ['-i', 'input.mp4', 'output.webm']);

proc.stdout.on('data', (data) => process.stdout.write(data));
proc.stderr.on('data', (data) => process.stderr.write(data));
proc.on('close', (code) => console.log(`Exit code: ${code}`));
```

**`fork()`** — spawns a Node.js child process with built-in IPC channel:
```javascript
// parent.js
import { fork } from 'node:child_process';

const child = fork('./worker.js');
child.send({ task: 'compute', n: 40 });
child.on('message', (result) => {
  console.log('Result:', result);
  child.kill();
});

// worker.js
process.on('message', ({ task, n }) => {
  if (task === 'compute') {
    process.send(fibonacci(n));
  }
});
```

**Resources:** [DigitalOcean — Child Processes](https://www.digitalocean.com/community/tutorials/how-to-launch-child-processes-in-node-js)

---

## Cluster Mode
🟡 Medium

> [!tip] Interview hint
> Cluster uses child_process.fork() under the hood to create multiple Node.js processes sharing the same port. The master process distributes incoming connections to workers. PM2's -i max flag does this automatically.

### Why Cluster?

Node.js runs on a single core by default. A server with 8 CPU cores runs at ~12.5% utilization. Cluster mode spawns one worker process per core — each handles requests independently.

```javascript
import cluster from 'node:cluster';
import http from 'node:http';
import os from 'node:os';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  console.log(`Primary PID ${process.pid} — forking ${numCPUs} workers`);

  // Fork a worker for each CPU core
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  // Auto-restart crashed workers
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died. Restarting...`);
    cluster.fork();
  });

} else {
  // Each worker runs its own HTTP server on the SAME port
  http.createServer((req, res) => {
    res.writeHead(200);
    res.end(`Handled by worker PID: ${process.pid}`);
  }).listen(3000);

  console.log(`Worker PID ${process.pid} started`);
}
```

### Cluster vs Worker Threads vs PM2

| | Cluster | Worker Threads | PM2 |
|---|---|---|---|
| Process type | Multiple Node.js processes | Multiple threads in one process | Multiple processes (uses cluster/fork) |
| Memory | Isolated per process | Can share memory | Isolated per process |
| Use case | HTTP load distribution | CPU-heavy JS tasks | Production process management |
| Complexity | Manual management | Manual management | Automated |

> [!tip]
> In production, use **PM2** with `pm2 start app.js -i max` instead of manually coding cluster logic. PM2 manages worker lifecycle, respawning, and monitoring for you.

**Resources:** [DigitalOcean — Node.js Clustering](https://www.digitalocean.com/community/tutorials/how-to-scale-node-js-applications-with-clustering)

---

## Code Review Checklist and Refactoring
🟡 Medium

> [!tip] Interview hint
> Reference goldbergyoni/nodebestpractices. Key categories: error handling, security, code structure, testing, and performance.

### Code Review Checklist (Node.js focus)

**Error Handling**
- [ ] All async operations have error handling (try/catch or .catch())
- [ ] No empty catch blocks
- [ ] Custom error classes with meaningful names
- [ ] Unhandled rejection / uncaughtException handlers at process level
- [ ] Errors are logged with enough context to debug

**Security**
- [ ] No `eval()` or `new Function()`
- [ ] User inputs are validated and sanitized
- [ ] No sensitive data in logs (passwords, tokens)
- [ ] Dependencies are audited (`npm audit`)
- [ ] Environment variables for secrets (not hardcoded)
- [ ] Rate limiting on public endpoints

**Performance**
- [ ] No synchronous I/O (`readFileSync`, `execSync`) in request handlers
- [ ] CPU-intensive work offloaded to Worker Threads
- [ ] Database queries have appropriate indexes
- [ ] No N+1 query problems

**Code Structure**
- [ ] Functions are small and do one thing
- [ ] Business logic is separated from framework code
- [ ] Configuration is externalized to env vars
- [ ] No magic numbers — use named constants

**Testing**
- [ ] Unit tests for business logic
- [ ] Integration tests for API endpoints
- [ ] Error paths are tested (not just happy path)

**Resources:** [goldbergyoni/nodebestpractices](https://github.com/goldbergyoni/nodebestpractices)

---

---

## Async JavaScript

---

## How the JavaScript Event Loop Works
🔴 High priority

> [!tip] Interview hint
> This is THE most common JavaScript interview question. Structure your answer: call stack → Web APIs → callback queue → event loop. Then add microtasks vs macrotasks. Use a concrete code example with setTimeout + Promise to demonstrate.

### Mental Model: The Big Picture

```
┌─────────────────────────────────────────────┐
│              Call Stack                      │
│  (executes synchronous code, one frame at a │
│   time — LIFO order)                        │
└─────────────────────────────────────────────┘
           │ offloads async work
           ▼
┌─────────────────────────────────────────────┐
│         Web APIs / Node.js APIs             │
│  (setTimeout, fetch, fs.readFile, etc.)     │
│  Run outside the JS thread                  │
└─────────────────────────────────────────────┘
           │ callback ready
           ▼
┌──────────────────────┐  ┌───────────────────┐
│   Microtask Queue    │  │   Macrotask Queue  │
│  (Promise.then,      │  │  (setTimeout,      │
│   queueMicrotask,    │  │   setInterval,     │
│   MutationObserver)  │  │   I/O callbacks,   │
│                      │  │   UI events)       │
└──────────────────────┘  └───────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│              Event Loop                     │
│                                             │
│  1. Execute all synchronous code            │
│  2. Drain ENTIRE microtask queue            │
│  3. Execute ONE macrotask                   │
│  4. Drain ENTIRE microtask queue again      │
│  5. Repeat from step 3                      │
└─────────────────────────────────────────────┘
```

### Execution Example

```javascript
console.log('1');  // synchronous

setTimeout(() => console.log('2'), 0);  // macrotask queue

Promise.resolve().then(() => console.log('3'));  // microtask queue

queueMicrotask(() => console.log('4'));  // microtask queue

console.log('5');  // synchronous

// Output: 1, 5, 3, 4, 2
// Reason:
// - '1' and '5' run synchronously (call stack)
// - Microtasks ('3', '4') drain before any macrotask
// - '2' runs as macrotask after microtasks are empty
```

### The Critical Rule

> **After every macrotask, the entire microtask queue is drained before the next macrotask runs.**

```javascript
setTimeout(() => {
  console.log('macrotask 1');
  Promise.resolve().then(() => console.log('microtask after macrotask 1'));
}, 0);

setTimeout(() => {
  console.log('macrotask 2');
}, 0);

// Output:
// macrotask 1
// microtask after macrotask 1   ← microtask queue drained before next macrotask
// macrotask 2
```

### Call Stack Visualization

```javascript
function multiply(a, b) { return a * b; }
function square(n) { return multiply(n, n); }
function main() {
  const result = square(4);
  console.log(result);
}
main();

// Call stack frames (LIFO):
// main() → square(4) → multiply(4, 4) → [returns 16] → square returns 16 → console.log(16) → main returns
```

**Resources:** [Lydia Hallie — JavaScript Visualized: Event Loop](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif)

---

## Microtasks vs Macrotasks
🟢 Easy

> [!tip] Interview hint
> Short answer: microtasks (Promises, queueMicrotask) run before macrotasks (setTimeout, setInterval). After EACH macrotask, ALL microtasks run. Use a code example.

### Macrotasks (Task Queue)

Added by:
- `setTimeout(fn, delay)`
- `setInterval(fn, delay)`
- `setImmediate(fn)` (Node.js)
- I/O callbacks (file read, network)
- UI rendering events (browser)
- `MessageChannel`

### Microtasks (Microtask Queue)

Added by:
- `Promise.then()` / `Promise.catch()` / `Promise.finally()`
- `queueMicrotask(fn)`
- `MutationObserver` callbacks (browser)
- `process.nextTick(fn)` (Node.js — highest priority, runs before other microtasks)

### Processing Order Rule

```
Execute all synchronous code (call stack)
    ↓
Drain ALL microtasks
    ↓
Execute ONE macrotask
    ↓
Drain ALL microtasks
    ↓
Execute ONE macrotask
    ↓
... (repeat)
```

### Code Examples

```javascript
// Example 1: Basic ordering
console.log('sync 1');
setTimeout(() => console.log('macrotask'), 0);
Promise.resolve().then(() => console.log('microtask'));
console.log('sync 2');
// Output: sync 1, sync 2, microtask, macrotask

// Example 2: Microtask starvation
// If microtasks keep adding more microtasks, macrotasks never run
function flood() {
  Promise.resolve().then(flood); // infinite microtask loop
}
flood();
setTimeout(() => console.log('never runs'), 0); // starved

// Example 3: Multiple microtasks all run before next macrotask
setTimeout(() => console.log('setTimeout'), 0);

Promise.resolve()
  .then(() => { console.log('then 1'); return Promise.resolve(); })
  .then(() => console.log('then 2'))
  .then(() => console.log('then 3'));

// Output: then 1, then 2, then 3, setTimeout
```

**Resources:** [javascript.info — Macrotasks and Microtasks](https://javascript.info/event-loop#macrotasks-and-microtasks)

---

## Promises — then catch async-await
🟡 Medium

> [!tip] Interview hint
> Show you understand Promises at the conceptual level (state machine), not just the syntax. Then demonstrate that async/await is syntactic sugar over Promises.

### Promise Basics — State Machine

A Promise has three states:
- **Pending** — initial state, neither fulfilled nor rejected
- **Fulfilled** — operation completed successfully, value available
- **Rejected** — operation failed, reason available

```javascript
// Creating a Promise
const promise = new Promise((resolve, reject) => {
  // async operation
  setTimeout(() => {
    if (Math.random() > 0.5) {
      resolve('success value');  // transitions to fulfilled
    } else {
      reject(new Error('failed')); // transitions to rejected
    }
  }, 1000);
});
```

### .then() / .catch() / .finally()

```javascript
fetchUser(id)
  .then(user => {
    console.log(user);
    return fetchUserPosts(user.id);  // return a new promise — chaining
  })
  .then(posts => console.log(posts))
  .catch(err => console.error('Error:', err))  // catches any error in the chain
  .finally(() => console.log('always runs, regardless of success/failure'));
```

### Promise Chaining

```javascript
// Each .then() returns a NEW Promise
// Return values become the input to the next .then()
Promise.resolve(1)
  .then(n => n + 1)    // returns 2
  .then(n => n * 3)    // returns 6
  .then(n => console.log(n)); // logs 6
```

### async/await — Syntactic Sugar

```javascript
// These are equivalent:

// Promise chain
function getUser(id) {
  return fetch(`/api/users/${id}`)
    .then(res => {
      if (!res.ok) throw new Error('HTTP error');
      return res.json();
    })
    .then(user => user)
    .catch(err => { throw err; });
}

// async/await
async function getUser(id) {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error('HTTP error');
  const user = await res.json();
  return user; // async function always returns a Promise
}
```

> [!important]
> `async` functions **always return a Promise**, even if you return a plain value. `await` pauses execution of the current async function (not the entire thread) and resumes when the awaited Promise settles.

### Sequential vs Parallel Execution

```javascript
// ❌ Sequential — total time = sum of all durations
async function sequential() {
  const user = await fetchUser(1);       // 200ms
  const posts = await fetchPosts(1);     // 150ms
  const comments = await fetchComments(1); // 100ms
  // Total: 450ms
}

// ✅ Parallel — total time = slowest duration
async function parallel() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(1),       // \
    fetchPosts(1),      //  all 3 start simultaneously
    fetchComments(1),   // /
  ]);
  // Total: ~200ms (slowest)
}
```

**Resources:** [javascript.info — Promise Basics](https://javascript.info/promise-basics)

---

## Promise.all, Promise.race, Promise.any
🟡 Medium

> [!tip] Interview hint
> Know the failure behavior of each: all() fails fast on first rejection, race() settles on first settlement, any() fails only when ALL reject.

### Promise.all()

Resolves when **all** promises resolve. Rejects immediately if **any** rejects.

```javascript
const results = await Promise.all([
  fetchUser(1),
  fetchPosts(1),
  fetchSettings(),
]);
// [user, posts, settings] — all three

// ⚠️ One failure rejects the entire .all()
try {
  const results = await Promise.all([
    Promise.resolve('ok'),
    Promise.reject(new Error('failed')),  // this causes .all() to reject
    Promise.resolve('ok too'),
  ]);
} catch (err) {
  console.error(err.message); // 'failed'
  // Note: 'ok too' resolves but its value is lost
}
```

### Promise.allSettled()

Waits for **all** promises to settle (resolve OR reject). Never rejects.

```javascript
const results = await Promise.allSettled([
  Promise.resolve('success'),
  Promise.reject(new Error('failure')),
  Promise.resolve('another success'),
]);

results.forEach(result => {
  if (result.status === 'fulfilled') {
    console.log('Value:', result.value);
  } else {
    console.log('Reason:', result.reason.message);
  }
});
// Value: success
// Reason: failure
// Value: another success
```

### Promise.race()

Settles (resolves OR rejects) as soon as **the first** promise settles.

```javascript
// Timeout pattern
function fetchWithTimeout(url, timeoutMs) {
  return Promise.race([
    fetch(url),
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error('Timeout')), timeoutMs)
    ),
  ]);
}

const data = await fetchWithTimeout('/api/data', 5000);
```

### Promise.any()

Resolves as soon as **any** promise resolves. Rejects only if **ALL** reject (with `AggregateError`).

```javascript
// Fastest server wins
const fastest = await Promise.any([
  fetch('https://server1.com/api'),
  fetch('https://server2.com/api'),
  fetch('https://server3.com/api'),
]);
// Returns response from whichever server responds first

// Handles individual failures gracefully
try {
  const result = await Promise.any([
    Promise.reject(new Error('err1')),
    Promise.reject(new Error('err2')),
  ]);
} catch (err) {
  // err is AggregateError
  console.log(err.errors); // [Error: err1, Error: err2]
}
```

### Summary Table

| Method | Resolves when | Rejects when |
|---|---|---|
| `Promise.all()` | ALL resolve | ANY rejects (fast fail) |
| `Promise.allSettled()` | ALL settle (never rejects) | Never |
| `Promise.race()` | FIRST settles | FIRST rejects |
| `Promise.any()` | FIRST resolves | ALL reject |

---

## Error Handling with Promises
🟡 Medium

> [!tip] Interview hint
> Three key behaviors: errors propagate down the chain until caught, .catch() can recover by returning a value, unhandled rejections crash the process (Node.js) or trigger warnings.

### Error Propagation

```javascript
// Errors skip .then() handlers until reaching .catch()
Promise.resolve()
  .then(() => { throw new Error('Something broke'); })
  .then(() => console.log('SKIPPED'))   // not called
  .then(() => console.log('SKIPPED'))   // not called
  .catch(err => console.log('Caught:', err.message)); // Caught: Something broke
```

### Recovering in .catch()

```javascript
// .catch() can return a value to recover and continue the chain
fetch('/api/data')
  .catch(networkErr => {
    console.warn('Network failed, using cache');
    return getCachedData(); // recover with cached data
  })
  .then(data => render(data)); // this runs with cached data

// Re-throw to propagate
fetch('/api/data')
  .catch(err => {
    if (err instanceof NetworkError) return retryFetch();
    throw err; // unknown error — re-throw
  })
  .catch(err => console.error('Unrecoverable:', err));
```

### Async/Await Error Handling

```javascript
// try/catch maps to .then()/.catch()
async function loadData() {
  try {
    const res = await fetch('/api/data');
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    // handles both fetch errors and HTTP errors
    console.error('Failed to load:', err.message);
    throw err; // re-throw if you want callers to handle it too
  }
}

// Parallel with individual error handling
async function loadAllSafely() {
  const [users, posts] = await Promise.all([
    fetchUsers().catch(e => { console.warn('Users failed'); return []; }),
    fetchPosts().catch(e => { console.warn('Posts failed'); return []; }),
  ]);
  return { users, posts }; // partial results even if one fails
}
```

### Unhandled Rejections

```javascript
// In Node.js — unhandled rejections terminate the process (since Node 15)
async function run() {
  throw new Error('unhandled!');
}
run(); // ← no .catch() or try/catch → process crash

// Guard with global handler
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled rejection:', reason);
  process.exit(1);
});
```

**Resources:** [javascript.info — Promise Error Handling](https://javascript.info/promise-error-handling)

---

## Callback Hell
🟢 Easy

> [!tip] Interview hint
> Explain the problem visually (nested pyramid), then present the evolution: callbacks → Promises → async/await. Also mention named functions as an intermediate fix.

### The Problem — "Pyramid of Doom"

```javascript
// ❌ Callback hell — deeply nested, hard to read, error handling nightmare
getUser(userId, function(err, user) {
  if (err) return handleError(err);
  getPosts(user.id, function(err, posts) {
    if (err) return handleError(err);
    getComments(posts[0].id, function(err, comments) {
      if (err) return handleError(err);
        getLikes(comments[0].id, function(err, likes) {
          if (err) return handleError(err);
          console.log('Finally got likes:', likes);
          // ... and it keeps going
        });
    });
  });
});
```

Problems with callbacks:
1. **Readability** — logic flows right and down, not top-to-bottom
2. **Error handling** — must manually handle errors at every level
3. **Inversion of control** — you hand your callback to a 3rd party library; you trust it calls your callback once, correctly
4. **Debugging** — stack traces are hard to follow across async callbacks

### Fix 1 — Named Functions (minimal refactor)

```javascript
function handleLikes(err, likes) {
  if (err) return handleError(err);
  console.log('Likes:', likes);
}

function handleComments(err, comments) {
  if (err) return handleError(err);
  getLikes(comments[0].id, handleLikes);
}

function handlePosts(err, posts) {
  if (err) return handleError(err);
  getComments(posts[0].id, handleComments);
}

getUser(userId, function(err, user) {
  if (err) return handleError(err);
  getPosts(user.id, handlePosts);
});
```

### Fix 2 — Promises

```javascript
getUser(userId)
  .then(user => getPosts(user.id))
  .then(posts => getComments(posts[0].id))
  .then(comments => getLikes(comments[0].id))
  .then(likes => console.log('Likes:', likes))
  .catch(handleError); // single error handler!
```

### Fix 3 — async/await (modern standard)

```javascript
async function getLikesForUser(userId) {
  try {
    const user = await getUser(userId);
    const posts = await getPosts(user.id);
    const comments = await getComments(posts[0].id);
    const likes = await getLikes(comments[0].id);
    console.log('Likes:', likes);
    return likes;
  } catch (err) {
    handleError(err);
  }
}
```

> [!note]
> **Evolution of async JavaScript:**
> Callbacks (1990s-2010s) → Promises/A+ spec (2012) → `Promise` in ES6 (2015) → `async/await` in ES2017 → `Promise.allSettled/any` in ES2020

---

## Resources

### Official Docs
- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Node.js — Event Loop, Timers and nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

### Event Loop
- [Builder.io — Visual Guide to Node.js Event Loop](https://www.builder.io/blog/visual-guide-to-nodejs-event-loop)
- [Lydia Hallie — JavaScript Visualized: Event Loop](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif)
- [javascript.info — Event Loop: Macrotasks and Microtasks](https://javascript.info/event-loop#macrotasks-and-microtasks)

### Modules
- [LogRocket — ES Modules in Node](https://blog.logrocket.com/es-modules-in-node-today/)

### Error Handling & Promises
- [javascript.info — Promise Error Handling](https://javascript.info/promise-error-handling)
- [javascript.info — Custom Errors](https://javascript.info/custom-errors)
- [javascript.info — Promise Basics](https://javascript.info/promise-basics)

### Node.js Architecture
- [freeCodeCamp — Node.js Event-Driven Architecture](https://www.freecodecamp.org/news/understanding-node-js-event-driven-architecture-223292fcbc2d/)
- [LevelUp — Concurrency and Parallelism in Node.js](https://levelup.gitconnected.com/concurrency-and-parallelism-in-nodejs-techniques-and-considerations-dde2ecf28bcb)
- [GeeksforGeeks — libuv in Node.js](https://www.geeksforgeeks.org/node-js/libuv-in-node-js/)

### File System & Streams
- [DigitalOcean — Node.js fs Module](https://www.digitalocean.com/community/tutorials/how-to-work-with-files-using-the-fs-module-in-node-js)
- [DigitalOcean — Streams in Node.js](https://www.digitalocean.com/community/tutorials/how-to-work-with-files-using-streams-in-node-js)
- [DigitalOcean — Buffers in Node.js](https://www.digitalocean.com/community/tutorials/using-buffers-in-node-js)

### Scaling & Production
- [DigitalOcean — Worker Threads](https://www.digitalocean.com/community/tutorials/how-to-use-multithreading-in-node-js)
- [DigitalOcean — Child Processes](https://www.digitalocean.com/community/tutorials/how-to-launch-child-processes-in-node-js)
- [DigitalOcean — Clustering](https://www.digitalocean.com/community/tutorials/how-to-scale-node-js-applications-with-clustering)
- [BetterStack — PM2 Guide](https://betterstack.com/community/guides/scaling-nodejs/pm2-guide/)
- [BetterStack — Node.js Debugging](https://betterstack.com/community/guides/scaling-nodejs/nodejs-debugging/)

### Best Practices
- [goldbergyoni/nodebestpractices](https://github.com/goldbergyoni/nodebestpractices)
- [BetterProgramming — How to Choose npm Package](https://betterprogramming.pub/how-to-choose-the-right-npm-package-for-your-project-c3d1cc25285e)
- [BetterStack — Winston & Morgan Logging](https://betterstack.com/community/guides/logging/how-to-install-setup-and-use-winston-and-morgan-to-log-node-js-applications/)

### Package Managers
- [pnpm Documentation](https://pnpm.io/)
- [Why pnpm is faster](https://pnpm.io/motivation)

---

## Package Managers — npm vs pnpm vs yarn
🟢 Easy

**The question:** What's the difference between npm, pnpm, and yarn? Which would you choose and why?

### The problem they all solve

All three download packages from the npm registry (npmjs.com) and put them in your project. The difference is **how** they do it.

### npm — the default

Ships with Node.js. Every project gets its own full copy of every package in `node_modules`.

```
project-a/node_modules/express  ← full copy
project-b/node_modules/express  ← another full copy
project-c/node_modules/express  ← yet another copy
```

**Cons:** slow installs, wastes disk space, `node_modules` folders get huge.

### yarn — Facebook's fix (2016)

Created when npm was slow and unreliable. Key innovations at the time:
- `yarn.lock` for reproducible installs
- Parallel package downloads

Today npm has caught up on most of these. Yarn v2/v3 (Berry) introduced Plug'n'Play — a radical departure that removed `node_modules` entirely, but caused compatibility issues with many tools.

**Status:** losing relevance. npm and pnpm have surpassed it.

### pnpm — the modern choice

Solves npm's core problem: duplication.

**How it works:** all packages live in a single global content-addressable store (`~/.pnpm-store`). Each project's `node_modules` contains **symlinks** pointing to that store — not actual files.

```
~/.pnpm-store/
  express@4.18.2/   ← one copy on the entire machine

project-a/node_modules/express → symlink → ~/.pnpm-store/express@4.18.2
project-b/node_modules/express → symlink → ~/.pnpm-store/express@4.18.2
```

**Pros:**
- Much faster installs (package already in store = instant)
- Saves significant disk space across many projects
- Strict `node_modules` — can't accidentally use a package not in your `package.json`

**Cons:**
- Rare compatibility issues with very old tools that don't follow symlinks (uncommon in 2024+)

### Comparison

| | npm | yarn | pnpm |
|---|---|---|---|
| Speed | slowest | faster | fastest |
| Disk usage | high (copies) | high (copies) | low (symlinks) |
| Strictness | loose | loose | strict |
| Bundled with Node.js | yes | no | no |
| Monorepo support | workspaces | workspaces | workspaces (best) |
| Trend | stable | declining | growing fast |

### Which to choose

- **New project, single service:** any of the three works. pnpm is a good default.
- **Monorepo / multiple services:** pnpm — its workspace support and disk efficiency shine here.
- **Legacy project:** stick with whatever it already uses unless there's a reason to migrate.

> [!tip] Interview answer
> "I default to pnpm on new projects. It's faster, saves disk space, and its strict node_modules structure catches dependency issues early. For monorepos with multiple services it's especially valuable since all services share a single package store."
