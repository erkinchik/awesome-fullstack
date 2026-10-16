> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Архитектура компьютера]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Computer Architecture — CS Core

> [!important]
> One idea runs this whole file: **your CPU is a race car stuck in traffic.** It can do billions of calculations a second, but it spends most of its life *waiting for data to show up from memory*. Get that, and half of "why is my code slow?" answers itself.

> **Related:** [[operating-systems]] | [[concurrency-parallelism]] | [[how-code-runs]] | [[data-structures|DSA: data structures]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#How a CPU runs code]] | 🔴 High |
| 2 | [[#The memory hierarchy]] | 🔴 High |
| 3 | [[#Caches and cache lines]] | 🔴 High |
| 4 | [[#Cache locality — why arrays beat linked lists]] | 🔴 High |
| 5 | [[#Stack vs heap]] | 🔴 High |

---

## How a CPU runs code
🔴 High

Deep down, a CPU repeats one boring loop billions of times a second:

> **fetch** the next instruction → **decode** what it means → **execute** it → repeat.

Picture a very fast, very literal cook reading a recipe one line at a time: "add flour" (fetch), "that means the bag on the shelf" (decode), grabs it (execute), next line.

Three names worth knowing:
- **Registers** — a handful of tiny slots *inside* the CPU where the actual work happens. Fastest storage that exists. Think the cook's two hands: whatever they're holding *right now*.
- **Program counter** — a bookmark pointing at the next instruction. An `if` or a loop just moves the bookmark.
- **Clock** — 1 GHz = a billion of these steps per second.

> [!tip]
> Modern CPUs cheat to go faster: they work on several instructions at once and even **guess** which way an `if` will go before it's decided. Guess wrong and they throw the work away and restart (~15 wasted steps). That's why tight, predictable loops quietly beat clever branchy code.

---

## The memory hierarchy
🔴 High

Memory is a pyramid: the faster it is, the less of it you can afford. Rough numbers (memorize the *ratios*, not the digits):

| Where | Size | Speed | In "human" terms |
|-------|------|-------|------------------|
| Registers | bytes | instant | you already have it in hand |
| L1 cache | ~64 KB | ~1 ns | grab from your desk |
| L2 / L3 cache | ~1–32 MB | ~4–15 ns | walk to the shelf |
| RAM | GBs | ~100 ns | walk to another room |
| SSD | TBs | ~100 µs | drive across town |
| Network | — | ms+ | mail a letter |

The one fact to keep: **RAM is ~100× slower than the CPU's own cache.** The CPU is almost never limited by *math* — it's limited by *waiting for data*. People call it the "memory wall," and nearly all performance work is just moving data up this table.

---

## Caches and cache lines
🔴 High

A **cache** is a small, fast copy of recently-used memory sitting right next to the CPU. When the CPU needs data:
- it's in cache → **hit** (fast), or
- it's not → **miss** (go fetch from slower memory, and wait).

Here's the part that changes how you write code: memory is loaded in **cache lines** — **64 bytes** on most x86 CPUs, **128 bytes** on Apple M-series — never one byte. Ask for a single 4-byte number and, with a 64-byte line, its ~15 neighbors come along for free.

So the real cost of reading memory is about **where** it lives, not how much you read within a line. Reading data that's already sitting next to data you just used is basically free.

---

## Cache locality — why arrays beat linked lists
🔴 High

The cache rewards two habits:
- **spatial** — you'll probably use data *next to* what you just used (the next array element),
- **temporal** — you'll probably reuse data you *just* used (a loop counter).

Now the classic showdown. An **array** and a **linked list** both take O(n) to walk — same Big-O — but in real life:

- **Array** — all elements sit back-to-back. Walking it pulls in whole cache lines and the CPU even *prefetches* the next ones. Flies.
- **Linked list** — every node is a separate blob scattered around memory. Each `node = node.next` is a fresh cache miss — a walk to another room, every single step. Same Big-O, often **10× slower**.

> [!tip]
> This is the famous "Big-O lies" lesson: Big-O counts operations but pretends they all cost the same. They don't. A "worse" contiguous algorithm routinely beats a "better" pointer-chasing one. Prefer arrays / typed arrays, walk memory in order, keep hot data small and together. (See [[data-structures]] for the theory side.)

---

## Stack vs heap
🔴 High

A running program keeps its data in two main places, and they behave completely differently.

**The stack** — a stack of paper. Call a function, drop a new sheet on top with its local variables; the function returns, toss the sheet. Automatic, instant, tidy — but small. Recurse too deep and you get a literal **stack overflow**.

**The heap** — a big warehouse for stuff that has to outlive the function that made it, or whose size you didn't know up front (objects, arrays, buffers). More flexible, but slower to hand out space, and it has to be cleaned up ([[how-code-runs#Garbage collection|garbage collection]] does this for you in JS).

> [!example] In JavaScript
> Objects, arrays and strings live on the heap — and so do variables captured by a closure (V8 moves them into a heap-allocated context). Only plain locals and small primitives may stay on the stack or in registers, and that's the engine's call, not yours. A variable holding an object holds an arrow (the reference) to the heap — that's *why* copying it copies the arrow, not the object it points at.

---

## Sources & further reading
- [Exploring How Cache Memory Really Works — Pikuma (friendly deep dive)](https://pikuma.com/blog/understanding-computer-cache)
- [CPU Cache Lines — with an interactive simulator (Abhik Sarkar)](https://www.abhik.ai/concepts/systems/cpu-cache-lines)
- [What Every Programmer Should Know About Memory, Part 1 — the readable retelling (dev.to)](https://dev.to/hamzahassanain0/what-every-programmer-should-know-about-memory-part-1-385e)
- [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841832)
