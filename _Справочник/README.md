> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Старт]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# 🧠 Knowledge Base

Personal engineering knowledge base — interview prep, architecture patterns, algorithms, and deep dives into the tools I work with daily. Built in [Obsidian](https://obsidian.md), maintained as a git repo.

---

## 📁 Structure

### 🖥️ Backend
> Interview prep + deep dives into backend engineering topics

| File | Topics |
|------|--------|
| `architecture.md` | Microservices, gRPC, Saga, CQRS, Outbox, Event Sourcing, Circuit Breaker, Idempotency, Ledger, Strangler Fig, Rate limiting, CRDT/OT |
| `rabbitmq.md` | Message model, exchanges, acks, confirms, DLX, quorum queues, vs Kafka |
| `redis.md` | Data types, persistence, eviction, caching patterns, replication, cluster, locks |
| `nodejs.md` | Event loop, streams, clusters, performance |
| `nestjs.md` | Modules, DI, guards, interceptors, microservices |
| `javascript.md` | Core JS, closures, prototypes, async, money/decimals, Map lookups |
| `typescript.md` | Type system, generics, decorators, utility types, branded types, runtime validation |
| `sql.md` | Queries, indexes, transactions, normalization |
| `mongodb.md` | Document model, embed vs reference, indexes, aggregation, replica sets, sharding |
| `rest-api.md` | REST principles, status codes, versioning |
| `security.md` | Auth, JWT, OAuth2, OWASP |
| `testing.md` | Unit, integration, e2e, TDD |
| `git.md` | Branching strategies, rebase, cherry-pick |
| `functional-programming.md` | Pure functions, immutability, composition |
| `cicd.md` | Pipelines, Docker, GitHub Actions |

---

### 🎨 Frontend
> Interview prep across the full frontend stack

| File | Topics |
|------|--------|
| `interview-html-css.md` | Semantic HTML, CSS box model, flexbox, grid, SCSS — 21 questions |
| `interview-javascript.md` | Core JS + async JS — 36 questions |
| `interview-react.md` | React hooks, reconciliation, Redux — 30 questions |
| `interview-vue.md` | Reactivity, Composition API, Pinia — 11 questions |
| `interview-nextjs.md` | CSR/SSR/SSG, App Router, optimization — 9 questions |
| `interview-typescript.md` | Type system, generics, mapped types — 11 questions |
| `interview-browser-web.md` | Browser internals, storage, events, security — 19 questions |
| `interview-web-protocols.md` | HTTP, REST, GraphQL, WebSockets, JWT — 12 questions |
| `interview-architecture.md` | Microfrontends, SOLID, design patterns, algorithms — 17 questions |
| `interview-testing-quality.md` | Testing pyramid, code quality, Git workflows — 19 questions |
| `interview-general.md` | Security, Agile, DB awareness — 6 questions |
| `Browser Rendering.md` | DOM, CSSOM, render tree, paint, CRP, FCP |
| `Browser Request Lifecycle/` | Step-by-step: URL → DNS → TCP → HTTP → render |
| `Caching/` | HTTP cache, service workers, caching strategies |
| `JavaScript Runtime/` | Event loop, microtasks, rendering pipeline |

---

### 🧩 DSA
> Algorithms and data structures for coding interviews

| File | Topics |
|------|--------|
| `algorithms.md` | Sorting, searching, recursion, Big O |
| `data-structures.md` | Arrays, linked lists, trees, graphs, heaps |
| `strings-arrays.md` | Sliding window, two pointers, prefix sums, run-length encoding, data-driven FizzBuzz |
| `sql-and-system-design.md` | SQL queries, system design patterns |
| `async-javascript.md` | Promise chains, async/await patterns, concurrency limiter, in-flight dedup, async constructor, retry |
| `real-interview.md` | Actual interview problems with solutions |

---

### 🧠 CS Core
> The fundamentals underneath the stack — how the machine, OS, network, and your code actually work

| File | Topics |
|------|--------|
| `computer-architecture.md` | CPU, memory hierarchy, caches, stack vs heap, cache locality |
| `operating-systems.md` | Processes/threads, scheduling, virtual memory, syscalls, deadlocks |
| `concurrency-parallelism.md` | Race conditions, locks, atomicity, concurrency models |
| `networking.md` | OSI/TCP-IP, IP/ports, TCP vs UDP, handshake, NAT |
| `data-representation.md` | Binary, two's complement, IEEE 754, Unicode/UTF-8, endianness |
| `how-code-runs.md` | Compiled vs interpreted, JIT, bytecode, garbage collection |
| `theory-of-computation.md` | Automata, Turing machines, halting problem, P vs NP |
| `distributed-systems.md` | Consistency, replication, partitioning, consensus, quorums |

---

### 🏗️ System Design
> Assembling the building blocks to hit a scale target — the toolbox + a worked example

| File | Topics |
|------|--------|
| `System Design Fundamentals.md` | Estimation, scaling, load balancing, caching, DB sharding, CDN, queues, rate limiting + URL shortener |

---

### ☁️ DevOps
> Cloud infrastructure and deployment

| File | Topics |
|------|--------|
| `AWS/AWS Deployment Basics.md` | EC2, S3, ECS, deployment strategies |
| `AWS/AWS IAM and STS.md` | Roles, policies, temporary credentials |
| `AWS/AWS Cognito Authentication.md` | User pools, identity pools, JWT flow |
| `AWS/AWS CDK Guide.md` | Infrastructure as code with CDK |
| `AWS/AWS Interview Cheatsheet.md` | Quick reference for AWS interviews |
| `AWS/EC2 for Interviews.md` | EC2 types, storage, networking |

---

### ⛓️ Web3
> Blockchain for full-stack devs — from "what is a block" to wiring a wallet into React

| File | Topics |
|------|--------|
| `blockchain-fundamentals.md` | Blocks, hashing, consensus, PoW vs PoS, keys/signatures, Merkle trees |
| `ethereum-and-evm.md` | EOA vs contract accounts, transactions, gas, the EVM, RPC nodes |
| `smart-contracts-and-solidity.md` | Solidity, storage/memory, ERC-20/721/1155, events, security |
| `layer2-and-rollups.md` | Optimistic vs ZK rollups, Optimism/OP Stack, fault proofs, bridges, blobs |
| `web3-frontend-integration.md` | Wallets (EIP-1193), viem, wagmi, read vs write, signing, indexing |
| `backend-integration-nodejs.md` | viem in Node, event indexing, reorgs, relayers, key management, SIWE auth |
| `account-abstraction.md` | ERC-4337 (bundlers, paymasters), EIP-7702 smart accounts |
| `interview-web3.md` | 17 Q&A with answer templates (fundamentals → integration) |

---

## 🔧 Stack

- **Obsidian** — primary editor with graph view, backlinks, and Excalidraw diagrams
- **Git** — version controlled, pushed to GitHub
- **Plugins** — Excalidraw (diagrams), Icon Folder (file icons), Editing Toolbar
