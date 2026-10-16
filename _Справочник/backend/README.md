> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Старт]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Backend Interview Prep — Index

> [!important]
> This is your central navigation hub for all interview prep material. Use the study plan below to prioritize what to review first based on interview timeline.

---

## Files in This Section

| File | Topics | Questions Covered |
|------|--------|-------------------|
| [[javascript]] | Core JavaScript | 32 topics |
| [[typescript]] | TypeScript | 17 topics |
| [[nodejs]] | Node.js + Async JS | 30 topics |
| [[nestjs]] | NestJS | 17 topics |
| [[sql]] | SQL + PostgreSQL | 30 topics |
| [[mongodb]] | MongoDB (NoSQL / Document DB) | 12 topics |
| [[rest-api]] | REST API + Web Protocols | 17 topics |
| [[architecture]] | System Design + Patterns | 29 topics |
| [[rabbitmq]] | RabbitMQ (Message Broker) | 15 topics |
| [[redis]] | Redis (In-Memory Store / Cache) | 16 topics |
| [[git]] | Git Workflows | 10 topics |
| [[functional-programming]] | FP Concepts | 8 topics |
| [[cicd]] | CI/CD + Docker + K8s + Quality | 11 topics |
| [[security]] | Security + Auth | 14 topics |
| [[testing]] | Testing Strategies | 11 topics |

**Total:** 269 interview topics covered

---

## Priority Breakdown

### 🔴 High Priority — Know These Cold

These appear most frequently and are expected at mid/senior level. If you're short on time, start here.

**REST API & Web Protocols**
- [ ] REST vs GraphQL vs gRPC
- [ ] Idempotency
- [ ] HTTP/1.1 vs HTTP/2 vs HTTP/3
- [ ] HTTPS and TLS Handshake
- [ ] Caching Headers (Cache-Control, ETag)
- [ ] CORS Preflight Request Flow

**Architecture**
- [ ] Microservices vs Monolith
- [ ] SOLID Principles (all 5 with examples)
- [ ] DDD — aggregates, entities, value objects
- [ ] Message Queues — RabbitMQ vs Kafka
- [ ] Circuit Breaker Pattern
- [ ] Dependency Injection
- [ ] Design Patterns (Factory, Singleton, Observer, Strategy, Decorator, Adapter)
- [ ] CAP Theorem

**Git**
- [ ] git merge vs git rebase
- [ ] git reset vs git revert vs git checkout
- [ ] Git Branching Strategies (GitFlow vs GitHub Flow vs Trunk-based)

**Functional Programming**
- [ ] Pure Functions
- [ ] Immutability
- [ ] Higher-Order Functions (map, filter, reduce)
- [ ] Function Composition

**CI/CD**
- [ ] CI vs CD (Continuous Integration vs Delivery vs Deployment)
- [ ] Blue-Green and Canary Deployments
- [ ] Docker (containers vs VMs, multi-stage builds)
- [ ] Monitoring — Metrics, Logs, Traces + SLI/SLO/SLA

---

### 🟡 Medium Priority — Good to Have

Expect these at senior roles or as follow-up questions.

**REST API & Web Protocols**
- [ ] REST Principles (statelessness, HATEOAS)
- [ ] REST API Versioning Strategies
- [ ] API Design Best Practices (pagination, filtering)
- [ ] WebSockets vs SSE vs Long Polling
- [ ] TCP vs UDP
- [ ] CDN
- [ ] Load Balancing Strategies
- [ ] Cookies vs Session vs localStorage

**Architecture**
- [ ] CQRS
- [ ] Event Sourcing
- [ ] Hexagonal Architecture
- [ ] API Gateway Pattern
- [ ] Database Per Service Pattern

**Git**
- [ ] git cherry-pick
- [ ] Resolving Merge Conflicts
- [ ] Interactive Rebase
- [ ] git stash
- [ ] git bisect
- [ ] Pre-commit Hooks

**Functional Programming**
- [ ] Currying vs Partial Application
- [ ] Monads
- [ ] Side Effects Management
- [ ] Referential Transparency

**CI/CD**
- [ ] GitHub Actions / GitLab CI config
- [ ] Docker Compose
- [ ] Kubernetes Basics (pods, services, deployments, ingress)
- [ ] Environment Variables Management
- [ ] Code Review Best Practices

---

### 🟢 Easy / Baseline — Warm Up

Quick wins. If you don't know these, fix it first.

**REST API & Web Protocols**
- [ ] HTTP Methods and semantics
- [ ] HTTP Status Codes
- [ ] DNS Resolution Process

**Architecture**
- [ ] Repository Pattern

**Git**
- [ ] git stash
- [ ] Conventional Commits

**CI/CD**
- [ ] Linting and Formatting (ESLint + Prettier)
- [ ] Semantic Versioning

---

## Suggested Study Plan

### 7-Day Intensive Plan

| Day | Focus | Files |
|-----|-------|-------|
| Day 1 | REST API + HTTP fundamentals | `rest-api.md` |
| Day 2 | Web Protocols (HTTP versions, TLS, CORS, Caching) | `rest-api.md` |
| Day 3 | Architecture: Microservices, SOLID, DDD, CQRS | `architecture.md` |
| Day 4 | Architecture: Patterns, CAP theorem, Kafka vs RabbitMQ | `architecture.md` |
| Day 5 | Git + Functional Programming | `git.md` + `functional-programming.md` |
| Day 6 | CI/CD, Docker, Kubernetes, Monitoring | `cicd.md` |
| Day 7 | Review all 🔴 High Priority topics. Mock Q&A with yourself. | All files |

---

### 3-Day Crash Plan

| Day | Focus |
|-----|-------|
| Day 1 | All 🔴 High Priority topics from `rest-api.md` + `architecture.md` |
| Day 2 | All 🔴 High Priority topics from `git.md` + `functional-programming.md` + `cicd.md` |
| Day 3 | Review 🔴 topics. Read through 🟡 topics in areas the company focuses on. |

---

### 1-Day Emergency Plan

Focus exclusively on 🔴 High Priority items. Skim 🟡 items in the domain the company operates in (fintech, infra-heavy, etc.).

Top 10 to know absolutely:
1. REST vs GraphQL vs gRPC
2. SOLID Principles
3. Microservices vs Monolith
4. git merge vs rebase
5. CAP Theorem
6. Circuit Breaker
7. CI vs CD
8. Pure Functions + Immutability
9. HTTP/2 vs HTTP/3
10. CORS + TLS Handshake

---

## Quick Reference Checklist

### REST & Protocols
- [ ] Can explain statelessness and why it enables horizontal scaling
- [ ] Can name all HTTP methods + which are idempotent
- [ ] Know the key status codes in each 2xx/3xx/4xx/5xx group
- [ ] Can explain the CORS preflight flow step by step
- [ ] Can explain what happens during a TLS handshake
- [ ] Know the difference between HTTP/2 multiplexing and HTTP/3 QUIC
- [ ] Can explain `Cache-Control: no-cache` vs `no-store`

### Architecture
- [ ] Can argue for/against microservices with concrete trade-offs
- [ ] Can give an example of each SOLID principle in TypeScript
- [ ] Know the difference between Entity and Value Object in DDD
- [ ] Can describe what a Circuit Breaker does in 3 states
- [ ] Know when to use Kafka vs RabbitMQ
- [ ] Can explain CAP theorem and why CA is not a real choice in distributed systems
- [ ] Can describe 3+ design patterns with examples

### Git
- [ ] Can explain what rebase does to commit history
- [ ] Know the golden rule: never rebase public branches
- [ ] Can explain `--soft` vs `--mixed` vs `--hard` for git reset
- [ ] Know when to use cherry-pick and its limitations

### Functional Programming
- [ ] Can define a pure function and give counterexamples
- [ ] Can explain why immutability helps with React's change detection
- [ ] Can implement map using reduce
- [ ] Can implement pipe/compose

### CI/CD
- [ ] Know the difference between Continuous Delivery and Continuous Deployment
- [ ] Can explain Docker multi-stage builds and why they matter
- [ ] Can describe blue-green vs canary deployment trade-offs
- [ ] Know the three pillars of observability: metrics, logs, traces
- [ ] Know the difference between SLI, SLO, and SLA

---

> [!tip]
> **Interview delivery tip:** For every topic, practice the "3-sentence answer" first. If they want more, they'll ask. Don't dump everything you know unprompted — answer the question, then pause and let them steer.

> [!tip]
> **For system design rounds:** Always start with clarifying questions (scale, constraints, consistency requirements). Then: high-level architecture → data model → API → deep dive on one component. Don't jump to solutions before understanding the problem.
