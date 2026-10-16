> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 RabbitMQ]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# RabbitMQ — Interview Prep

> [!important]
> The essentials of RabbitMQ for backend interviews — why/when to use a broker, the message model, routing, reliability, and how to pick a queue type on modern (4.x) RabbitMQ. For the deeper NestJS wiring, see [[architecture#Message Queues — RabbitMQ vs Kafka]]. Grounded in the [official docs](https://www.rabbitmq.com/docs).

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#Why Use a Message Queue]] | 🔴 High priority |
| 2 | [[#The Message Flow]] | 🔴 High priority |
| 3 | [[#Connections vs Channels]] | 🟢 Easy |
| 4 | [[#Exchange Types]] | 🔴 High priority |
| 5 | [[#Consumer Acknowledgements]] | 🔴 High priority |
| 6 | [[#Publisher Confirms & Durability]] | 🔴 High priority |
| 7 | [[#Prefetch (QoS)]] | 🟡 Medium |
| 8 | [[#Message Ordering & Competing Consumers]] | 🟡 Medium |
| 9 | [[#Delivery Guarantees & Idempotency]] | 🔴 High priority |
| 10 | [[#Dead Letter Exchange & Retry]] | 🟡 Medium |
| 11 | [[#Queue Types (Classic / Quorum / Stream)]] | 🟡 Medium |
| 12 | [[#Quick Code — NestJS Producer & Consumer]] | 🟡 Medium |
| 13 | [[#RabbitMQ vs Kafka]] | 🔴 High priority |
| 14 | [[#Monitoring & Flow Control]] | 🟡 Medium |
| 15 | [[#Priority, Delayed Messages & vhosts]] | 🟡 Medium |

---

## Why Use a Message Queue
🔴 High priority

**The question:** When would you use a message queue instead of a direct call?

A broker **decouples** producer from consumer — the producer returns immediately, the consumer does the work later, independently.

- **Async / responsiveness** — reply to the user now, send email / generate PDF / update analytics later.
- **Load levelling** — the queue absorbs traffic spikes; consumers drain at their own pace.
- **Resilience** — if the consumer is down, messages **wait** in the queue instead of being lost.
- **Fan-out** — one event → many independent consumers.

> [!tip]
> Decision rule: *"If the consumer service is down, must I block the user or can I continue?"* Block → synchronous (HTTP/gRPC). Continue → queue.

**Resources:** [AWS — What is a Message Queue?](https://aws.amazon.com/message-queue/) | [CloudAMQP — RabbitMQ for Beginners](https://www.cloudamqp.com/blog/part1-rabbitmq-for-beginners-what-is-rabbitmq.html)

---

## The Message Flow
🔴 High priority

**The question:** Walk me through how a message gets from producer to consumer.

The key insight: **a producer never publishes to a queue — it publishes to an exchange.** The exchange looks at the message's **routing key** and its **bindings** and decides which queue(s) get a copy.

```
Producer ──publish(routing key)──▶ Exchange ──binding match──▶ Queue ──▶ Consumer ──ack──▶ (deleted)
```

- **Exchange** — routing agent. Picks queues by type + bindings.
- **Queue** — buffer that stores messages until consumed. Messages live here, not in exchanges.
- **Binding** — rule linking an exchange to a queue, with an optional **binding key** (pattern).
- **Routing key** — label the producer puts on the message; **binding key** — pattern the exchange matches against.

> [!warning]
> A message that matches **no binding** is *unroutable* and silently dropped by default. Use an alternate exchange or the `mandatory` flag to catch these.

**Resources:** [RabbitMQ — AMQP 0-9-1 Model](https://www.rabbitmq.com/tutorials/amqp-concepts) | [RabbitMQ — Queues](https://www.rabbitmq.com/docs/queues)

---

## Connections vs Channels
🟢 Easy

**The question:** What's the difference, and why does it matter?

- **Connection** — one long-lived **TCP connection** to the broker (expensive to open).
- **Channel** — a lightweight virtual connection **multiplexed inside** one TCP connection. Almost all operations (publish, consume, ack) happen on a channel.

**The rules interviewers want:**
- **One connection, many channels.** Never open a connection per message — classic performance anti-pattern.
- A **channel is not thread-safe** — one channel per thread/consumer.
- **Heartbeats** detect dead TCP connections; enable the client's **automatic connection/topology recovery** so a network blip reconnects and re-declares queues/consumers.

> [!important]
> "One connection, many channels, never share a channel across threads." A TCP connection is expensive and OS-limited; channels give you hundreds of logical streams over one socket.

**Resources:** [RabbitMQ — Channels](https://www.rabbitmq.com/docs/channels) | [CloudAMQP — 13 Common RabbitMQ Mistakes](https://www.cloudamqp.com/blog/part4-rabbitmq-13-common-errors.html)

---

## Exchange Types
🔴 High priority

**The question:** What exchange types exist and how do they route?

| Type | Routes by | Use case |
|------|-----------|----------|
| **direct** | exact routing-key match | route to a specific queue by key |
| **fanout** | ignores key — copies to **all** bound queues | broadcast / pub-sub |
| **topic** | pattern match on dotted key (`*`, `#`) | route by category/hierarchy |
| **headers** | matches message **headers**, ignores key | routing on multiple attributes |

Plus the **default exchange** (`""`): every queue is auto-bound to it by its name, so publishing to `""` with routing key = queue name delivers straight to that queue (used by simple demos).

**Topic wildcards (memorize exactly):**
- `*` = **exactly one** word → `order.*.eu` matches `order.created.eu`
- `#` = **zero or more** words → `order.#` matches `order`, `order.created`, `order.created.eu`

**Resources:** [RabbitMQ — Exchanges](https://www.rabbitmq.com/docs/exchanges) | [RabbitMQ — Topics Tutorial](https://www.rabbitmq.com/tutorials/tutorial-five-python)

---

## Consumer Acknowledgements
🔴 High priority

**The question:** What happens if a consumer dies mid-processing?

| Mode | Behaviour | Risk |
|------|-----------|------|
| **Auto-ack** (`noAck: true`) | Acked the instant it's sent | **Loses messages** on crash |
| **Manual ack** (`noAck: false`) | Consumer calls `ack` **after** processing | Safe — unacked messages are requeued |

- `ack` → message deleted. Crash before ack → **requeued** and redelivered.
- `nack` / `reject` with `requeue: false` → dropped or sent to DLX.

> [!warning]
> Ack **after** the work succeeds, not on receipt. Acking on arrival then processing is just auto-ack with extra steps — a crash still loses the message.

**Resources:** [RabbitMQ — Consumer Acknowledgements](https://www.rabbitmq.com/docs/confirms) | [RabbitMQ — Consumers](https://www.rabbitmq.com/docs/consumers)

---

## Publisher Confirms & Durability
🔴 High priority

**Publisher confirms** are the producer-side counterpart of acks: the broker replies `ack` once it has safely taken responsibility for the message. Without them, `publish()` is fire-and-forget and a blip can lose the message silently. (Prefer confirms over the much slower AMQP transactions.)

**Durability — three things must ALL be true to survive a broker restart:**

```
durable exchange  +  durable queue  +  persistent message (delivery_mode 2)
```

> [!important]
> Common gotcha: a **durable queue** with **transient messages** comes back **empty** after a restart. You need all three. And persistence protects against *restart*, not *node loss* — for that you need replication (quorum queues).

**Resources:** [RabbitMQ — Publisher Confirms](https://www.rabbitmq.com/docs/confirms) | [RabbitMQ — Reliability Guide](https://www.rabbitmq.com/docs/reliability)

---

## Prefetch (QoS)
🟡 Medium

**Prefetch** (`basic.qos(count)`) caps how many **unacknowledged** messages the broker pushes to a consumer at once.

- **Unbounded (default)** → one fast consumer hoards the backlog; RAM spikes; other consumers sit idle (unfair dispatch).
- **prefetch = 1** → perfectly fair, but a round-trip per message lowers throughput.

> [!important]
> "Fair dispatch" = manual acks + a sensible prefetch. The principle: **prefetch bounds in-flight work so one consumer can't hoard the queue or run out of memory.**

**Resources:** [RabbitMQ — Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch) | [CloudAMQP — Optimize the Prefetch Count](https://www.cloudamqp.com/blog/how-to-optimize-the-rabbitmq-prefetch-count.html)

---

## Message Ordering & Competing Consumers
🟡 Medium

**The question:** Does RabbitMQ guarantee ordering, and how do you scale consumers?

- **Competing consumers** — one queue, many consumers. RabbitMQ round-robins (fair dispatch via prefetch); each message goes to **exactly one** consumer. Add consumers → process faster. This is how you scale throughput horizontally.
- **Ordering** — FIFO holds only for a **single queue with a single consumer**. It **breaks** when multiple consumers work in parallel, or when a message is **requeued/redelivered** — RabbitMQ (since 2.7.0) puts a requeued message back at its original position when possible, but with several competing consumers redeliveries happen in parallel with newer deliveries, so consumers can observe messages out of order.
- Need strict order → use a single consumer, or route related messages to the **same queue by key** (the RabbitMQ analogue of a Kafka partition).

> [!warning]
> You can't have both. Adding consumers scales throughput but sacrifices global ordering — parallelism and strict end-to-end order are a trade-off on one queue.

**Resources:** [RabbitMQ — Work Queues Tutorial](https://www.rabbitmq.com/tutorials/tutorial-two-python) | [RabbitMQ — Consumers](https://www.rabbitmq.com/docs/consumers)

---

## Delivery Guarantees & Idempotency
🔴 High priority

- **At-most-once** — auto-ack, no confirms. May lose, never duplicates.
- **At-least-once** — manual acks + confirms. The reliable default. **May duplicate.**
- **Exactly-once** — RabbitMQ does **not** provide it end-to-end.

**So consumers must be idempotent** — processing the same message twice = same result as once:
- Dedup by a unique `messageId` / business key (Redis set, DB unique constraint).
- Design writes as upserts / conditional updates, not blind increments.

> [!important]
> The honest answer: **at-least-once delivery + idempotent consumers = effectively-exactly-once.** Ties into the [[architecture#Outbox Pattern|Outbox pattern]], which guarantees the event reaches the broker atomically with the DB write.

**Resources:** [RabbitMQ — Reliability Guide](https://www.rabbitmq.com/docs/reliability) | [microservices.io — Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)

---

## Dead Letter Exchange & Retry
🟡 Medium

A **Dead Letter Exchange (DLX)** receives messages a queue can't handle. A message is dead-lettered when it is:
1. rejected/nacked with `requeue: false`,
2. expired via **TTL**, or
3. dropped because the queue hit **max-length**.

```
[ work_queue ] ──reject(requeue=false)──▶ (DLX) ──▶ [ dead_letter_queue ] ──▶ inspect / alert / replay
```

**Retry-with-delay pattern:** bounce through a **TTL + DLX** delay queue (message waits out a TTL in a consumer-less queue, then dead-letters back to the work queue). Cap the attempts to avoid a **poison message** looping forever.

> [!warning]
> **Poison message** = one that always fails; if blindly requeued (`requeue: true`) it's redelivered forever, burning CPU. Cap retries via a header counter or a quorum queue's `delivery-limit` (default **20**), then dead-letter it.

**Resources:** [RabbitMQ — Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) | [RabbitMQ — Time-To-Live & Expiration](https://www.rabbitmq.com/docs/ttl)

---

## Queue Types (Classic / Quorum / Stream)
🟡 Medium

**The question:** How do you make a RabbitMQ queue highly available?

| | Classic | **Quorum** | Stream |
|---|---|---|---|
| Replicated | No (single node) | **Yes (Raft)** | Yes |
| Model | FIFO, deleted on ack | FIFO, deleted on ack | **Append-only log** |
| Replay | No | No | **Yes** (read any offset) |
| Best for | transient / exclusive | reliable HA work queues | replay, big fan-out, high throughput |

- **Quorum queues** replicate via the **Raft** consensus algorithm across an odd number of nodes (3 or 5); a **majority** must persist a message before it's confirmed. Always durable. This is the **modern default** for HA.
- **Streams** are a replayable, non-destructive log (Kafka-like) — use when many consumers each need the full data or you need replay.

> [!warning]
> **Classic mirrored queues are removed in RabbitMQ 4.0** (deprecated since 2021). Recommending `ha-mode`/queue mirroring signals outdated knowledge — the answer today is **quorum queues** (or streams).

**Resources:** [RabbitMQ — Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) | [RabbitMQ — Streams](https://www.rabbitmq.com/docs/streams)

---

## Quick Code — NestJS Producer & Consumer
🟡 Medium

Minimal shape of publish + consume. `emit` = fire-and-forget event; `send` = request-reply (RPC).

```typescript
// producer (service)
this.client.emit('order_created', { orderId: '1' });                        // no response
const user = await firstValueFrom(this.client.send('get_user', { id: 1 })); // waits for reply
```

```typescript
// consumer (controller) — manual ack
@EventPattern('order_created')                       // event, no reply
async handle(@Payload() data: any, @Ctx() ctx: RmqContext) {
  const ch = ctx.getChannelRef();
  const msg = ctx.getMessage();
  try { await this.process(data); ch.ack(msg); }     // ack AFTER success
  catch { ch.nack(msg, false, false); }              // fail → DLX, no requeue
}

@MessagePattern('get_user')                          // RPC, returns the reply
getUser(@Payload() d: { id: number }) { return this.users.find(d.id); }
```

- `emit` + `@EventPattern` → event (fire-and-forget). `send` + `@MessagePattern` → RPC (waits).
- Full multi-service setup (modules, main.ts, saga) in [[architecture#RabbitMQ in NestJS — Practical Implementation]].

**Resources:** [NestJS — RabbitMQ Microservices](https://docs.nestjs.com/microservices/rabbitmq) | [amqplib docs](https://amqp-node.github.io/amqplib/)

---

## RabbitMQ vs Kafka
🔴 High priority

> **RabbitMQ is a smart broker with dumb consumers. Kafka is a dumb broker with smart consumers.**

| | RabbitMQ | Kafka |
|---|---|---|
| Model | Broker (queues + exchanges) | Distributed log |
| Delivery | **Push** to consumers | **Pull** by consumers |
| Retention | Deleted after ack | Retained, **replayable** |
| Ordering | Per-queue | Per-partition |
| Routing | Rich (topic/fanout/headers) | Minimal (topic + partition key) |
| Throughput | High (tens of thousands/s) | Very high (millions/s) |
| Use case | Task queues, RPC, complex routing | Event streaming, replay, pipelines |

> [!tip]
> Decision rule: **"Is this data a task to be done once, or an event to be remembered and possibly replayed?"** Task → RabbitMQ. Event log / replay / huge fan-out → Kafka (or a RabbitMQ **stream** to stay on one broker).

**Resources:** [CloudAMQP — When to Use RabbitMQ or Kafka](https://www.cloudamqp.com/blog/when-to-use-rabbitmq-or-apache-kafka.html) | [RabbitMQ — Streams](https://www.rabbitmq.com/docs/streams)

---

## Monitoring & Flow Control
🟡 Medium

**The question:** How do you know RabbitMQ is healthy, and what is back-pressure?

- **What to watch** (Management UI on port **15672**, or Prometheus + Grafana): **queue depth** (`messages_ready` growing = consumers can't keep up), **unacked** count (piling up = a consumer that never acks), consumer count, redelivery rate.
- **Flow control / back-pressure:** when a node crosses its **memory** (`vm_memory_high_watermark`) or **free-disk** (`disk_free_limit`) threshold, RabbitMQ **blocks publishers** to protect itself. "Publishers hanging" is usually an alarm, not a bug.

> [!tip]
> Golden rule: **keep queues shallow.** RabbitMQ is optimized for messages flowing through, not for being a database — a healthy queue sits near empty.

**Resources:** [RabbitMQ — Monitoring](https://www.rabbitmq.com/docs/monitoring) | [RabbitMQ — Production Checklist](https://www.rabbitmq.com/docs/production-checklist)

---

## Priority, Delayed Messages & vhosts
🟡 Medium

Smaller features that still show up as follow-ups.

- **Priority queues** — declare with `x-max-priority` (keep it small, e.g. 1–10) and publish with a `priority` property. Higher-priority messages jump ahead of lower ones **already waiting** in the queue. Caveat: it only helps when messages are actually queued up — with a low prefetch and idle consumers there's nothing to reorder.
- **Delayed messages** — deliver after a delay, two ways: the native **TTL + DLX** bounce (message waits out a TTL in a consumer-less queue, then dead-letters onward — see [[#Dead Letter Exchange & Retry]]), or the **`rabbitmq_delayed_message_exchange` plugin** — publish to a delayed exchange with an `x-delay` header (ms). The plugin is cleaner for arbitrary per-message delays.
- **Virtual hosts (vhosts)** — a logical namespace inside one broker: its own exchanges, queues, bindings, users, and permissions, fully isolated. Used for **multi-tenancy** and **env separation** (`dev` / `staging` / `prod`). Default vhost is `/`; it's the last, URL-encoded segment of the URI: `amqp://user:pass@host:5672/my_vhost`.

**Resources:** [RabbitMQ — Priority Queue Support](https://www.rabbitmq.com/docs/priority) | [RabbitMQ — Virtual Hosts](https://www.rabbitmq.com/docs/vhosts)
