> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 CS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Computer Science Core — Index

> [!important]
> The fundamentals *underneath* the day-to-day stack — how the machine, OS, network, and your code actually work. This section deliberately does **not** re-cover algorithms/data structures (see [[_Справочник/DSA/README|DSA]]), system architecture ([[_Справочник/backend/architecture|architecture]]), or the browser ([[_Справочник/frontend/Frontend Table of Contents|frontend]]). It fills the layer below them: the "why" that makes senior engineers sound senior.

---

## Files in This Section

| File | Topics | Why it matters |
|------|--------|----------------|
| [[computer-architecture]] | CPU, memory hierarchy, caches, stack vs heap, cache locality | Explains *why* code is fast or slow |
| [[operating-systems]] | Processes/threads, scheduling, virtual memory, syscalls, deadlocks | The runtime your process lives in |
| [[concurrency-parallelism]] | Race conditions, locks, atomicity, concurrency models | The hardest bugs live here |
| [[networking]] | OSI/TCP-IP, IP/ports, TCP vs UDP, handshake, NAT | Under every request you make |
| [[data-representation]] | Binary, two's complement, IEEE 754, Unicode/UTF-8, endianness | Why `0.1 + 0.2 !== 0.3` |
| [[how-code-runs]] | Compiled vs interpreted, JIT, bytecode, garbage collection | How your source becomes execution |
| [[theory-of-computation]] | Automata, Turing machines, halting problem, P vs NP | The famous ideas worth knowing |
| [[distributed-systems]] | Consistency, replication, partitioning, consensus, quorums | Many machines pretending to be one |

---

## Priority Breakdown

### 🔴 Know These Cold
- Memory hierarchy + cache locality (why arrays beat linked lists in practice)
- Stack vs heap
- Process vs thread + context switching
- Virtual memory / paging
- Race conditions, mutex vs semaphore, deadlock (4 Coffman conditions)
- TCP vs UDP + the 3-way handshake
- Two's complement + IEEE 754 floating point
- Compiled vs interpreted vs JIT + garbage collection basics
- Consistency models (strong vs eventual), replication, consistent hashing

### 🟡 Good to Have
- Concurrency models (threads / async / actor / CSP)
- Virtual machines & bytecode (JVM, V8)
- NAT, congestion control
- Unicode vs UTF-8 encoding details
- Consensus (Raft), quorums (W + R > N)

### 🟢 Easy — Nice to Know
- The Halting Problem
- P vs NP (the million-dollar question)
- Endianness, dining philosophers, TCP head-of-line blocking

---

> [!tip]
> **How to use this section:** these topics rarely come up as *direct* interview questions in fullstack roles — but they're the difference between "I use `Array.map`" and "I know why a contiguous array is cache-friendly and a linked list isn't." Read for depth, not for memorization.
