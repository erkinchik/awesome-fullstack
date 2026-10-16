> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Операционные системы]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Operating Systems — CS Core

> [!important]
> Your code never touches the hardware directly — the OS sits in the middle like a strict landlord, handing out CPU time and memory and stopping tenants from wrecking each other's rooms. Once that clicks, you get *why* Node has one event loop, *why* containers isolate, and *why* "just add more threads" isn't free.

> **Related:** [[concurrency-parallelism]] | [[computer-architecture]] | [[networking]] | [[_Справочник/backend/nodejs|Node.js]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Kernel vs user mode]] | 🔴 High |
| 2 | [[#System calls]] | 🔴 High |
| 3 | [[#Process vs thread]] | 🔴 High |
| 4 | [[#Context switching and scheduling]] | 🔴 High |
| 5 | [[#Virtual memory and paging]] | 🔴 High |
| 6 | [[#Deadlocks]] | 🔴 High |
| 7 | [[#fork, exec, and zombie processes]] | 🟢 Easy |

---

## Kernel vs user mode
🔴 High

The CPU runs in two modes, and the difference is the whole reason your buggy app can crash without taking the machine down:

- **Kernel mode** — full power. Touch any hardware, any memory. Only the OS core (the *kernel*) runs here.
- **User mode** — the padded room. Your app runs here and literally *cannot* touch hardware or another program's memory.

This isn't a rule the OS politely asks you to follow — it's enforced by the CPU itself. That's what makes isolation real.

---

## System calls
🔴 High

So how does your padded-room app ever *do* anything real — read a file, open a socket? It knocks on the kernel's door with a **system call**: "please do this privileged thing for me."

`read`, `write`, `open`, `socket`, `fork`… every one crosses from user mode into the kernel and back.

> [!tip]
> A syscall is *way* more expensive than a normal function call — it has to switch modes and back. That's why `console.log` in a hot loop is slow (each one is a syscall), and why fast servers try to make *few, big* syscalls instead of many tiny ones.

---

## Process vs thread
🔴 High

- **Process** — a program with its **own** private memory. Isolated. If it crashes, it crashes alone.
- **Thread** — a worker *inside* a process. Threads of the same process **share** the same memory (they each get their own stack, but the heap is common).

The analogy: a **process is a house**; **threads are people living in it**. Separate houses can't rifle through each other's stuff (safe, but talking between them is a hassle). Housemates share the kitchen — super convenient, until two of them grab the same knife at the same time.

| | Process | Thread |
|---|---------|--------|
| Memory | private | shared within the process |
| Cost to start | heavy | light |
| One crashes | others fine | can take the whole process down |
| Talking | slow (IPC) | fast (shared memory) — but needs locks |

> [!example] Why Node.js is single-threaded
> Node runs your JS on **one** thread with an [[_Справочник/frontend/JavaScript Runtime/Event Loop in JS|event loop]] exactly so you never hit "two housemates, one knife" bugs. Heavy I/O is quietly handed to a background pool, but *your* code never races itself. Want more cores? Run more *processes*, not shared-memory threads.

---

## Context switching and scheduling
🔴 High

You have way more threads than CPU cores, yet everything seems to run at once. The trick: the OS **scheduler** flips the CPU between threads dozens of times a second, too fast to notice — like a chess master playing 20 boards by walking down the row.

- **Context switch** — saving one thread's state and loading another's. Not free (~microseconds) *plus* the new thread's data isn't in cache yet, so it starts cold.
- **Preemptive** — the OS yanks the CPU away after a thread's turn (its "time slice"), so no thread can hog it.

> [!tip]
> Too many threads and the CPU spends more time *switching* than *working* — like the chess master sprinting between boards so fast he never makes a move. That's why thread pools are sized near the core count, and why async I/O (one thread, thousands of connections) often scales better.

---

## Virtual memory and paging
🔴 High

Every process is told a comforting lie: *"you have a huge, private, empty stretch of memory all to yourself, starting at address 0."* In reality the OS and CPU are secretly translating those fake addresses to wherever the data really sits in RAM.

- Programs use **virtual addresses**; the **MMU** chip maps them to **physical** RAM using **page tables**.
- Memory is handled in fixed **pages** (usually 4 KB).
- Not enough RAM? Idle pages get parked on disk (**swap**) and quietly loaded back when touched (a **page fault**).

Why this lie is genius:
- **Isolation** — process A literally can't name process B's memory.
- **It fits** — everyone's "private" memory can add up to more than you physically have.
- **Lazy** — a page only costs real RAM once you actually touch it.

---

## Deadlocks
🔴 High

A **deadlock** is two threads politely waiting for each other forever. A holds lock 1 and wants lock 2; B holds lock 2 and wants lock 1. Neither lets go. Frozen.

It's a narrow doorway where two people each step aside to let the other through — into the *same* spot — and get stuck. A deadlock needs **all four** of these (break any one and it can't happen):
1. a resource can't be shared,
2. you hold one thing while waiting for another,
3. nobody can be forced to let go,
4. a circular wait (A waits on B waits on A).

> [!tip]
> The easiest one to break in practice is #4: **always grab locks in the same order** everywhere. If everyone reaches for lock 1 before lock 2, you can't form a cycle. (More on cousins *livelock* and *starvation* in [[concurrency-parallelism]].)

---

## fork, exec, and zombie processes
🟢 Easy

The classic Unix way to launch a program is oddly two-step:
- **`fork()`** — clone yourself. You now have a near-identical child process. (Memory isn't really copied until someone writes to it — a lazy trick called copy-on-write.)
- **`exec()`** — the child throws away its cloned self and *becomes* the new program.

A **zombie** is a child that has finished but whose parent hasn't checked its exit code yet. It's dead but still takes up a slot in the process table until it's "reaped." Leak enough zombies and you run out of slots.

> [!tip]
> This is why in Docker your app runs as PID 1, and PID 1 is responsible for reaping zombies (or you use `--init` / `tini`). Skip it and dead child processes quietly pile up inside the container.

---

## Sources & further reading
- [Julia Evans — "virtual memory" (a one-page comic that just *gets* it)](https://wizardzines.com/comics/virtual-memory/)
- [Julia Evans — "containers are processes"](https://wizardzines.com/comics/containers-are-processes/)
- [Processes, Threads, and Virtual Memory — plain-English walkthrough (Medium)](https://medium.com/@iramjack8/processes-threads-and-virtual-memory-d5029e4e65dd)
- [Operating Systems: Three Easy Pieces — free, genuinely readable textbook](https://pages.cs.wisc.edu/~remzi/OSTEP/)
