> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Как выполняется код]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# How Code Runs — CS Core

> [!important]
> You write text. The CPU runs numbers. This file is the journey between them — compiling vs interpreting, the clever "JIT" trick that makes JavaScript surprisingly fast, and how the language cleans up memory for you. It demystifies "what does V8 actually *do* with my code?"

> **Related:** [[computer-architecture]] | [[operating-systems]] | [[data-representation]] | [[_Справочник/frontend/Tooling/Webpack|Webpack]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Compiled vs interpreted vs JIT]] | 🔴 High |
| 2 | [[#The compilation pipeline]] | 🟡 Medium |
| 3 | [[#Bytecode and virtual machines]] | 🟡 Medium |
| 4 | [[#JIT — how V8 makes JS fast]] | 🟡 Medium |
| 5 | [[#Garbage collection]] | 🔴 High |
| 6 | [[#Compiling vs transpiling vs bundling]] | 🟢 Easy |

---

## Compiled vs interpreted vs JIT
🔴 High

Three ways your source becomes something that runs:

- **Compiled (ahead of time)** — translate the *whole* program to machine code before running it, like translating a book cover-to-cover before anyone reads it. Fast to run, catches errors early. C, Rust, Go.
- **Interpreted** — read and run it line by line, like a live translator speaking as someone talks. Flexible, slower, errors pop up at runtime. Classic Python, Ruby.
- **JIT (just in time)** — start by interpreting, watch which parts run *a lot*, then compile just those hot parts to fast machine code *while the program runs*. Best of both. JavaScript, Java, C#.

> [!tip]
> "Is JavaScript compiled or interpreted?" — **both.** It starts interpreted (fast to boot), then compiles the hot paths on the fly. The old "JS is interpreted" line is a decade out of date.

---

## The compilation pipeline
🟡 Medium

However it runs, source goes through the same assembly line:

1. **Lexing** — chop text into tokens (`const`, `x`, `=`, `5`).
2. **Parsing** — arrange tokens into a tree (the **AST**) that captures the structure. Syntax errors show up here.
3. **Analysis** — type-checking, "is this variable even defined?"
4. **Optimize + generate** — clean it up and emit the target (machine code or bytecode).
5. **Linking** — stitch your code together with the libraries it uses into the final thing.

> [!tip]
> The **AST** is the star for web devs — it's the tree that Babel, TypeScript, ESLint, and Prettier all operate on. The key mindset: *your tools see code as a tree, not as text.*

---

## Bytecode and virtual machines
🟡 Medium

Lots of languages don't compile to *machine* code — they compile to **bytecode**, instructions for a fake "software CPU" called a **virtual machine**.

- Java → JVM, C# → .NET CLR, Python → CPython VM, JavaScript → V8's bytecode.

Why bother? **"Compile once, run anywhere."** The bytecode doesn't care about your OS or chip — the VM handles those differences (and adds niceties like garbage collection and JIT on top).

---

## JIT — how V8 makes JS fast
🟡 Medium

V8 (Chrome, Node) is the poster child. Roughly:

1. Parse your JS into bytecode and start running it immediately (**Ignition**) — fast startup.
2. **Watch it run.** Which functions are called constantly? What types flow through them?
3. Recompile the hot ones into optimized machine code (**TurboFan**), making bets like "this function always gets numbers."
4. If a bet breaks — you suddenly pass a string — V8 **bails out** to the slow path.

> [!tip]
> This is *why* consistent shapes matter for performance. If a function always sees the same kind of object, V8 optimizes hard. Feed it wildly different types and it keeps bailing out. Practical rule: don't keep adding/removing properties on hot objects, and don't mix types through the same function.

---

## Garbage collection
🔴 High

In JS/Java/Python you never `free()` memory — a **garbage collector** finds objects you can't reach anymore and reclaims them. How it decides what's garbage:

- **Reference counting** — count how many things point at each object; hits zero → free it. Simple, but trips on **cycles** (A points to B, B points to A, count never hits zero).
- **Mark-and-sweep** — start from the "roots" (variables in scope), **mark** everything you can reach, then **sweep** away the rest. Handles cycles. What V8 and the JVM actually do.
- **Generational** — built on the observation that *most objects die young*. Keep a small "nursery" that's collected often and cheaply; the survivors graduate to an older area that's collected rarely.

> [!tip]
> **Leaks still happen with a GC** — not from forgetting to free, but from *accidentally keeping references*: a global array that only grows, a forgotten event listener, a closure holding onto something huge. "Reachable but useless" is a leak the GC can't save you from.

---

## Compiling vs transpiling vs bundling
🟢 Easy

Three web-dev words that get mixed up:

- **Compiling** — source → something *lower-level* (C → machine code).
- **Transpiling** — source → *same-level* different source (TypeScript → JavaScript, modern JS → old JS, Sass → CSS).
- **Bundling** — mashing many files into a few for the browser, following the `import`s (Webpack, Vite, esbuild) — usually with **minifying** (strip whitespace) and **tree-shaking** (drop unused code).

> [!tip]
> Your `.ts` files get **transpiled** (by tsc/esbuild) *and* **bundled** — two separate jobs your toolchain does in one go. See [[_Справочник/frontend/Tooling/Webpack|Webpack]].

---

## Sources & further reading
- [A Crash Course in JIT Compilers — Lin Clark, Mozilla Hacks (illustrated, superb)](https://hacks.mozilla.org/2017/02/a-crash-course-in-just-in-time-jit-compilers/)
- [How the V8 engine & JIT actually work — Medium walkthrough](https://medium.com/@minhaz217/lets-understand-the-javascript-just-in-time-compiler-jit-and-how-the-v8-engine-works-ff6276d131a1)
- [Crafting Interpreters — Bob Nystrom (free, and genuinely fun to read)](https://craftinginterpreters.com/)
