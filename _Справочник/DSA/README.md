> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Алгоритмы]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# DSA Interview Prep — Index

> **Last updated:** 2026-03-23 | **Total tasks:** 121

---

## Table of Contents

1. [[#Overview]]
2. [[#Patterns Cheat Sheet]]
3. [[#Big O Quick Reference]]
4. [[#Study Plan]]
5. [[#Top 20 Must-Know Tasks]]
6. [[#Interview Day Checklist]]

---

## Overview

| File | Topics | Tasks | 🟢 Easy | 🟡 Medium | 🔴 Hard |
|------|--------|-------|---------|-----------|---------|
| [[strings-arrays]] | String manipulation, array ops, binary search, two pointers, sorting | 49 | 14 | 25 | 10 |
| [[data-structures]] | Hash tables, stacks, queues, trees, graphs, linked lists | 28 | 8 | 14 | 6 |
| [[algorithms]] | Recursion, DP, binary search, math algorithms | 11 | 2 | 6 | 3 |
| [[async-javascript]] | Promise puzzles, output prediction, React async patterns | 13 | 5 | 6 | 2 |
| [[real-interview]] | Debounce, reduce, code review, actual frontend tasks | 12 | 3 | 7 | 2 |
| [[sql-and-system-design]] | SQL queries, system design resources | 8 | 3 | 3 | 2 |
| **Total** | | **121** | **35** | **61** | **25** |

---

## Patterns Cheat Sheet

> [!tip] When to reach for which pattern
> Use this as a first-pass decision tree before writing any code.

| Pattern | When to use | Key trick |
|---------|-------------|-----------|
| **Hash Table** | Need O(1) lookup, frequency count, or "seen before" check | Store `value → index` or `value → count`; check complement before inserting |
| **Two Pointers** | Sorted array, pair/triplet sum, remove duplicates, palindrome | Start at opposite ends or same end; advance the pointer that moves you toward the goal |
| **Sliding Window** | Max/min subarray of fixed or variable length, substring with constraint | Expand right, shrink left when constraint is violated; track window state incrementally |
| **Binary Search** | Sorted input or monotonic condition; "find minimum that satisfies X" | Use `lo + Math.floor((hi - lo) / 2)`; decide which half to discard, not just where target is |
| **DFS** | Tree/graph traversal, path existence, connected components, backtracking | Use recursion stack or explicit stack; mark visited before recursing |
| **BFS** | Shortest path in unweighted graph, level-order traversal | Queue + visited set; distance = layer count |
| **Monotonic Stack** | Next greater/smaller element, largest rectangle, daily temperatures | Maintain increasing or decreasing stack; pop when invariant breaks |
| **Queue Simulation** | Scheduling, task ordering, sliding window maximum | Deque lets you pop from both ends in O(1) |
| **Recursion** | Tree problems, divide & conquer, permutations/combinations | Define base case first; trust the recursive call returns the correct answer |
| **Memoization / DP** | Overlapping subproblems, optimal substructure (knapsack, LCS, coins) | Top-down: cache on `(state)`; bottom-up: fill table in dependency order |
| **Floyd's Cycle Detection** | Linked list cycle, find duplicate in array mapped as graph | Slow pointer moves ×1, fast ×2; meeting point ≠ cycle start — reset one to head |
| **Prefix Sum** | Range sum queries, subarray sum equals k | Build `prefix[i] = prefix[i-1] + arr[i]`; range `[l,r]` = `prefix[r] - prefix[l-1]` |
| **Bit Manipulation** | Single number, power of two, subset generation | XOR cancels pairs; `n & (n-1)` clears lowest set bit; `1 << i` generates subsets |

---

## Big O Quick Reference

> [!note] Complexity assumes average case unless stated. n = number of elements.

### Operations

| Structure | Access | Search | Insert | Delete | Notes |
|-----------|--------|--------|--------|--------|-------|
| **Array** | O(1) | O(n) | O(n) | O(n) | O(log n) search if sorted + binary search |
| **Hash Map** | — | O(1) avg / O(n) worst | O(1) avg / O(n) worst | O(1) avg / O(n) worst | Worst case = all keys collide |
| **Stack** | O(n) | O(n) | O(1) | O(1) | LIFO; only top is O(1) |
| **Queue** | O(n) | O(n) | O(1) | O(1) | FIFO; enqueue tail, dequeue head |
| **Linked List** | O(n) | O(n) | O(1) at head | O(1) with pointer | O(n) to find node before deleting |
| **BST** | O(log n) avg | O(log n) avg | O(log n) avg | O(log n) avg | O(n) worst (degenerate/skewed tree) |
| **Heap (binary)** | O(1) peek | O(n) | O(log n) | O(log n) | `heapify` from array = O(n) |

### Sorting algorithms

| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble / Insertion | O(n) | O(n²) | O(n²) | O(1) |
| Selection | O(n²) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |
| Tim Sort (Python/JS default) | O(n) | O(n log n) | O(n log n) | O(n) |

---

## Study Plan

> [!abstract] 4-Week Roadmap
> Each week builds on the previous. Do tasks in order — earlier ones introduce patterns used in later ones.

### Week 1 — Easy: Build the Foundation

**Goal:** Internalize the 5 core patterns: hash table, two pointers, binary search, stack, recursion.

**From [[strings-arrays]]:**
- Two Sum (hash table)
- Valid Palindrome (two pointers)
- Reverse String / Reverse Words
- Binary Search (classic)
- Move Zeroes
- Contains Duplicate
- Merge Sorted Arrays
- Maximum Subarray (Kadane's)

**From [[data-structures]]:**
- Valid Parentheses (stack)
- Implement Queue using Stacks
- Linked List — detect cycle (Floyd's)
- Invert Binary Tree

**From [[algorithms]]:**
- Fibonacci (recursion → memoization)
- Power of Two (bit manipulation)

**From [[async-javascript]]:**
- Promise chaining order (output prediction)
- setTimeout execution order

### Week 2 — Medium: Core Interview Patterns

**Goal:** Master sliding window, DP intro, tree traversal, and graph fundamentals.

**From [[strings-arrays]]:**
- Longest Substring Without Repeating Characters (sliding window)
- 3Sum (two pointers)
- Product of Array Except Self (prefix product)
- Search in Rotated Sorted Array (binary search variant)
- Group Anagrams (hash table)
- Trapping Rain Water (two pointers / monotonic stack)
- Spiral Matrix

**From [[data-structures]]:**
- LRU Cache (hash map + doubly linked list)
- Binary Tree Level Order Traversal (BFS)
- Number of Islands (DFS/BFS)
- Clone Graph
- Validate BST

**From [[algorithms]]:**
- Climbing Stairs (DP)
- Coin Change (DP)
- Merge Intervals

**From [[async-javascript]]:**
- Implement Promise.all
- Implement Promise.race
- Sequential async execution

**From [[real-interview]]:**
- Implement debounce
- Implement throttle
- Deep clone object

### Week 3 — Hard: Advanced Patterns

**Goal:** Dynamic programming, advanced graph algorithms, hard string problems.

**From [[strings-arrays]]:**
- Minimum Window Substring (sliding window hard)
- Longest Palindromic Substring (DP / expand around center)
- Median of Two Sorted Arrays (binary search hard)
- Largest Rectangle in Histogram (monotonic stack)

**From [[data-structures]]:**
- Serialize and Deserialize Binary Tree
- Word Ladder (BFS)
- Course Schedule (topological sort)
- Find Median from Data Stream (two heaps)

**From [[algorithms]]:**
- Edit Distance (DP)
- Regular Expression Matching (DP)
- N-Queens (backtracking)

**From [[async-javascript]]:**
- React concurrent rendering edge cases
- Complex Promise execution order

**From [[real-interview]]:**
- Virtual DOM diff algorithm
- Implement `Array.prototype.reduce`

### Week 4 — Mock Interviews: Simulate Real Conditions

**Goal:** No hints, timed (30–45 min), explain aloud, handle follow-ups.

**Mock sessions from [[real-interview]]:**
- Full debounce + unit tests
- Code review task (find bugs)
- Frontend-specific algorithm task
- Take-home challenge simulation

**System design from [[sql-and-system-design]]:**
- Design a URL shortener
- Design a rate limiter
- Design autocomplete / typeahead

**SQL from [[sql-and-system-design]]:**
- Window functions problem
- Complex JOIN + aggregation
- Recursive CTE

**Review any 🔴 Hard tasks you skipped from Weeks 1–3.**

---

## Top 20 Must-Know Tasks

> [!important] These appear most frequently across real interviews. Know them cold.

| # | Task | File | Pattern | Difficulty |
|---|------|------|---------|------------|
| 1 | Two Sum | [[strings-arrays]] | Hash Table | 🟢 |
| 2 | Valid Parentheses | [[data-structures]] | Stack | 🟢 |
| 3 | Binary Search | [[strings-arrays]] | Binary Search | 🟢 |
| 4 | Linked List Cycle | [[data-structures]] | Floyd's Detection | 🟢 |
| 5 | Maximum Subarray | [[strings-arrays]] | Kadane's / DP | 🟢 |
| 6 | Longest Substring Without Repeating | [[strings-arrays]] | Sliding Window | 🟡 |
| 7 | 3Sum | [[strings-arrays]] | Two Pointers | 🟡 |
| 8 | Product of Array Except Self | [[strings-arrays]] | Prefix Product | 🟡 |
| 9 | Number of Islands | [[data-structures]] | BFS / DFS | 🟡 |
| 10 | LRU Cache | [[data-structures]] | Hash Map + DLL | 🟡 |
| 11 | Binary Tree Level Order | [[data-structures]] | BFS | 🟡 |
| 12 | Validate BST | [[data-structures]] | DFS + bounds | 🟡 |
| 13 | Coin Change | [[algorithms]] | DP (bottom-up) | 🟡 |
| 14 | Merge Intervals | [[algorithms]] | Sort + Greedy | 🟡 |
| 15 | Implement debounce | [[real-interview]] | Closures + Timer | 🟡 |
| 16 | Implement Promise.all | [[async-javascript]] | Promise internals | 🟡 |
| 17 | Trapping Rain Water | [[strings-arrays]] | Two Pointers | 🔴 |
| 18 | Minimum Window Substring | [[strings-arrays]] | Sliding Window | 🔴 |
| 19 | Serialize/Deserialize Binary Tree | [[data-structures]] | BFS / DFS | 🔴 |
| 20 | Course Schedule (topological sort) | [[data-structures]] | BFS + in-degree | 🔴 |

---

## Interview Day Checklist

> [!check] Before you write a single line of code
> Walk through this checklist every time — even for problems you know well.

**1. Clarify constraints (2 min)**
- [ ] What are the input size bounds? (affects O(n²) vs O(n log n) choice)
- [ ] Can inputs be empty, null, or contain duplicates?
- [ ] What should I return — index, value, boolean, modified array?
- [ ] Any space constraints? (O(1) extra space required?)

**2. Work through examples (2 min)**
- [ ] Confirm the expected output on the given example
- [ ] Create a second example yourself (edge case: empty, single element, all same)
- [ ] Identify what makes the problem non-trivial

**3. State the brute force first**
- [ ] Describe O(n²) or naive solution out loud — don't skip this
- [ ] State its complexity: "This is O(n²) time and O(1) space"
- [ ] Ask: "Can I do better?" — then reason about what the bottleneck is

**4. Optimize before coding**
- [ ] Name the pattern you're using ("I'll use a sliding window here because...")
- [ ] Confirm the approach with the interviewer before writing code

**5. Code with commentary**
- [ ] Name variables clearly — no `a`, `b`, `x` unless it's a coordinate
- [ ] Talk through what each block does as you write it
- [ ] Write helper functions if the logic is getting nested

**6. Test your solution**
- [ ] Dry-run with the original example step by step
- [ ] Test the edge case you identified in step 2
- [ ] Check off-by-one errors in loops and binary search bounds

**7. State final complexity**
- [ ] Time: O(?) — explain why
- [ ] Space: O(?) — count the extra space, not input size

> [!warning] Common mistakes to avoid
> - Forgetting to handle the empty array / null input case
> - Using `==` instead of `===` in JavaScript comparisons
> - Mutating the input array when the problem says not to
> - Binary search: infinite loop when `lo` and `hi` don't converge — check your termination condition
> - DP: initializing the base case incorrectly (off by one in the table)

---

*Built with Obsidian. Part of the [[Knowledge base]] interview prep system.*
