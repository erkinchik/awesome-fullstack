> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Конкурентность]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Concurrency & Parallelism — CS Core

> [!important]
> The buggiest, hardest-to-reproduce code you'll ever write lives here — the bugs that vanish the moment you add a `console.log`. This file is the layer above [[operating-systems#Process vs thread|threads]]: what actually goes wrong when things happen at the same time, and the tricks for keeping your sanity.

> **Related:** [[operating-systems]] | [[how-code-runs]] | [[_Справочник/frontend/JavaScript Runtime/Event Loop in JS|Event Loop]] | [[_Справочник/backend/functional-programming|FP]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Concurrency vs parallelism]] | 🔴 High |
| 2 | [[#Race conditions]] | 🔴 High |
| 3 | [[#Mutex, semaphore, and atomics]] | 🔴 High |
| 4 | [[#Deadlock, livelock, starvation]] | 🟡 Medium |
| 5 | [[#Concurrency models]] | 🟡 Medium |
| 6 | [[#Dining philosophers]] | 🟢 Easy |

---

## Concurrency vs parallelism
🔴 High

People use these interchangeably; they're not the same, and interviewers love the trap.

Picture a kitchen:
- **Concurrency** — *one* chef juggling three dishes on one stove, switching between them. Lots of things *in progress*, but only one thing happening at any instant. Works fine on a single CPU core.
- **Parallelism** — *three* chefs, three stoves, all cooking at once. Actually simultaneous. Needs multiple cores.

Rob Pike's line nails it: *"Concurrency is about **dealing** with lots of things at once. Parallelism is about **doing** lots of things at once."* Node's event loop is concurrent (one chef, very fast) but not parallel.

---

## Race conditions
🔴 High

A **race condition** is when the answer depends on *who gets there first* — and you never guaranteed an order.

The textbook case: two threads both run `count++` on a shared counter.

```
count++ is secretly three steps:
  1. read count      → both read 5
  2. add 1           → both compute 6
  3. write it back   → both write 6   ← should be 7!
```

`++` isn't one action; it's read-modify-write. Interleave two of them badly and one update just... vanishes. Both threads think they added, but only one did.

> [!tip]
> These are *heisenbugs*: add a log and the timing shifts and the bug hides. You can't reliably debug your way out — you design your way out, by **not sharing mutable state** in the first place, or guarding it (next section).

---

## Mutex, semaphore, and atomics
🔴 High

The tools for taming shared state:

- **Mutex** — a key to a single bathroom. One person inside at a time; you lock on the way in, unlock on the way out. Forget to unlock (or crash mid-way) → everyone waits forever.
- **Semaphore** — a bowl of N keys. Lets *up to N* people in at once. Great for "max 10 database connections." (A mutex is basically a semaphore with one key.)
- **Atomic operation** — a single step the hardware promises can't be interrupted. An atomic `count++` can't be split into the three racy steps above, so no update gets lost. The building block for lock-free code.

| Tool | Lets in | Classic use |
|------|---------|-------------|
| Mutex | 1 | protect a critical section |
| Semaphore | N | limit a resource pool |
| Atomic | — (single op) | counters, flags |

> [!tip]
> Common interview question — **mutex vs semaphore?** A mutex has an *owner* (only whoever locked it can unlock it) and means exclusion; a semaphore is just a *counter* of available slots with no owner. Different jobs.

---

## Deadlock, livelock, starvation
🟡 Medium

Three ways concurrent code can get stuck (deadlock detail lives in [[operating-systems#Deadlocks]]):

- **Deadlock** — everyone frozen, each waiting on someone else. *Two people stuck in a doorway.*
- **Livelock** — everyone *busy* but nobody progressing. *Two people in a hallway, both step left, both step right, forever.* Not frozen — just useless.
- **Starvation** — one unlucky thread never gets a turn because greedier ones keep cutting in line.

---

## Concurrency models
🟡 Medium

Different languages pick different ways to avoid the "two housemates, one knife" problem:

- **Threads + locks** (Java, C++) — fast and flexible, but every race/deadlock risk above is yours to manage.
- **Event loop** (JavaScript, Python asyncio) — one thread, tasks politely take turns and yield on I/O. No shared-memory races — but one greedy task freezes everything. See [[_Справочник/frontend/JavaScript Runtime/Event Loop in JS|Event Loop]].
- **Actor model** (Erlang, Elixir) — isolated actors that own their state and only send each other **messages**. No shared memory, no locks. Powers systems with legendary uptime.
- **Channels / CSP** (Go) — goroutines hand values to each other down pipes: *"don't communicate by sharing memory; share memory by communicating."*

> [!tip]
> Notice the pattern in the *safe* ones — actors, channels, event loop — they all **avoid shared mutable state**. That's the whole lesson of decades of concurrency pain: shared mutable state is the enemy; messages and immutability are the escape. Ties neatly to [[_Справочник/backend/functional-programming|functional programming]].

---

## Dining philosophers
🟢 Easy

Five philosophers around a table, a single fork between each pair, each needs *both* neighboring forks to eat. Everyone grabs their left fork at once, reaches for the right… and there isn't one. All five starve. That's a deadlock, dressed up.

The famous fixes are just the deadlock cures in costume:
- **Order the forks** — always pick up the lower-numbered fork first (kills the circular wait).
- **Add a bouncer** — only let 4 philosophers reach at a time, so at least one can always eat.

> [!tip]
> If someone asks you to "solve dining philosophers," they really mean "show me you can break a circular wait." Lead with fork ordering and you've answered it.

---

## Sources & further reading
- [Concurrency is not Parallelism — Rob Pike (short, classic talk)](https://go.dev/blog/waza-talk)
- [Concurrency vs Parallelism: A Simplified Explanation (kitchen analogy)](https://dynamogeeks.com/blog/concurrency-vs-parallelism-a-simplified-explanation)
- [Issues in Concurrent Systems — races, deadlocks, in plain terms (Medium)](https://medium.com/@jess.torres_/issues-in-concurrent-systems-649bd33f19e8)
