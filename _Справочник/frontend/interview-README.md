> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Frontend]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Frontend Interview Prep — Index & Study Planner

> **Master index for all frontend interview preparation files.**
> Last updated: 2026-03-21

---

## Table of Contents

| # | Section |
|---|---------|
| 1 | [[#All Interview Prep Files\|All Interview Prep Files]] |
| 2 | [[#Total Question Count\|Total Question Count]] |
| 3 | [[#Difficulty Breakdown\|Difficulty Breakdown]] |
| 4 | [[#Top 10 Must-Know Topics\|Top 10 Must-Know Topics]] |
| 5 | [[#Priority-Based Study Plan\|Priority-Based Study Plan]] |
| 6 | [[#7-Day Study Plan\|7-Day Study Plan]] |
| 7 | [[#3-Day Study Plan\|3-Day Study Plan]] |
| 8 | [[#1-Day Study Plan\|1-Day Study Plan]] |
| 9 | [[#Quick-Reference Cheat Sheet\|Quick-Reference Cheat Sheet]] |

---

## All Interview Prep Files

| File | Topic Areas | Questions |
|---|---|---|
| [[interview-architecture]] | Architecture, Functional Programming, Algorithms | 17 |
| [[interview-testing-quality]] | Testing, Code Quality, Git | 19 |
| [[interview-general]] | Security, Agile, Database | 6 |

**Total: 42 questions across 3 files.**

---

## Total Question Count

### [[interview-architecture]] — 17 questions

**Architecture (9)**
| # | Topic | Difficulty |
|---|---|---|
| 1 | Microfrontends | 🔴 Hard |
| 2 | SOLID Principles | 🔴 Hard |
| 3 | OOP Principles | 🟡 Medium |
| 4 | Feature-Sliced Design | 🔴 Hard |
| 5 | Design Patterns: Observer, Singleton, Factory | 🔴 Hard |
| 6 | Atomic Design | 🟡 Medium |
| 7 | Modular Architecture | 🟡 Medium |
| 8 | Architecture Antipatterns (Big Ball of Mud) | 🟡 Medium |
| 9 | MVC vs MVVM | 🔴 Hard |

**Functional Programming (5)**
| # | Topic | Difficulty |
|---|---|---|
| 10 | Pure Functions | 🟡 Medium |
| 11 | Immutability | 🟡 Medium |
| 12 | First-Class Functions | 🔴 Hard |
| 13 | Currying | 🟡 Medium |
| 14 | Function Composition | 🟢 Easy |

**Algorithms (3)**
| # | Topic | Difficulty |
|---|---|---|
| 15 | Big O Notation | 🔴 Hard |
| 16 | Big O for Common Algorithms | 🟡 Medium |
| 17 | Data Structures | 🔴 Hard |

---

### [[interview-testing-quality]] — 19 questions

**Testing (5)**
| # | Topic | Difficulty |
|---|---|---|
| 1 | Testing Pyramid | 🔴 Hard |
| 2 | Unit Testing | 🟡 Medium |
| 3 | Integration Testing | 🟡 Medium |
| 4 | White vs Black vs Gray Box Testing | 🟡 Medium |
| 5 | Smoke Testing | 🟡 Medium |

**Code Quality (8)**
| # | Topic | Difficulty |
|---|---|---|
| 6 | Style Guides (Airbnb) | 🟡 Medium |
| 7 | CI/CD | 🔴 Hard |
| 8 | DRY Principle | 🟡 Medium |
| 9 | KISS Principle | 🟡 Medium |
| 10 | SOLID | 🔴 Hard |
| 11 | YAGNI | 🟡 Medium |
| 12 | Design Patterns (Factory, Singleton, Observer) | 🔴 Hard |
| 13 | Clean Code: Git Hooks, ESLint, Prettier, SonarLint | 🟡 Medium |

**Git (6)**
| # | Topic | Difficulty |
|---|---|---|
| 14 | GitFlow Branching Strategy | 🟡 Medium |
| 15 | Trunk-Based Development | 🔴 Hard |
| 16 | Git Rebase vs Merge | 🟡 Medium |
| 17 | Git Cherry Pick | 🟡 Medium |
| 18 | Git Fetch vs Git Pull | 🟡 Medium |
| 19 | Why Husky is Useful | 🟡 Medium |

---

### [[interview-general]] — 6 questions

| # | Topic | Difficulty |
|---|---|---|
| 1 | Security Vulnerabilities Overview (OWASP) | 🟡 Medium |
| 2 | Content Security Policy (CSP) | 🔴 Hard |
| 3 | CSRF | 🟡 Medium |
| 4 | XSS | 🔴 Hard |
| 5 | Agile / Scrum Methodology | 🟡 Medium |
| 6 | DB: Index and Composite Index | 🟡 Medium |

---

## Difficulty Breakdown

| Difficulty | Count | Percentage |
|---|---|---|
| 🟢 Easy | 1 | 2% |
| 🟡 Medium | 27 | 64% |
| 🔴 Hard | 14 | 33% |
| **Total** | **42** | **100%** |

### Hard topics by file

**[[interview-architecture]]** (7 hard topics)
- Microfrontends, SOLID, Feature-Sliced Design, Design Patterns, MVC vs MVVM, First-Class Functions, Big O Notation, Data Structures

**[[interview-testing-quality]]** (5 hard topics)
- Testing Pyramid, CI/CD, SOLID (cross-ref), Design Patterns (cross-ref), Trunk-Based Development

**[[interview-general]]** (2 hard topics)
- CSP, XSS

---

## Top 10 Must-Know Topics

These are the most frequently asked, highest-signal topics that give the best return on study time. Master these first.

| Priority | Topic | Why it matters | File |
|---|---|---|---|
| 1 | **SOLID Principles** | Asked in almost every senior frontend interview | [[interview-architecture#2. SOLID Principles]] |
| 2 | **XSS** | Core security question; shows security awareness | [[interview-general#4. XSS — Cross-Site Scripting]] |
| 3 | **Testing Pyramid** | Signals engineering maturity | [[interview-testing-quality#1. Testing Pyramid]] |
| 4 | **Big O Notation** | Asked in all algorithm-leaning interviews | [[interview-architecture#15. Big O Notation]] |
| 5 | **Git Rebase vs Merge** | Practical daily tool; frequently asked | [[interview-testing-quality#16. Git Rebase vs Merge]] |
| 6 | **Design Patterns** | Observer, Singleton, Factory appear constantly | [[interview-architecture#5. Design Patterns — Observer, Singleton, Factory]] |
| 7 | **CI/CD** | Shows DevOps awareness; asked at mid/senior level | [[interview-testing-quality#7. CI/CD]] |
| 8 | **Microfrontends** | Hot topic for senior frontend roles | [[interview-architecture#1. Microfrontends]] |
| 9 | **CSRF** | Paired with XSS in security questions | [[interview-general#3. CSRF — Cross-Site Request Forgery]] |
| 10 | **Feature-Sliced Design** | Increasingly asked at companies with large frontends | [[interview-architecture#4. Feature-Sliced Design]] |

---

## Priority-Based Study Plan

### Tier 1 — Study First (High frequency + high signal)
These topics appear in most senior frontend interviews and have the highest impact on your rating.

- [ ] [[interview-architecture#2. SOLID Principles]] 🔴
- [ ] [[interview-architecture#5. Design Patterns — Observer, Singleton, Factory]] 🔴
- [ ] [[interview-architecture#15. Big O Notation]] 🔴
- [ ] [[interview-testing-quality#1. Testing Pyramid]] 🔴
- [ ] [[interview-testing-quality#7. CI/CD]] 🔴
- [ ] [[interview-general#4. XSS — Cross-Site Scripting]] 🔴
- [ ] [[interview-general#3. CSRF — Cross-Site Request Forgery]] 🟡

### Tier 2 — Study Second (Medium frequency, practical topics)
These come up regularly and demonstrate real-world experience.

- [ ] [[interview-architecture#1. Microfrontends]] 🔴
- [ ] [[interview-architecture#4. Feature-Sliced Design]] 🔴
- [ ] [[interview-architecture#9. MVC vs MVVM]] 🔴
- [ ] [[interview-architecture#17. Data Structures]] 🔴
- [ ] [[interview-testing-quality#15. Trunk-Based Development]] 🔴
- [ ] [[interview-testing-quality#2. Unit Testing]] 🟡
- [ ] [[interview-testing-quality#3. Integration Testing]] 🟡
- [ ] [[interview-testing-quality#16. Git Rebase vs Merge]] 🟡
- [ ] [[interview-general#2. Content Security Policy (CSP)]] 🔴

### Tier 3 — Study Third (Foundational, medium difficulty)
Good for rounding out your knowledge and answering follow-up questions.

- [ ] [[interview-architecture#3. OOP Principles]] 🟡
- [ ] [[interview-architecture#6. Atomic Design]] 🟡
- [ ] [[interview-architecture#7. Modular Architecture]] 🟡
- [ ] [[interview-architecture#8. Architecture Antipatterns — Big Ball of Mud]] 🟡
- [ ] [[interview-architecture#10. Pure Functions]] 🟡
- [ ] [[interview-architecture#11. Immutability]] 🟡
- [ ] [[interview-architecture#13. Currying]] 🟡
- [ ] [[interview-architecture#16. Big O Complexity for Common Algorithms]] 🟡
- [ ] [[interview-testing-quality#4. White vs Black vs Gray Box Testing]] 🟡
- [ ] [[interview-testing-quality#5. Smoke Testing]] 🟡
- [ ] [[interview-testing-quality#8. DRY Principle]] 🟡
- [ ] [[interview-testing-quality#9. KISS Principle]] 🟡
- [ ] [[interview-testing-quality#11. YAGNI]] 🟡
- [ ] [[interview-testing-quality#13. Clean Code Tools — Git Hooks, ESLint, Prettier, SonarLint]] 🟡
- [ ] [[interview-testing-quality#14. GitFlow Branching Strategy]] 🟡
- [ ] [[interview-testing-quality#17. Git Cherry Pick]] 🟡
- [ ] [[interview-testing-quality#18. Git Fetch vs Git Pull]] 🟡
- [ ] [[interview-testing-quality#19. Why Husky is Useful]] 🟡
- [ ] [[interview-general#1. Security Vulnerabilities Overview — OWASP]] 🟡
- [ ] [[interview-general#5. Agile / Scrum Methodology]] 🟡
- [ ] [[interview-general#6. DB Index and Composite Index]] 🟡

### Tier 4 — Polish (Rarely asked, but good to know)
- [ ] [[interview-architecture#12. First-Class Functions]] 🔴
- [ ] [[interview-architecture#14. Function Composition]] 🟢
- [ ] [[interview-testing-quality#6. Style Guides — Airbnb]] 🟡

---

## 7-Day Study Plan

> Goal: comprehensive coverage of all 42 topics in one week.

| Day | Focus | Topics | File |
|---|---|---|---|
| **Day 1** | Architecture Foundations | SOLID, OOP, MVC vs MVVM, Design Patterns | [[interview-architecture]] |
| **Day 2** | Frontend Architecture | Microfrontends, FSD, Atomic Design, Modular Architecture, Antipatterns | [[interview-architecture]] |
| **Day 3** | FP & Algorithms | Pure Functions, Immutability, First-Class Functions, Currying, Composition, Big O, Data Structures | [[interview-architecture]] |
| **Day 4** | Testing | Testing Pyramid, Unit, Integration, White/Black/Gray Box, Smoke Testing | [[interview-testing-quality]] |
| **Day 5** | Code Quality | Airbnb, CI/CD, DRY, KISS, YAGNI, Clean Code Tools | [[interview-testing-quality]] |
| **Day 6** | Git | GitFlow, Trunk-Based, Rebase vs Merge, Cherry Pick, Fetch vs Pull, Husky | [[interview-testing-quality]] |
| **Day 7** | Security, Agile, DB + Full Review | OWASP, CSP, CSRF, XSS, Scrum, DB Index + revisit weak areas | [[interview-general]] |

---

## 3-Day Study Plan

> Goal: cover the highest-priority topics when time is short.

### Day 1 — Architecture & Patterns (AM) + Algorithms (PM)
- [ ] SOLID Principles
- [ ] Design Patterns (Observer, Singleton, Factory)
- [ ] Microfrontends
- [ ] Feature-Sliced Design
- [ ] Big O Notation + Data Structures

### Day 2 — Testing & Quality (AM) + Git (PM)
- [ ] Testing Pyramid
- [ ] Unit Testing + Integration Testing
- [ ] CI/CD
- [ ] DRY, KISS, YAGNI
- [ ] Git Rebase vs Merge + Trunk-Based Development

### Day 3 — Security (AM) + Review & Mock Answers (PM)
- [ ] XSS (deep dive)
- [ ] CSRF
- [ ] CSP
- [ ] OWASP overview
- [ ] Agile / Scrum
- [ ] Practice out-loud answers for Top 10

---

## 1-Day Study Plan

> Goal: emergency cramming for a tomorrow interview. Focus on the highest-signal topics only.

### Morning (3 hours) — Architecture & Algorithms
- [ ] SOLID — know all 5 letters with one code example each
- [ ] Design Patterns — Observer, Singleton, Factory — one-liner + use case
- [ ] Big O — know O(1), O(n), O(n²), O(log n) with examples
- [ ] Microfrontends — what it is + Module Federation in one paragraph

### Afternoon (2 hours) — Testing & Git
- [ ] Testing Pyramid — 3-layer model + tool mapping
- [ ] Unit vs Integration test — know the difference with one example each
- [ ] Git Rebase vs Merge — when to use each
- [ ] CI/CD — define all three terms

### Evening (2 hours) — Security & Review
- [ ] XSS — 3 types + 3 defences
- [ ] CSRF — how it works + SameSite cookie fix
- [ ] Practice the "Interview Answer Template" hints out loud for each topic you studied
- [ ] Review your weakest 3 topics one more time

> [!tip] The Night Before
> Don't try to learn new topics the night before. Review the "Interview Answer Template" sections only — rehearse your answers out loud so they feel natural.

---

## Quick-Reference Cheat Sheet

### Architecture one-liners
| Topic | One-liner |
|---|---|
| **Microfrontends** | Split a monolith into independently deployable frontend units owned by separate teams |
| **SOLID** | S=one responsibility, O=extend don't modify, L=substitutable subtypes, I=small interfaces, D=depend on abstractions |
| **FSD** | 6 strict layers (app→pages→widgets→features→entities→shared); imports only flow downward |
| **Observer** | Publisher notifies many subscribers without knowing who they are |
| **Singleton** | One global instance; ES modules give you this for free |
| **Factory** | Centralised object creation; caller doesn't know which class is used |

### Testing one-liners
| Topic | One-liner |
|---|---|
| **Testing Pyramid** | Many unit (fast) → fewer integration → fewest E2E (slow) |
| **Unit test** | One function/component in complete isolation; mock all dependencies |
| **Integration test** | Multiple parts together; mock only the network layer (MSW) |
| **Smoke test** | Is the app alive after deployment? Covers only critical paths |

### Git one-liners
| Topic | One-liner |
|---|---|
| **Rebase** | Replay commits on top of another branch; linear history; never rebase shared branches |
| **Merge** | Create a merge commit; preserves branching context |
| **Cherry-pick** | Apply a specific commit to another branch; great for backporting hotfixes |
| **Fetch vs Pull** | Fetch: download only. Pull: fetch + merge/rebase |
| **Trunk-based** | Everyone commits to main daily; feature flags hide incomplete work |

### Security one-liners
| Topic | One-liner |
|---|---|
| **XSS** | Injected JS runs in victim's browser; defend with textContent, DOMPurify, CSP, HttpOnly |
| **CSRF** | Malicious site triggers authenticated requests via the victim's cookies; defend with SameSite |
| **CSP** | HTTP header that whitelists sources for scripts, styles, images; primary XSS defence |
| **OWASP Top 10** | Industry-standard list of the 10 most critical web security risks |
