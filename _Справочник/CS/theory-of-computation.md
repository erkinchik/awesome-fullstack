> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Теория вычислений]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Theory of Computation — CS Core

> [!important]
> The greatest-hits of computer science theory: what computers *can't* do at all, and what they can't do *fast*. You'll rarely be asked this directly in a fullstack interview — but knowing the Halting Problem and P vs NP is the stuff that makes you sound like you actually studied CS, not just frameworks.

> **Related:** [[_Справочник/DSA/algorithms|algorithms]] | [[_Справочник/DSA/strings-arrays|strings & arrays]] | [[computer-architecture]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Finite automata and regex]] | 🟡 Medium |
| 2 | [[#Turing machines]] | 🟢 Easy |
| 3 | [[#The Halting Problem]] | 🟢 Easy |
| 4 | [[#P and NP]] | 🔴 High |
| 5 | [[#NP-complete and NP-hard]] | 🟡 Medium |
| 6 | [[#P vs NP — the million-dollar question]] | 🟢 Easy |

---

## Finite automata and regex
🟡 Medium

The simplest possible "computer": a thing with a fixed set of states that flips between them as it reads input, remembering **nothing** except which state it's in. That's a **finite state machine** — and it's exactly as powerful as a **regular expression**. A regex *is* one of these.

Because it has no memory to speak of, it literally **cannot count** or track nesting. That's the real, provable reason you **can't parse HTML with regex** — nested tags need memory (a stack), and a finite machine doesn't have one.

> [!tip]
> The legendary Stack Overflow "you can't parse HTML with regex" rant isn't an opinion — it's a theorem. Regex handles "flat" patterns; nested structure needs a real parser. Different tiers of power (the Chomsky hierarchy).

---

## Turing machines
🟢 Easy

A **Turing machine** is a deliberately dumb imaginary computer: an endless paper tape, a head that reads/writes one symbol and shuffles left or right, and a little rulebook. That's it. And yet — it can compute *anything that can be computed at all*.

- The **Church–Turing thesis**: if something is computable, this toy machine can compute it. Your laptop, for all its power, can't solve a single problem a Turing machine couldn't (given enough tape and time).
- **"Turing-complete"** means a system is powerful enough to imitate one — which turns out to be *almost everything*: every real programming language, but also SQL, spreadsheets, and even some video games.

---

## The Halting Problem
🟢 Easy

Some problems can **never** be solved by any program, no matter how clever or fast. The founding example (Turing, 1936):

> Can you write a function `willItHalt(program, input)` that tells you whether that program eventually stops, or loops forever?

**No — and it's provably impossible.** The proof is a gorgeous trap: *if* `willItHalt` existed, you could build a program that asks it about **itself** and then does the **opposite** of whatever it predicts. Predicts "halts"? It loops. Predicts "loops"? It halts. Contradiction — so the function can't exist.

> [!tip]
> This isn't just trivia. It's *why* no tool can catch every infinite loop, no analyzer can prove every program correct, and antivirus can't perfectly detect all malware by behavior. A shocking number of "can we automatically check X about any program?" questions secretly reduce to this and are therefore impossible.

---

## P and NP
🔴 High

Beyond "can we solve it," there's "can we solve it *before the heat death of the universe*." Problems get sorted by how their difficulty grows with input size:

- **P** — solvable in a *reasonable* (polynomial) amount of time. The "easy," practical problems: sorting, searching, shortest path.
- **NP** — problems where, even if *finding* the answer seems to need checking astronomically many options, **checking a given answer is fast**.

The whole idea in one image: a **Sudoku** puzzle. Filling it in from scratch is hard; *checking* a finished grid is trivial. NP is the gap between **verifying** (easy) and **finding** (maybe brutally hard).

> [!tip]
> Ties straight to [[_Справочник/DSA/algorithms|Big-O]]: the reason brute-force problems (try every combination) explode is that they're searching an exponential haystack with no known shortcut.

---

## NP-complete and NP-hard
🟡 Medium

Inside NP live the *hardest* problems, and they have a wild property: they're all secretly **the same problem in disguise**. Solve any one of them quickly and you've solved *all* of them quickly.

- **NP-complete** — the hardest problems in NP, all convertible into each other: the Traveling Salesman, scheduling, packing a knapsack, Sudoku at scale.
- **NP-hard** — at least as hard, but maybe not even checkable quickly.

> [!tip]
> **Why this earns you money:** when you recognize your task is NP-complete (routing, scheduling, seating, packing), stop hunting for a perfect fast algorithm — there almost certainly isn't one. Switch to *good-enough* heuristics or approximation. Spotting "oh, this is NP-complete" is a senior move.

---

## P vs NP — the million-dollar question
🟢 Easy

**Does P = NP?** In plain words: if an answer is *easy to check*, is it also *easy to find*?

- It's an official **Millennium Prize Problem** — literally **$1,000,000** for a proof either way. Open since 1971.
- Almost everyone bets **P ≠ NP** (some things really are harder to solve than to check), but nobody's proven it.
- The stakes are huge: if P = NP, then finding is as easy as checking — which would **break most modern encryption** (it relies on certain problems being easy to check but hard to solve).

> [!tip]
> Your one-liner: *"P is problems you can solve fast; NP is problems you can check fast. P vs NP asks if those are secretly the same — and the fact that we don't know is why your passwords are still safe."*

---

## Sources & further reading
- [Turing & The Halting Problem — Computerphile (video)](https://www.youtube.com/watch?v=macM_MtS_w4)
- [Turing Machines Explained — Computerphile (video)](https://www.youtube.com/watch?v=dNRDvLACg5Q)
- [P vs NP: A Crucial Open Problem — Science4All (accessible write-up)](http://www.science4all.org/article/pnp/)
- [P vs NP on TV — Computerphile (fun one, with Simon Singh)](https://www.youtube.com/watch?v=dJUEkjxylBw)
