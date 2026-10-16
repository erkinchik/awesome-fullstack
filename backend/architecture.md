# Software Architecture — Interview Prep

> [!important]
> This file covers 17 architecture topics spanning system design, patterns, and distributed systems. These are the most weighted topics at senior backend interviews.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Microservices vs Monolith]] | 🔴 High priority |
| 2 | [[#SOLID Principles]] | 🔴 High priority |
| 3 | [[#Domain-Driven Design (DDD)]] | 🔴 High priority |
| 4 | [[#CQRS]] | 🟡 Medium |
| 5 | [[#Event Sourcing]] | 🟡 Medium |
| 6 | [[#Hexagonal Architecture]] | 🟡 Medium |
| 7 | [[#Message Queues — RabbitMQ vs Kafka]] | 🔴 High priority |
| 8 | [[#Outbox Pattern]] | 🔴 High priority |
| 9 | [[#API Gateway Pattern]] | 🟡 Medium |
| 10 | [[#Circuit Breaker Pattern]] | 🔴 High priority |
| 11 | [[#Repository Pattern]] | 🟢 Easy |
| 12 | [[#Dependency Injection]] | 🔴 High priority |
| 13 | [[#Design Patterns]] | 🔴 High priority |
| 14 | [[#gRPC]] | 🔴 High priority |
| 15 | [[#CAP Theorem]] | 🔴 High priority |
| 16 | [[#Database Per Service Pattern]] | 🟡 Medium |
| 17 | [[#Saga Pattern]] | 🔴 High priority |

---

## Microservices vs Monolith
🔴 High priority

> [!example] Code example
> [feat: user-service and order-service communicating via HTTP](https://github.com/tikhomirowww/microservices-course/commit/d00dfeb)

**The question:** When would you choose microservices over a monolith?

**Monolith:**
A single deployable unit where all components share the same process and database.

Pros:
- Simple development, testing, and deployment in early stages
- No network latency between components
- Atomic transactions across the whole system
- Easy to refactor across boundaries

Cons:
- Scales as a whole — you can't scale one hot component independently
- Long build/deploy cycles as it grows
- Technology lock-in
- One bug can bring down everything
- Team coupling — large teams step on each other

**Microservices:**
An architecture where the system is decomposed into small, independently deployable services, each owning its domain and data.

Pros:
- Independent scaling per service
- Independent deployments and tech stacks
- Fault isolation
- Smaller codebases, focused teams

Cons:
- Distributed systems complexity: network failures, latency, partial failures
- No easy cross-service transactions (eventual consistency)
- Operational overhead: service discovery, observability, deployment orchestration
- Data consistency challenges
- Testing is harder (contract tests, integration tests across services)

**Decision framework:**
- Start with a monolith. Split when you have clear bounded contexts, team scaling pain, or specific scaling needs.
- Rule of thumb: you need a team of ~6+ engineers working on a given service boundary before microservices pay off.
- "Majestic monolith" or "modular monolith" is a valid middle ground.

> [!tip]
> The answer interviewers want: "It depends on team size, domain complexity, and operational maturity. I'd default to a well-structured modular monolith and extract services when there's clear evidence of need — not speculatively."

---

## SOLID Principles
🔴 High priority

**The question:** Explain the SOLID principles with examples.

### S — Single Responsibility Principle
A class/module should have one reason to change.

```typescript
// Bad: UserService does too much
class UserService {
  createUser(data: UserDTO) { /* ... */ }
  sendWelcomeEmail(user: User) { /* ... */ }   // email concern
  generatePDFReport(user: User) { /* ... */ }  // report concern
}

// Good: separated responsibilities
class UserService {
  createUser(data: UserDTO) { /* ... */ }
}
class EmailService {
  sendWelcomeEmail(user: User) { /* ... */ }
}
class ReportService {
  generatePDFReport(user: User) { /* ... */ }
}
```

### O — Open/Closed Principle
Open for extension, closed for modification. Add new behavior by extending, not changing existing code.

```typescript
// Bad: adding a new payment method requires modifying processPayment
function processPayment(type: string, amount: number) {
  if (type === 'stripe') { /* ... */ }
  else if (type === 'paypal') { /* ... */ }
}

// Good: extend via interface
interface PaymentProvider {
  charge(amount: number): Promise<void>;
}
class StripeProvider implements PaymentProvider { /* ... */ }
class PaypalProvider implements PaymentProvider { /* ... */ }

function processPayment(provider: PaymentProvider, amount: number) {
  return provider.charge(amount);
}
```

### L — Liskov Substitution Principle
Subtypes must be substitutable for their base types without altering program correctness.

```typescript
// Violation: Square breaks the Rectangle contract
class Rectangle {
  setWidth(w: number) { this.width = w; }
  setHeight(h: number) { this.height = h; }
}
class Square extends Rectangle {
  setWidth(w: number) { this.width = w; this.height = w; }  // Breaks LSP
}

// Solution: don't force inheritance where the "is-a" relationship breaks
```

### I — Interface Segregation Principle
Clients should not be forced to depend on interfaces they don't use.

```typescript
// Bad: one bloated interface
interface Worker {
  work(): void;
  eat(): void;    // robots don't eat
  sleep(): void;  // robots don't sleep
}

// Good: split into focused interfaces
interface Workable { work(): void; }
interface Feedable { eat(): void; sleep(): void; }

class Human implements Workable, Feedable { /* ... */ }
class Robot implements Workable { /* ... */ }
```

### D — Dependency Inversion Principle
High-level modules should not depend on low-level modules. Both should depend on abstractions.

```typescript
// Bad: high-level service hardcodes low-level implementation
class OrderService {
  private db = new PostgresDatabase();  // concrete dependency
  saveOrder(order: Order) { this.db.save(order); }
}

// Good: depend on abstraction
interface Database {
  save(entity: any): Promise<void>;
}
class OrderService {
  constructor(private db: Database) {}  // injected, depends on interface
  saveOrder(order: Order) { return this.db.save(order); }
}
```

> [!tip]
> Have a one-liner for each letter. The most important ones in practice: SRP, OCP, and DIP (the D in SOLID is the foundation of Dependency Injection).

---

## Domain-Driven Design (DDD)
🔴 High priority

**The question:** Explain DDD concepts: aggregates, entities, value objects, repositories.

DDD is an approach to building complex software by modeling the core business domain explicitly in code.

**Strategic DDD:**
- **Bounded Context** — Explicit boundary within which a domain model is defined and consistent. Different contexts can have different models of the same concept (e.g., "User" in Auth context vs "Customer" in Orders context).
- **Ubiquitous Language** — Shared vocabulary between developers and domain experts, used consistently in code and conversation.

**Tactical DDD (building blocks):**

**Entity** — An object defined by its identity (ID), not its attributes. Two entities with the same ID are the same thing, even if their other properties differ.
```typescript
class User {
  constructor(public readonly id: UserId, public name: string) {}
}
```

**Value Object** — An object defined entirely by its attributes. No identity. Immutable.
```typescript
class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string,
  ) {}
  equals(other: Money): boolean {
    return this.amount === other.amount && this.currency === other.currency;
  }
}
```

**Aggregate** — A cluster of domain objects (entities + value objects) treated as a single unit for data changes. Has one **Aggregate Root** — the only entry point for external access and consistency enforcement.
```typescript
class Order {  // Aggregate Root
  private items: OrderItem[] = [];  // owned entity
  addItem(productId: ProductId, qty: number) {
    if (this.status !== 'draft') throw new Error('Cannot modify confirmed order');
    this.items.push(new OrderItem(productId, qty));
  }
}
// External code ONLY accesses Order, never OrderItem directly
```

**Repository** — An abstraction that provides collection-like access to aggregates, hiding persistence details.
```typescript
interface OrderRepository {
  findById(id: OrderId): Promise<Order | null>;
  save(order: Order): Promise<void>;
}
```

**Domain Service** — Logic that doesn't naturally belong to any entity or value object (e.g., a transfer between two accounts involves two Account aggregates).

**Domain Event** — A record of something meaningful that happened in the domain: `OrderPlaced`, `PaymentFailed`.

> [!important]
> The core insight of DDD: the most important thing is the domain model. The code should speak the language of the business, not of the database.

---

## CQRS
🟡 Medium

> [!example] Code example
> [feat: CQRS with order-summary read model](https://github.com/tikhomirowww/microservices-course/commit/4c1d3f02)

**The question:** What is CQRS and when would you use it?

**CQRS (Command Query Responsibility Segregation)** separates the model for reading (queries) from the model for writing (commands).

**Commands** — change state, return nothing (or just an acknowledgment): `CreateOrder`, `CancelOrder`
**Queries** — read state, change nothing: `GetOrderById`, `ListOrders`

**Simple CQRS (same database, separate models):**
```typescript
// Command side — rich domain model
class OrderCommandService {
  async createOrder(cmd: CreateOrderCommand) {
    const order = Order.create(cmd);
    await this.orderRepo.save(order);
    await this.eventBus.publish(new OrderCreated(order.id));
  }
}

// Query side — optimized read model (denormalized, flat)
class OrderQueryService {
  async getOrderSummary(orderId: string): Promise<OrderSummaryDTO> {
    return this.db.query(`SELECT ... FROM order_summaries WHERE id = $1`, [orderId]);
  }
}
```

**CQRS + separate read/write databases:**
- Write DB: normalized relational, optimized for consistency
- Read DB: denormalized (MongoDB, Redis, Elasticsearch), optimized for query patterns
- Eventual consistency between write and read stores (via events)

**When to use:**
- High read-to-write asymmetry (different scaling needs)
- Complex query requirements (full-text search, aggregations)
- Audit requirements
- When combined with Event Sourcing

**When NOT to use:** Simple CRUD apps — CQRS adds significant complexity that won't pay off.

---

## Event Sourcing
🟡 Medium

**The question:** What is Event Sourcing and how does it differ from traditional state storage?

**Traditional approach:** Store the current state of an entity. When state changes, overwrite the record.

**Event Sourcing:** Store the sequence of events that led to the current state. The current state is derived by replaying events.

```typescript
// Events stored in the event store (append-only)
[
  { type: 'OrderCreated', orderId: '1', items: [...], at: '2024-01-01' },
  { type: 'ItemAdded', orderId: '1', item: {...}, at: '2024-01-02' },
  { type: 'OrderConfirmed', orderId: '1', at: '2024-01-03' },
]

// Reconstruct current state by replaying
class Order {
  static fromEvents(events: DomainEvent[]): Order {
    const order = new Order();
    events.forEach(e => order.apply(e));
    return order;
  }
}
```

**Benefits:**
- Complete audit log — you always know what happened and when
- Temporal queries — reconstruct state at any point in time
- Event-driven integration — other services can subscribe to events
- Debugging — replay events to reproduce bugs

**Challenges:**
- Querying current state requires building read models (projections) — naturally leads to CQRS
- Schema evolution — how do you handle changes to event structure over time?
- Performance — long event streams need snapshotting
- Operational complexity

**Use when:** audit requirements are strong, complex domain logic, financial systems, when you need full history.

---

## Hexagonal Architecture
🟡 Medium

**The question:** What is Hexagonal (Ports and Adapters) architecture?

Also called "Ports and Adapters", coined by Alistair Cockburn.

**Core idea:** The application's business logic (the hexagon) should be isolated from external concerns (databases, HTTP, message queues, UI). It communicates with the outside world only through defined ports (interfaces).

```
[HTTP Controller] ──┐
[CLI]               ├──▶ [Port (Interface)] ──▶ [APPLICATION CORE] ──▶ [Port (Interface)] ──┬──▶ [Postgres Adapter]
[Message Consumer] ─┘    (Driving/Primary)      [Domain Logic]         (Driven/Secondary)   ├──▶ [Redis Adapter]
                                                                                              └──▶ [Email Adapter]
```

**Primary (Driving) adapters** — Initiate actions on the application: HTTP controllers, CLI, event consumers.
**Secondary (Driven) adapters** — Called by the application: database implementations, email clients, external APIs.
**Ports** — Interfaces defined by the application core. Primary ports are use cases/service interfaces. Secondary ports are repository/service interfaces.

```typescript
// Port (defined in the domain layer)
interface UserRepository {
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
}

// Adapter (infrastructure layer)
class PostgresUserRepository implements UserRepository { /* ... */ }
class InMemoryUserRepository implements UserRepository { /* used in tests */ }
```

**Benefits:**
- Core logic is testable without any infrastructure (use in-memory adapters)
- Swap databases, HTTP frameworks, or message brokers without touching business logic
- Clear separation of concerns

> [!tip]
> This is also known as "Clean Architecture" (Robert Martin) or "Onion Architecture" — different names, same core idea: dependencies point inward, toward the domain.

---

## Message Queues — RabbitMQ vs Kafka
🔴 High priority

> [!example] Code example
> [feat: async communication via RabbitMQ](https://github.com/tikhomirowww/microservices-course/commit/fcdcc95)

**The question:** When would you use a message queue? Compare RabbitMQ and Kafka.

**Why message queues?**
- Decouple producers from consumers (async communication)
- Handle traffic spikes (queue absorbs bursts)
- Retry failed processing
- Fan-out to multiple consumers
- Guaranteed delivery

| | RabbitMQ | Kafka |
|---|---|---|
| Model | Message broker (push-based) | Distributed log (pull-based) |
| Message retention | Deleted after acknowledgment | Retained for configurable period |
| Ordering | Per-queue, no global ordering | Per-partition ordering |
| Consumer model | Competing consumers (each message to one consumer) | Consumer groups (each partition to one consumer in group) |
| Replay | Not supported | Supported (seek to any offset) |
| Throughput | High (thousands/sec) | Very high (millions/sec) |
| Use case | Task queues, RPC, complex routing | Event streaming, audit logs, replay, high throughput |

**RabbitMQ — use when:**
- You need complex routing (topic exchanges, fanout, direct)
- Task queue semantics (job processing, email sending)
- Message priority queues
- Short-lived messages

**Kafka — use when:**
- Event streaming / event sourcing
- High throughput data pipelines
- Multiple independent consumers of the same events
- Message replay is needed
- Building event-driven microservices with an event log as the source of truth

> [!important]
> Key Kafka concepts: Topics are divided into **partitions** for parallelism. Within a partition, ordering is guaranteed. **Consumer groups** allow parallel consumption — each partition is consumed by exactly one consumer in the group. **Offsets** track position. Kafka is a log, not a traditional queue.

### RabbitMQ in NestJS — Practical Implementation

**When to use async queue vs HTTP:**
- Use **HTTP** when you need the response to continue (e.g. get user before creating order)
- Use **queue** when the operation doesn't affect the current response (e.g. send email, update analytics, generate PDF)

> Key question to ask yourself: "If this service is down — should I block the user or can I continue?" Block → HTTP. Continue → queue.

**Producer (sender) — registers client in module:**
```typescript
// orders.module.ts
ClientsModule.register([
  {
    name: 'NOTIFICATION_SERVICE',  // injection token
    transport: Transport.RMQ,
    options: {
      urls: ['amqp://guest:guest@localhost:5672'],
      queue: 'notifications_queue',
      queueOptions: { durable: true },  // queue survives RabbitMQ restart
    },
  },
])
```

**Producer (sender) — emits event in service:**
```typescript
// orders.service.ts
constructor(
  @Inject('NOTIFICATION_SERVICE') private readonly client: ClientProxy
) {}

async create() {
  // emit = fire and forget (async, no response expected)
  this.client.emit('order_created', { orderId: '1', email: 'user@test.com' });

  // send = request/reply (waits for response)
  // const result = await firstValueFrom(this.client.send('get_user', { id: 1 }));
}
```

**Consumer (listener) — microservice setup in main.ts:**
```typescript
// notification-service/src/main.ts
const app = await NestFactory.createMicroservice<MicroserviceOptions>(AppModule, {
  transport: Transport.RMQ,
  options: {
    urls: ['amqp://guest:guest@localhost:5672'],
    queue: 'notifications_queue',
    queueOptions: { durable: true },
  },
});
await app.listen();
```

**Consumer (listener) — handles event in controller:**
```typescript
// app.controller.ts
@EventPattern('order_created')   // subscribes to this event name
handleOrderCreated(@Payload() data: any) {
  // data = whatever producer sent
  console.log(`Sending email to ${data.email}`);
}
```

**`emit` vs `send`:**
| | `emit` | `send` |
|---|---|---|
| Waits for response | No | Yes |
| Pattern decorator | `@EventPattern` | `@MessagePattern` |
| Use case | Notifications, analytics | When you need a reply |

**`durable: true`** — queue persists on disk. Survives RabbitMQ restart. Always use in production.

---

## Outbox Pattern
🔴 High priority

> [!example] Code example
> [feat: outbox pattern for reliable event publishing](https://github.com/tikhomirowww/microservices-course/commit/4d0df2a5)

**The question:** How do you guarantee that a database write and a message queue publish happen atomically?

**The problem — dual-write:**
In a service that writes to a DB and publishes an event, these are two separate operations. If the process crashes between them, one succeeds and the other doesn't:

```
✅ INSERT INTO orders   — saved
💥 process crashed
❌ emit('order_created') — lost forever
```

This leads to inconsistency: payment service never processes the order, or vice versa.

**The solution — Outbox Pattern:**
Store the event in the **same database** as the business data, in the **same transaction**. A separate scheduler then reads and publishes it.

```
BEGIN TRANSACTION
  INSERT INTO orders (...)         -- business data
  INSERT INTO outbox (event, payload) -- event stored alongside
COMMIT
```

A scheduler polls the outbox table and publishes to the queue:
```
every 5s:
  SELECT * FROM outbox WHERE published = false
  → emit to RabbitMQ
  → UPDATE outbox SET published = true
```

**Outbox table structure:**
```typescript
@Entity()
export class Outbox {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column() event: string;               // e.g. 'order_created_payment'
  @Column('json') payload: object;       // { orderId, userId, ... }
  @Column({ default: false }) published: boolean;
}
```

**NestJS implementation:**

`orders.service.ts` — atomic transaction:
```typescript
async create(dto: CreateOrderDto, userId: string, userEmail: string) {
  return await this.dataSource.transaction(async (manager) => {
    const order = manager.create(Order, { ...dto, userId, status: 'pending' });
    const saved = await manager.save(order);

    await manager.save(Outbox, {
      event: 'order_created_notification',
      payload: { orderId: saved.id, userId, email: userEmail },
    });
    await manager.save(Outbox, {
      event: 'order_created_payment',
      payload: { orderId: saved.id, userId },
    });

    return saved;
  });
}
```

`outbox.scheduler.ts` — polls and publishes:
```typescript
@Injectable()
export class OutboxScheduler {
  constructor(
    @InjectRepository(Outbox) private outboxRepo: Repository<Outbox>,
    @Inject('NOTIFICATION_SERVICE') private notificationClient: ClientProxy,
    @Inject('PAYMENT_SERVICE') private paymentsClient: ClientProxy,
  ) {}

  @Interval(5000)
  async publishEvents() {
    const events = await this.outboxRepo.find({ where: { published: false } });
    for (const event of events) {
      if (event.event === 'order_created_notification')
        this.notificationClient.emit('order_created', event.payload);
      else if (event.event === 'order_created_payment')
        this.paymentsClient.emit('order_created', event.payload);
      await this.outboxRepo.update(event.id, { published: true });
    }
  }
}
```

**Key points:**
- Use different event names per consumer (`order_created_notification` vs `order_created_payment`) — not routing info in payload
- `DataSource.transaction(manager => ...)` — all operations through `manager` are atomic
- `ScheduleModule.forRoot()` in imports + `@Interval(5000)` for the scheduler
- At-least-once delivery: if scheduler crashes after emit but before update, it will re-publish. Consumers must be idempotent.

> [!warning]
> Outbox guarantees the event reaches the queue. It does NOT replace Saga for cross-service coordination. They solve different problems and work together.

---

## API Gateway Pattern
🟡 Medium

> [!example] Code example
> [feat: api gateway with jwt auth and proxy routing](https://github.com/tikhomirowww/microservices-course/commit/7453e823)

**The question:** What is an API Gateway and what problems does it solve?

An **API Gateway** is a single entry point for all client requests to a microservices backend.

**What it does:**
- **Request routing** — route `/users/*` to user service, `/orders/*` to order service
- **Authentication/Authorization** — validate JWT/API keys before forwarding
- **Rate limiting** — throttle clients
- **SSL termination** — handle HTTPS at the gateway, internal traffic can be HTTP
- **Request/response transformation** — adapt legacy service interfaces
- **Load balancing** — distribute across service instances
- **Logging, monitoring, tracing** — centralized observability
- **API composition** — aggregate multiple service calls into one response (BFF pattern)

**BFF (Backend for Frontend):** A variant where each client type (mobile, web, third-party) gets its own gateway tailored to its needs.

**Popular tools:** AWS API Gateway, Kong, Nginx, Traefik, Envoy.

**Drawbacks:**
- Single point of failure (mitigate with clustering/redundancy)
- Added latency (one extra network hop)
- Potential bottleneck
- Can become complex if too much logic creeps in

> [!warning]
> Don't put business logic in the API Gateway. It should be a thin routing/policy layer. Business logic belongs in services.

### NestJS implementation

**Key problem with `app.use('/path', proxy)`:** Express strips the path prefix before passing to middleware. `GET /orders` becomes `GET /` inside the proxy — wrong target path. Fix: use `pathFilter` inside `createProxyMiddleware` instead of path in `app.use()`.

**`main.ts` — proxy setup with JWT middleware chain:**
```typescript
const jwtMiddleware = app.get(JwtMiddleware);  // get instance from DI container
const jwt = jwtMiddleware.use.bind(jwtMiddleware);  // bind 'this' to avoid context loss

app.use(
  jwt,  // runs first — validates JWT, attaches req.user
  createProxyMiddleware({
    pathFilter: '/orders',  // proxy only fires for this path
    target: process.env.ORDER_SERVICE_URL,
    changeOrigin: true,
    on: { proxyReq: attachUserHeaders },  // inject X-User-Id / X-User-Email headers
  }),
);
```

**`jwt.middleware.ts` — whitelist public routes:**
```typescript
use(req: Request, res: Response, next: NextFunction) {
  const PUBLIC_PATHS = ['/auth'];
  if (PUBLIC_PATHS.some(p => req.path.startsWith(p))) return next();  // skip JWT for public routes

  const token = req.headers.authorization?.split(' ')[1];
  if (!token) throw new UnauthorizedException();
  const payload = this.jwtService.verify(token, { secret: this.config.get('JWT_SECRET') });
  req['user'] = payload;
  next();
}
```

**`common/proxy-helpers.ts` — reusable header injection:**
```typescript
export const attachUserHeaders = (proxyReq: ClientRequest, req: IncomingMessage) => {
  const userId = req['user']?.sub;
  const userEmail = req['user']?.email;
  if (userId) proxyReq.setHeader('X-User-Id', userId);
  if (userEmail) proxyReq.setHeader('X-User-Email', userEmail);
};
```

**`app.module.ts` — register JwtMiddleware as provider (required for `app.get()`):**
```typescript
providers: [
  { provide: APP_GUARD, useClass: ThrottlerGuard },
  { provide: APP_INTERCEPTOR, useClass: CircuitBreakerInterceptor },
  JwtMiddleware,  // must be registered so DI container can resolve it
],
```

---

## Circuit Breaker Pattern
🔴 High priority

> [!example] Code example
> [feat: circuit breaker for user-service HTTP calls](https://github.com/tikhomirowww/microservices-course/commit/d58d8dc)

**The question:** What is the Circuit Breaker pattern and why is it important?

In distributed systems, a failing downstream service can cause cascading failures if upstream services keep making requests to it and threads/connections pile up waiting.

**Circuit Breaker** wraps calls to a remote service and monitors for failures. It has three states:

```
CLOSED ──(failures exceed threshold)──▶ OPEN ──(timeout expires)──▶ HALF-OPEN
  ▲                                                                        │
  └──────────────(success)────────────────────────────────────────────────┘
  └──────────────(failure)────────────────────────────────────────────────▶ OPEN
```

- **CLOSED** — Normal operation. Requests pass through. Failures are counted.
- **OPEN** — Failure threshold exceeded. Requests fail fast (no actual call made). After a timeout, transition to HALF-OPEN.
- **HALF-OPEN** — Allow limited requests through to probe if service recovered. Success → CLOSED. Failure → OPEN again.

**Benefits:**
- Fails fast instead of waiting for timeout (better user experience)
- Gives failing service time to recover
- Prevents resource exhaustion (thread pool, connection pool)
- Can return cached/default response while open (fallback)

```typescript
// Example with opossum library in Node.js
const CircuitBreaker = require('opossum');
const breaker = new CircuitBreaker(callPaymentService, {
  timeout: 3000,
  errorThresholdPercentage: 50,
  resetTimeout: 30000,
});
breaker.fallback(() => ({ status: 'pending', message: 'Payment service unavailable' }));
```

> [!important]
> Mention alongside: **Bulkhead** (isolate failures to a pool), **Retry with exponential backoff** (don't hammer a recovering service), **Timeout** (don't wait forever). These three + circuit breaker are the core resilience patterns.

---

## Repository Pattern
🟢 Easy

**The question:** What is the Repository pattern?

The **Repository pattern** provides an abstraction layer between the domain model and the data mapping layer (ORM, raw SQL, external API). It presents the data access as a collection of domain objects.

```typescript
// Interface (domain layer)
interface ProductRepository {
  findById(id: string): Promise<Product | null>;
  findAll(filter: ProductFilter): Promise<Product[]>;
  save(product: Product): Promise<void>;
  delete(id: string): Promise<void>;
}

// Implementation (infrastructure layer)
class TypeOrmProductRepository implements ProductRepository {
  constructor(private repo: Repository<ProductEntity>) {}

  async findById(id: string): Promise<Product | null> {
    const entity = await this.repo.findOne({ where: { id } });
    return entity ? ProductMapper.toDomain(entity) : null;
  }
  // ...
}
```

**Benefits:**
- Business logic doesn't know or care about the database
- Easy to swap data sources (PostgreSQL → MongoDB, or use in-memory for tests)
- Centralizes query logic
- Makes testing straightforward

> [!tip]
> Distinguish between Repository (domain-centric, returns domain objects) and DAO (Data Access Object — lower level, more DB-centric, returns raw data). In DDD, use Repository. Repository should speak the domain language.

---

## Dependency Injection
🔴 High priority

**The question:** What is Dependency Injection and why is it important?

**Dependency Injection (DI)** is a technique where an object's dependencies are provided (injected) from the outside rather than created internally.

**Without DI (tightly coupled):**
```typescript
class OrderService {
  private emailService = new EmailService();        // hard dependency
  private paymentService = new StripePaymentService(); // hard dependency
}
// Can't test OrderService without real email/payment services
```

**With DI (loosely coupled):**
```typescript
class OrderService {
  constructor(
    private emailService: EmailService,
    private paymentService: PaymentService,
  ) {}
}

// In tests:
const orderService = new OrderService(
  new MockEmailService(),
  new MockPaymentService(),
);
```

**DI Container** (e.g., NestJS, InversifyJS, tsyringe): Automates wiring — registers implementations against interfaces and resolves the dependency tree automatically.

```typescript
// NestJS example
@Injectable()
class OrderService {
  constructor(
    @Inject(EMAIL_SERVICE) private emailService: EmailService,
    @Inject(PAYMENT_SERVICE) private paymentService: PaymentService,
  ) {}
}
```

**Benefits:**
- Enables unit testing with mocks
- Supports OCP — swap implementations without changing consumers
- Implements DIP from SOLID
- Decouples object creation from use

---

## Design Patterns
🔴 High priority

**The question:** Describe common design patterns with examples.

### Factory Pattern
Creates objects without specifying the exact class. Useful when the creation logic is complex or varies by type.
```typescript
class NotificationFactory {
  static create(type: 'email' | 'sms' | 'push'): Notification {
    const map = { email: EmailNotification, sms: SmsNotification, push: PushNotification };
    return new map[type]();
  }
}
```

### Singleton Pattern
Ensures only one instance of a class exists. Use for shared resources (DB connection pool, config).
```typescript
class Database {
  private static instance: Database;
  private constructor() {}
  static getInstance(): Database {
    if (!Database.instance) Database.instance = new Database();
    return Database.instance;
  }
}
```
> [!warning] Singleton is a global state — it makes testing harder. Prefer DI container with singleton scope.

### Observer Pattern
Defines a one-to-many dependency so that when one object changes state, its dependents are notified automatically. Foundation of EventEmitter, RxJS, DOM events.
```typescript
class EventBus {
  private listeners = new Map<string, Function[]>();
  on(event: string, handler: Function) {
    (this.listeners.get(event) ?? this.listeners.set(event, []).get(event)!).push(handler);
  }
  emit(event: string, data: any) {
    this.listeners.get(event)?.forEach(fn => fn(data));
  }
}
```

### Strategy Pattern
Defines a family of algorithms, encapsulates each, and makes them interchangeable. Use when you want to select an algorithm at runtime.
```typescript
interface SortStrategy { sort(data: number[]): number[]; }
class QuickSort implements SortStrategy { sort(d) { /* ... */ } }
class MergeSort implements SortStrategy { sort(d) { /* ... */ } }

class Sorter {
  constructor(private strategy: SortStrategy) {}
  sort(data: number[]) { return this.strategy.sort(data); }
}
```

### Decorator Pattern
Adds responsibilities to an object dynamically without subclassing. Foundation of TypeScript decorators, NestJS guards, middleware.
```typescript
function withLogging<T extends (...args: any[]) => any>(fn: T): T {
  return ((...args: any[]) => {
    console.log('calling', fn.name, 'with', args);
    const result = fn(...args);
    console.log('result:', result);
    return result;
  }) as T;
}
```

### Adapter Pattern
Converts the interface of a class into another interface clients expect. Used to integrate incompatible interfaces.
```typescript
// Third-party logger has different interface than your Logger interface
class WinstonLoggerAdapter implements Logger {
  constructor(private winston: WinstonLogger) {}
  log(msg: string) { this.winston.info(msg); }
  error(msg: string) { this.winston.error(msg); }
}
```

---

## CAP Theorem
🔴 High priority

**The question:** Explain the CAP theorem.

**CAP theorem** states that a distributed data store can guarantee at most **two** of these three properties simultaneously:

- **C — Consistency** — Every read returns the most recent write or an error. All nodes see the same data at the same time.
- **A — Availability** — Every request receives a non-error response (though it may not contain the most recent write). The system is always up.
- **P — Partition Tolerance** — The system continues operating even if network partitions (communication failures between nodes) occur.

**The key insight:** In a distributed system, network partitions are unavoidable. So you're really choosing between **CP** or **AP**.

- **CP systems** — Sacrifice availability for consistency during a partition. Return an error rather than stale data. Examples: HBase, Zookeeper, etcd, MongoDB (with strong consistency).
- **AP systems** — Sacrifice consistency for availability. Return potentially stale data. Examples: Cassandra, CouchDB, DynamoDB (eventually consistent mode).
- **CA systems** — Sacrifice partition tolerance. Only possible in a single-node or non-distributed system. Traditional RDBMS in a single node.

**PACELC extension:** Even when there's no partition, there's a tradeoff between **Latency** and **Consistency**. More nuanced and practical.

> [!important]
> Don't say "you can only pick two". Partition tolerance is non-negotiable in distributed systems. The real choice is CP vs AP. Also: "consistency" in CAP is not the same as the C in ACID.

---

## Database Per Service Pattern
🟡 Medium

> [!example] Code example
> [feat: user-service and order-service communicating via HTTP](https://github.com/tikhomirowww/microservices-course/commit/d00dfeb)

**The question:** What is the Database Per Service pattern and what challenges does it introduce?

In microservices, each service owns its own database. No service accesses another service's database directly.

**Why:**
- Services are truly decoupled — schema changes don't break other services
- Each service can choose the database best suited to its needs (polyglot persistence)
- Services can scale their databases independently
- Failure isolation

**Challenges:**

1. **Cross-service queries** — You can't do a JOIN across services. Solutions:
   - API composition (query multiple services and join in memory)
   - CQRS with a dedicated read service that aggregates data
   - Event-driven data replication (each service maintains its own copy of needed foreign data)

2. **Distributed transactions** — No ACID transactions across services. Solutions:
   - **Saga pattern** — a sequence of local transactions coordinated by events or an orchestrator. Each step has a compensating transaction (rollback).
   - **Two-phase commit (2PC)** — technically possible but rarely used (performance, coupling).

3. **Data consistency** — Must embrace eventual consistency.

**Saga pattern types:**
- **Choreography** — Each service publishes events; others react. Decentralized, harder to track.
- **Orchestration** — A saga orchestrator tells each service what to do. Centralized, easier to reason about.

> [!tip]
> The Saga pattern is a common interview follow-up. Be prepared to walk through an example: order placement → reserve inventory → charge payment → confirm order. If payment fails, the compensating transaction releases inventory.

---

## Saga Pattern
🔴 High priority

**The question:** How do you handle distributed transactions in microservices?

In a monolith, a single DB transaction guarantees atomicity — either everything commits or everything rolls back. In microservices, each service has its own database. You cannot open one transaction across multiple databases.

**Saga** solves this: instead of one big transaction, you have a chain of local transactions. If a step fails, **compensating transactions** undo the previous steps.

> This is NOT a real rollback. Each step actually executed. Compensating transactions are new operations that reverse the effect. Data is temporarily inconsistent — this is called **eventual consistency**.

---

### Choreography (Event-driven)

Each service publishes events and reacts to events from others. No central coordinator. Services don't know about each other — they only know about events.

**Flow:**
```
POST /orders
  → order-service: save order (status: 'pending') → emit 'order_created'
    → payment-service: receives 'order_created' → processes payment
      → success: emit 'payment_completed'
      → failure: emit 'payment_failed'
        → order-service: receives 'payment_failed' → updateStatus('cancelled')
        → order-service: receives 'payment_completed' → updateStatus('confirmed')
```

**Pros:** Services are decoupled, no single point of failure
**Cons:** Hard to track overall flow, logic is spread across services

**NestJS implementation:**

`order-service/src/orders/orders.service.ts` — emits event after saving order:
```typescript
async create(createOrderDto: CreateOrderDto) {
  try {
    const data = (await this.breaker.fire(createOrderDto.userId)) as User;
    const order = this.orderRepository.create({ userId: data.id, status: 'pending' });
    const saved = await this.orderRepository.save(order);

    // notify payment-service via RabbitMQ
    this.paymentClient.emit('order_created', {
      userId: data.id,
      orderId: saved.id,
      email: data.email,
    });
    return saved;
  } catch (error) {
    throw new ServiceUnavailableException('User service is unavailable');
  }
}

async updateStatus(id: string, status: string) {
  await this.orderRepository.update({ id }, { status });
}
```

`order-service/src/orders/orders.controller.ts` — listens for payment result:
```typescript
@EventPattern('payment_completed')
async handlePaymentCompleted(data: { orderId: string }) {
  await this.ordersService.updateStatus(data.orderId, 'confirmed');
}

@EventPattern('payment_failed')
async handlePaymentFailed(data: { orderId: string }) {
  await this.ordersService.updateStatus(data.orderId, 'cancelled');
}
```

`order-service/src/main.ts` — hybrid app (HTTP + RabbitMQ consumer):
```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.connectMicroservice<MicroserviceOptions>({
    transport: Transport.RMQ,
    options: {
      urls: [process.env.RABBITMQ_URL ?? 'amqp://guest:guest@localhost:5672'],
      queue: 'orders_queue',
      queueOptions: { durable: true },
    },
  });

  await app.startAllMicroservices();
  await app.listen(process.env.PORT ?? 3002);
}
```

`payment-service/src/app.controller.ts` — processes payment and emits result:
```typescript
@EventPattern('order_created')
async handleOrderCreated(data: { orderId: string; userId: string; email: string }) {
  const success = Math.random() > 0.2; // 80% success rate

  if (success) {
    this.client.emit('payment_completed', { orderId: data.orderId });
  } else {
    this.client.emit('payment_failed', { orderId: data.orderId });
  }
}
```

`payment-service/src/app.module.ts` — ClientsModule for publishing back to orders_queue:
```typescript
ClientsModule.register([
  {
    name: 'RABBITMQ_SERVICE',
    transport: Transport.RMQ,
    options: {
      urls: [process.env.RABBITMQ_URL ?? 'amqp://guest:guest@localhost:5672'],
      queue: 'orders_queue', // publishes back to order-service
      queueOptions: { durable: true },
    },
  },
]),
```

`payment-service/src/main.ts` — pure microservice, listens to payments_queue:
```typescript
const app = await NestFactory.createMicroservice<MicroserviceOptions>(AppModule, {
  transport: Transport.RMQ,
  options: {
    urls: [process.env.RABBITMQ_URL ?? 'amqp://guest:guest@localhost:5672'],
    queue: 'payments_queue',
    queueOptions: { durable: true },
  },
});
await app.listen();
```

`orders.module.ts` — two ClientProxy instances (notification + payment):
```typescript
ClientsModule.registerAsync([
  {
    name: 'NOTIFICATION_SERVICE',
    // ... queue: 'notifications_queue'
  },
  {
    name: 'PAYMENT_SERVICE',
    // ... queue: 'payments_queue'
  },
]),
```

> [!example] Code example
> [feat: saga choreography - order status driven by payment events](https://github.com/tikhomirowww/microservices-course/commit/129c638)

---

### Orchestration (Command-driven)

A central **saga-orchestrator** service knows all steps and explicitly tells each service what to do. Uses `send` (request-reply) instead of `emit` (fire-and-forget).

**Flow:**
```
POST /orders → saga-orchestrator
  → send 'create_order' → order-service → returns { orderId }
  → send 'process_payment' → payment-service → returns { success: true/false }
  → if success: send 'confirm_order' → order-service
  → if failure: send 'cancel_order' → order-service
```

**Pros:** All logic in one place, easy to read and debug
**Cons:** Orchestrator is a single point of failure, services depend on it

**Key difference from choreography:**
- `@EventPattern` → one-way, no response (used in choreography)
- `@MessagePattern` → request-reply, returns result (used in orchestration)
- `emit()` → fire and forget
- `send()` → returns Observable, waits for response

**NestJS implementation:**

`saga-orchestrator/src/app.controller.ts` — HTTP endpoint that runs the saga:
```typescript
@Post('orders')
async createOrder(@Body() body: { userId: string }) {
  return this.sagaService.runCreateOrderSaga(body.userId);
}
```

`saga-orchestrator/src/saga.service.ts` — orchestrates all steps:
```typescript
async runCreateOrderSaga(userId: string) {
  // Step 1: create order
  const order = await firstValueFrom(
    this.orderClient.send('create_order', { userId })
  );

  // Step 2: process payment
  const payment = await firstValueFrom(
    this.paymentClient.send('process_payment', { orderId: order.id, userId })
  );

  // Step 3: confirm or cancel
  if (payment.success) {
    await firstValueFrom(
      this.orderClient.send('confirm_order', { orderId: order.id })
    );
    return { orderId: order.id, status: 'confirmed' };
  } else {
    // compensating transaction
    await firstValueFrom(
      this.orderClient.send('cancel_order', { orderId: order.id })
    );
    return { orderId: order.id, status: 'cancelled' };
  }
}
```

`order-service/src/orders/orders.controller.ts` — MessagePattern handlers:
```typescript
@MessagePattern('create_order')
async createOrder(data: { userId: string }) {
  return this.ordersService.createPending(data.userId);
}

@MessagePattern('confirm_order')
async confirmOrder(data: { orderId: string }) {
  return this.ordersService.updateStatus(data.orderId, 'confirmed');
}

@MessagePattern('cancel_order')
async cancelOrder(data: { orderId: string }) {
  return this.ordersService.updateStatus(data.orderId, 'cancelled');
}
```

`payment-service/src/app.controller.ts` — MessagePattern handler:
```typescript
@MessagePattern('process_payment')
async processPayment(data: { orderId: string; userId: string }) {
  const success = Math.random() > 0.2;
  return { success };
}
```

> [!example] Code example
> [feat: saga orchestration](https://github.com/tikhomirowww/microservices-course/commit/ce8202b0)

---

### Choreography vs Orchestration

| | Choreography | Orchestration |
|---|---|---|
| Communication | `emit` (fire and forget) | `send` (request-reply) |
| NestJS decorator | `@EventPattern` | `@MessagePattern` |
| Logic location | Spread across services | Central orchestrator |
| Coupling | Low — services don't know each other | Higher — services know orchestrator |
| Debugging | Hard — flow is implicit | Easy — flow is explicit |
| Best for | Simple flows, 2-3 services | Complex flows, many steps |

### Production tools

In production, saga orchestration is typically handled by dedicated tools rather than custom code:
- **Temporal** — most popular (used by Uber, Netflix, Stripe). Write normal async code, Temporal handles state, retries, timeouts.
- **AWS Step Functions** — visual step editor, serverless-friendly.
- **Camunda** — enterprise-grade, BPMN-based.

> [!tip]
> Strong interview answer: "I understand both approaches and have implemented them. In production I would use Temporal for orchestration — it handles retries, timeouts, and state persistence out of the box, which is very hard to implement correctly by hand."

---

## gRPC
🔴 High priority

> [!example] Code example
> [feat: gRPC inventory-service for stock reservation before order creation](https://github.com/tikhomirowww/microservices-course/commit/483060c5)

**The question:** When would you use gRPC instead of REST?

gRPC is a framework for Remote Procedure Calls built on HTTP/2 and Protocol Buffers. The idea: call a method on another service as if it were local.

### Three layers

**Protocol — HTTP/2**
- Multiplexing: multiple concurrent requests over a single connection
- Header compression
- Keep-alive out of the box — no TCP handshake overhead per request

**Serialization — Protocol Buffers**
```protobuf
message ReserveRequest {
  string item_id = 1;
  int32 quantity = 2;
}
```
Binary format. JSON `{"item_id":"abc","quantity":1}` = ~28 bytes, protobuf = ~10 bytes. No text parsing overhead.

Field numbers (`= 1`, `= 2`) identify fields in binary encoding — not values. Never change them — it breaks compatibility. Only add new fields with new numbers.

**Contract — `.proto` file**
Shared schema used by both services. Code is generated from it. If server changes interface — client won't compile.

### Call types

```
Unary:     client → request → server → response     (like HTTP)
Streaming: client → stream → server → stream        (bidirectional)
```

Most gRPC in production is Unary — simple request/response, just faster and typed.

### gRPC vs REST vs RabbitMQ send()

| | REST/HTTP | gRPC | RabbitMQ send() |
|---|---|---|---|
| Protocol | HTTP/1.1 | HTTP/2 | AMQP (via broker) |
| Format | JSON (text) | Protobuf (binary) | JSON |
| Contract | OpenAPI (optional) | `.proto` (required) | string pattern |
| Latency | medium | low | medium + 2 broker hops |
| Broker dependency | no | no | yes |

**RabbitMQ `send()` anti-pattern:** using a message broker for request-response adds 2 broker hops to every call and makes the broker a single point of failure in your critical path — without gaining any of the decoupling benefits (which only apply to async).

### When to use gRPC

**Use gRPC for:**
- Synchronous internal service-to-service calls where you need a response immediately
- High-frequency calls where JSON parsing overhead matters at scale
- Polyglot environments — typed contract works across any language
- Streaming (real-time updates, large data in chunks)

**Don't use gRPC for:**
- Browser clients (browsers can't call gRPC directly without a proxy)
- Public-facing APIs (REST is more universal)
- Async fire-and-forget (use RabbitMQ/Kafka instead)

### Production use case: inventory reservation

Classic e-commerce scenario — 100 users try to order the last item simultaneously. Without synchronous stock check, all 100 get `PENDING` and the saga has to cancel 99 of them.

```
POST /orders → order-service
  → gRPC CheckAndReserve(itemId, quantity) → inventory-service
  ← { reserved: true }  → create order
  ← { reserved: false } → 409 Conflict immediately
```

The stock is reserved atomically before the order is created. gRPC is the right choice here because the user is waiting for an immediate answer.

### NestJS implementation

**Server (inventory-service):**
```typescript
// main.ts
NestFactory.createMicroservice<MicroserviceOptions>(AppModule, {
  transport: Transport.GRPC,
  options: {
    package: 'inventory',
    protoPath: join(__dirname, '../../proto/inventory.proto'),
    url: `0.0.0.0:${process.env.GRPC_PORT}`,
  },
});

// controller
@GrpcMethod('InventoryService', 'CheckAndReserve')
checkAndReserve(data: { itemId: string; quantity: number }) {
  return { reserved: true };
}
```

**Client (order-service):**
```typescript
// module — register client
ClientsModule.register([{
  name: 'INVENTORY_SERVICE',
  transport: Transport.GRPC,
  options: { package: 'inventory', protoPath: '...', url: '...' },
}])

// service — use client
onModuleInit() {
  this.inventoryService = this.grpcClient.getService<IInventoryService>('InventoryService');
}

// call — Observable → Promise
const { reserved } = await firstValueFrom(
  this.inventoryService.checkAndReserve({ itemId, quantity })
);
```

`snake_case` in proto (`item_id`) is automatically converted to `camelCase` (`itemId`) in TypeScript by NestJS.

> [!tip]
> Strong interview answer: "gRPC is my default for synchronous internal service communication — typed contract catches breaking changes at compile time, and HTTP/2 multiplexing eliminates the per-request connection overhead that matters at high RPS. I use REST for public APIs and RabbitMQ for async events."
