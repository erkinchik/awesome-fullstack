> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Алгоритмы]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Algorithms — Coding Practice

## Table of Contents

### [[#Theory Introduction]]

| Topic | |
|-------|--|
| [[#Recursion]] | |
| [[#Binary Search]] | |
| [[#Dynamic Programming Basics]] | |
| [[#Mathematical Tricks]] | |

### [[#Tasks]]

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#1. Calculating with Functions]] | 🟡 Medium |
| 2 | [[#2. Fibonacci Number]] | 🟢 Easy |
| 3 | [[#3. Queue Time Counter]] | 🟡 Medium |
| 4 | [[#4. Power of Two]] | 🟢 Easy |
| 5 | [[#5. First Bad Version]] | 🟡 Medium |
| 6 | [[#6. Help the Bookseller!]] | 🟡 Medium |
| 7 | [[#7. Happy Number]] | 🟡 Medium |
| 8 | [[#8. Is a Number Prime?]] | 🟢 Easy |
| 9 | [[#9. Power of Three]] | 🟢 Easy |
| 10 | [[#10. Power of Four]] | 🟢 Easy |
| — | [[#11. Extra Hard Interview Tasks Resource\|Extra Hard Interview Tasks Resource]] | — |

---

## Theory Introduction

### Recursion

Recursion is a technique where a function calls itself with a smaller version of the problem until it reaches a **base case** that can be solved directly. Every recursive solution has two parts:

1. **Base case** — the simplest input that can be solved without further recursion (prevents infinite loops).
2. **Recursive case** — break the problem into a smaller sub-problem and call the function again.

**Mental model:** Think of a Russian nesting doll. Each doll contains a smaller version of itself, until you reach the smallest doll that contains nothing.

```js
function factorial(n) {
  if (n <= 1) return 1;        // base case
  return n * factorial(n - 1); // recursive case
}
```

**Call stack awareness:** Each recursive call is placed on the call stack. Deep recursion (e.g., n = 100,000) can cause a **stack overflow**. In those cases, prefer iteration or tail-call optimization.

**Recursion vs. Iteration tradeoff:**
| | Recursion | Iteration |
|---|---|---|
| Readability | Often cleaner | Can be verbose |
| Performance | Stack overhead | Generally faster |
| Risk | Stack overflow | Safe |

---

### Binary Search

Binary search finds a target in a **sorted** collection by repeatedly halving the search space. Instead of checking every element (O(n)), it eliminates half the candidates at each step (O(log n)).

**Core template:**

```js
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);

    if (arr[mid] === target) return mid;
    else if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }

  return -1; // not found
}
```

**Key insight:** Binary search is not just for arrays — it applies to any **monotonic answer space**. If you can ask "is the answer at least X?" and get a yes/no, you can binary search on X.

**Common patterns:**
- Search in a sorted array
- Find the first/last occurrence
- Search on an answer (e.g., "First Bad Version")
- Find a peak element

> [!tip] The tricky part of binary search is getting the boundary conditions right. Always ask: should `right = arr.length - 1` or `arr.length`? Should the loop be `left <= right` or `left < right`? Trace through a small example to verify.

---

### Dynamic Programming Basics

Dynamic Programming (DP) is an optimization technique for problems with **overlapping subproblems** and **optimal substructure**. Instead of recomputing the same subproblems, we store (memoize) their results.

**Two approaches:**

**1. Top-down (Memoization)** — Start with the original problem, recurse, cache results.
```js
const memo = {};
function fib(n) {
  if (n <= 1) return n;
  if (memo[n] !== undefined) return memo[n];
  memo[n] = fib(n - 1) + fib(n - 2);
  return memo[n];
}
```

**2. Bottom-up (Tabulation)** — Start from base cases, build up to the answer.
```js
function fib(n) {
  const dp = [0, 1];
  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }
  return dp[n];
}
```

**When to use DP:**
- The problem asks for a count, min, max, or boolean
- You can define the problem in terms of smaller versions of itself
- Naive recursion has exponential time complexity due to repeated work

**Classic DP problems:** Fibonacci, coin change, knapsack, longest common subsequence.

---

### Mathematical Tricks

**Prime Checking (Trial Division):**
A number `n` is prime if it has no divisors other than 1 and itself. You only need to check up to `√n` because if `n = a × b` and `a > √n`, then `b < √n` — so the smaller factor would have already been found.

```js
function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) return false;
  }
  return true;
}
// Time: O(√n)
```

**Power of N (Recursive / Math):**
To check if a number is a power of `k`, you can recursively divide by `k`, or use the logarithm trick. For integer powers, divisibility by the largest power of `k` that fits in a 32-bit integer is elegant:
- Power of 2: `n > 0 && (n & (n - 1)) === 0` (bit trick)
- Power of 3: `n > 0 && 1162261467 % n === 0` (3^19 = max int power of 3)
- Power of 4: bit manipulation — must be power of 2 AND the single set bit must be at an even position

**Digit Operations:**
Extract digits with modulo and integer division:
```js
function sumOfDigits(n) {
  let sum = 0;
  while (n > 0) {
    sum += n % 10;   // last digit
    n = Math.floor(n / 10); // remove last digit
  }
  return sum;
}
```
This pattern repeats in problems like "Happy Number" where you repeatedly transform a number based on its digits.

**Bit Manipulation Cheat Sheet:**
| Operation | Expression | Use case |
|---|---|---|
| Check if even | `(n & 1) === 0` | Parity check |
| Clear last set bit | `n & (n - 1)` | Power of 2 check |
| Get last set bit | `n & (-n)` | Isolate rightmost 1 |
| Count set bits | `n.toString(2).split('0').join('').length` | Popcount |

---

## Tasks

---

## 1. Calculating with Functions

🔴 [Codewars Kata](https://www.codewars.com/kata/525f3eda17c7cd9f9e000b39)

**Description:** Implement number functions (`zero`, `one`, ..., `nine`) and operation functions (`plus`, `minus`, `times`, `dividedBy`) so that expressions like `seven(times(five()))` return `35`. Each number function can be called with an optional operation argument. This kata tests your understanding of closures and higher-order functions in a functional programming style.

> [!tip] The key insight is that each number function returns either a plain number (when called with no argument) or the result of applying the operation to that number. The operation functions return a **closure** — a function that takes a number and applies the operation.

**Step-by-step approach:**
1. Each operation function (e.g., `plus(n)`) receives a number and returns a **function** `(x) => x + n`. This returned function is a closure — it "remembers" `n`.
2. Each number function (e.g., `seven`) receives an optional `operation` argument. If no operation, return the plain number. If an operation is passed, call `operation(7)` — which invokes the closure with the base number.
3. The expression `seven(times(five()))` evaluates inside-out: `five()` → `5`, `times(5)` → `(x) => x * 5`, `seven((x) => x * 5)` → `(x => x * 5)(7)` → `35`.

```js
// Operation functions return closures
function plus(b)      { return (a) => a + b; }
function minus(b)     { return (a) => a - b; }
function times(b)     { return (a) => a * b; }
function dividedBy(b) { return (a) => Math.trunc(a / b); } // integer division

// Number functions: if op provided, apply it; else return the digit value
function zero(op)  { return op ? op(0) : 0; }
function one(op)   { return op ? op(1) : 1; }
function two(op)   { return op ? op(2) : 2; }
function three(op) { return op ? op(3) : 3; }
function four(op)  { return op ? op(4) : 4; }
function five(op)  { return op ? op(5) : 5; }
function six(op)   { return op ? op(6) : 6; }
function seven(op) { return op ? op(7) : 7; }
function eight(op) { return op ? op(8) : 8; }
function nine(op)  { return op ? op(9) : 9; }

// Examples:
// seven(times(five()))  => 35
// four(plus(nine()))    => 13
// eight(dividedBy(three())) => 2
```

**Time Complexity:** O(1) — constant, no loops.
**Space Complexity:** O(1) — just closures on the call stack.

**Alternative approach:** You could use a class-based builder pattern (method chaining), but closures are more idiomatic in functional JS.

**Pattern tags:** #functional-programming #closures #higher-order-functions

> [!warning] Do not confuse `dividedBy` with float division. The kata expects integer (truncated) division, so use `Math.trunc()` rather than `/`. Also, the argument to each number function is the **operation closure**, not a plain number — `seven(times(five()))` passes a function, not `35`.

---

## 2. Fibonacci Number

🟢 [LeetCode 509](https://leetcode.com/problems/fibonacci-number/description/)

**Description:** Given `n`, return the `n`-th Fibonacci number where `F(0) = 0`, `F(1) = 1`, and `F(n) = F(n-1) + F(n-2)`. This is the archetypal problem for learning recursion, memoization, and dynamic programming — three approaches with dramatically different performance characteristics.

> [!tip] The naive recursive solution has O(2^n) time due to repeated recomputation. Memoization brings it to O(n). The bottom-up DP with space optimization brings it to O(1) space.

**Step-by-step approach (3 methods):**

**Method 1 — Naive Recursion:**
1. Base cases: if `n === 0` return `0`; if `n === 1` return `1`.
2. Return `fib(n-1) + fib(n-2)`.

**Method 2 — Memoization (Top-down DP):**
1. Create a cache object.
2. Before computing, check if the result is already in cache.
3. Compute, store in cache, return.

**Method 3 — Bottom-up DP (optimal):**
1. Handle base cases for `n <= 1`.
2. Iterate from 2 to `n`, keeping only the last two values (space optimization).

```js
// Method 1: Naive recursion — O(2^n) time, O(n) space (call stack)
function fib_naive(n) {
  if (n <= 1) return n;
  return fib_naive(n - 1) + fib_naive(n - 2);
}

// Method 2: Memoization — O(n) time, O(n) space
function fib_memo(n, memo = {}) {
  if (n <= 1) return n;
  if (memo[n] !== undefined) return memo[n];
  memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo);
  return memo[n];
}

// Method 3: Bottom-up DP with space optimization — O(n) time, O(1) space
function fib(n) {
  if (n <= 1) return n;
  let prev = 0, curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr]; // destructuring swap
  }
  return curr;
}
```

**Time Complexity:** O(2^n) naive | O(n) memo | O(n) bottom-up
**Space Complexity:** O(n) naive (call stack) | O(n) memo | O(1) bottom-up

**Alternative:** Matrix exponentiation reduces time to O(log n) but is overkill for interviews.

**Pattern tags:** #recursion #dynamic-programming #memoization

> [!warning] The naive recursive approach looks elegant but is exponentially slow. For `n = 50`, it makes ~2^50 calls. Always use memoization or iteration in practice. Also, make sure your base case handles `n === 0` returning `0`, not `1`.

### Array pre-allocation: `new Array(n)` vs `.push()`

The methods above return a single term. A close cousin asks for the whole Fibonacci **sequence** up to `n` — and *how* you build that result array matters.

`arr.push()` grows a dynamically-sized backing store. When the buffer fills, the engine allocates a larger one (typically ~2× the size) and **copies** the existing elements across. Each individual push is amortized O(1), but for large `n` those periodic reallocations and copies are real, measurable overhead.

If you already know the final length, pre-allocate the backing store once with `new Array(n)` and assign by index (`arr[i] = value`) — no growth, no reallocations, no copying.

```js
function fibSeq(n) {
  const seq = new Array(n + 1);   // pre-allocated, no resizing
  seq[0] = 0; seq[1] = 1;
  for (let i = 2; i <= n; i++) seq[i] = seq[i - 1] + seq[i - 2];
  return seq;
}
```

> [!tip] "How would you speed this up?"
> Interviewers pose exactly this on the Fibonacci-**sequence** task to elicit pre-allocation — mention `new Array(n)` and explain *why* `.push()` reallocates (grow-and-copy each time the buffer fills). And never spread `[...arr, x]` each iteration to append: rebuilding the entire array every step is O(n²), the worst option of all.

---

## 3. Queue Time Counter

🟢 [Codewars Kata](https://www.codewars.com/kata/5b538734beb8654d6b00016d)

**Description:** Given `n` tills (servers) and a queue of customers (each with a service time), calculate the total time needed to serve all customers. Customers go to the till that becomes free first. If `n >= customers.length`, all customers are served simultaneously and the answer is the max service time.

> [!tip] Simulate the queue using an array of length `n` representing each till's current finish time. Greedily assign the next customer to the till with the smallest current finish time.

**Step-by-step approach:**
1. Edge case: if `customers` is empty, return `0`.
2. If there are fewer customers than tills, all are served in parallel — return `Math.max(...customers)`.
3. Initialize a `tills` array of length `n` filled with the first `n` customer times.
4. For each remaining customer, find the till with the minimum current time, add the new customer's time to it.
5. Return `Math.max(...tills)` — the time when the last till finishes.

```js
function queueTime(customers, n) {
  // Edge case: empty queue
  if (customers.length === 0) return 0;

  // More tills than customers: everyone served simultaneously
  if (n >= customers.length) return Math.max(...customers);

  // Initialize tills with the first n customers
  const tills = customers.slice(0, n);

  // Assign remaining customers to the till that frees up first
  for (let i = n; i < customers.length; i++) {
    // Find the index of the minimum till time
    const minIndex = tills.indexOf(Math.min(...tills));
    tills[minIndex] += customers[i];
  }

  // Total time = when the last till finishes
  return Math.max(...tills);
}

// Example:
// queueTime([5, 3, 4], 1)  => 12  (single till serves all sequentially)
// queueTime([10, 2, 3, 3], 2) => 10
```

**Time Complexity:** O(k * n) where k = customers.length, n = tills. Finding the min at each step is O(n).
**Space Complexity:** O(n) for the tills array.

**Alternative approach (more efficient):** Use a min-heap (priority queue) to find the available till in O(log n) instead of O(n), reducing overall time to O(k log n). JavaScript doesn't have a built-in heap, but you can implement a simple one.

**Pattern tags:** #simulation #greedy #arrays

> [!warning] Don't forget the edge case where `customers` is empty — returning `Math.max()` of an empty array gives `-Infinity`. Also, the tills finish at different times; the answer is `Math.max`, not the sum.

---

## 4. Power of Two

🟢 [LeetCode 231](https://leetcode.com/problems/power-of-two/description/)

**Description:** Given an integer `n`, return `true` if it is a power of two, `false` otherwise. A power of two means `n = 2^k` for some integer `k >= 0`. Key values: `1 = 2^0`, `2 = 2^1`, `4 = 2^2`, `8 = 2^3`, etc.

> [!tip] The elegant bit manipulation trick: powers of 2 in binary have exactly one `1` bit (e.g., `8 = 1000`). Subtracting 1 flips all bits up to and including that `1` (e.g., `7 = 0111`). So `n & (n-1) === 0` is true **only** for powers of 2.

**Step-by-step approach:**

**Method 1 — Recursion:**
1. Base cases: `n === 1` → true, `n <= 0 || n % 2 !== 0` → false.
2. Recursively check `n / 2`.

**Method 2 — Bit manipulation (optimal):**
1. `n` must be positive (powers of 2 are always > 0).
2. `n & (n - 1)` clears the lowest set bit. For powers of 2 (single bit set), the result is 0.

```js
// Method 1: Recursion — O(log n) time, O(log n) space (call stack)
function isPowerOfTwo_recursive(n) {
  if (n === 1) return true;               // 2^0 = 1
  if (n <= 0 || n % 2 !== 0) return false; // negative, zero, or odd
  return isPowerOfTwo_recursive(n / 2);
}

// Method 2: Bit manipulation — O(1) time, O(1) space
function isPowerOfTwo(n) {
  // n must be positive, and clearing the lowest set bit must give 0
  return n > 0 && (n & (n - 1)) === 0;
}

// Visualizing the bit trick:
// n = 8:  1000
// n-1= 7: 0111
// 8 & 7:  0000 => true ✓

// n = 6:  110
// n-1= 5: 101
// 6 & 5:  100 => not 0 => false ✓
```

**Time Complexity:** O(log n) recursive | O(1) bit manipulation
**Space Complexity:** O(log n) recursive (call stack) | O(1) bit manipulation

**Alternative:** `Math.log2(n) % 1 === 0` (floating-point, not recommended due to precision issues).

**Pattern tags:** #recursion #bit-manipulation #math

> [!warning] Always check `n > 0` first. `0 & (-1) === 0` would incorrectly return `true` without the positivity guard. Also, be careful with JavaScript's bitwise operators — they work on 32-bit signed integers, so very large numbers need special handling.

---

## 5. First Bad Version

🟢 [LeetCode 278](https://leetcode.com/problems/first-bad-version/)

**Description:** You have `n` versions numbered `1` to `n`. Given a function `isBadVersion(version)` that returns true if a version is bad, find the **first** bad version. All versions after the first bad one are also bad (monotonic property). The challenge is minimizing the number of API calls.

> [!tip] This is binary search on the answer space. The array is implicitly `[good, good, ..., bad, bad, bad]`. You're looking for the leftmost `bad`. When you find a `bad` version, it could be the first — so narrow right. When you find a `good` version, the first bad must be to the right.

**Step-by-step approach:**
1. Set `left = 1`, `right = n`.
2. While `left < right` (loop ends when they converge):
   - Compute `mid = Math.floor((left + right) / 2)`.
   - If `isBadVersion(mid)` is true: the first bad could be `mid` or earlier → `right = mid`.
   - If false: the first bad must be after `mid` → `left = mid + 1`.
3. Return `left` (the convergence point is the answer).

```js
// The isBadVersion API is provided by the problem
// var isBadVersion = function(version) { ... }

var solution = function(isBadVersion) {
  return function(n) {
    let left = 1;
    let right = n;

    while (left < right) {
      // Use this formula to avoid integer overflow (vs (left + right) / 2)
      const mid = left + Math.floor((right - left) / 2);

      if (isBadVersion(mid)) {
        // mid could be the first bad version — don't exclude it
        right = mid;
      } else {
        // mid is good, so first bad is strictly after mid
        left = mid + 1;
      }
    }

    // left === right: converged on the first bad version
    return left;
  };
};
```

**Time Complexity:** O(log n) — binary search halves the search space each step.
**Space Complexity:** O(1) — only two pointers.

**Why `left + Math.floor((right - left) / 2)` instead of `Math.floor((left + right) / 2)`?**
In languages with fixed-size integers, `left + right` can overflow. In JavaScript, numbers are 64-bit floats, but it is good practice.

**Pattern tags:** #binary-search #search-on-answer-space

> [!warning] The most common mistake is using `right = mid - 1` when `isBadVersion(mid)` is true. That would skip `mid` itself, potentially missing the first bad version. Use `right = mid` to keep it as a candidate.

---

## 6. Help the Bookseller!

🔴 [Codewars Kata](https://www.codewars.com/kata/54dc6f5a224c26032800005c/javascript)

**Description:** A bookseller has stock described as an array of strings like `["ABAR 200", "CDXE 500", "BKWW 250"]`. The stock format is `"XXXX NNN"` where the first letter is the category. Given a list of category letters, return a summary string showing the total stock count per requested category, e.g., `"(A : 200)(B : 250)"`.

> [!tip] Use a hash table (object/Map) to accumulate totals per category letter. Iterate over stock items, extract the first letter and the number, and add to the appropriate bucket.

**Step-by-step approach:**
1. Build a hash map: for each stock string, split on space, take `str[0]` as category key, parse the number, and add to the map.
2. Iterate over the requested `lst` of categories in order.
3. For each category, look up the total in the map (default to 0 if not found).
4. Format each entry as `"(X : N)"` and join them.

```js
function stockList(listOfArt, listOfCat) {
  // Edge case: empty inputs
  if (!listOfArt.length || !listOfCat.length) return "";

  // Build a map: category letter -> total stock count
  const stockMap = {};
  for (const item of listOfArt) {
    const [code, qty] = item.split(" ");
    const category = code[0]; // first letter is the category
    stockMap[category] = (stockMap[category] || 0) + parseInt(qty, 10);
  }

  // Build result for each requested category
  const result = listOfCat.map(cat => {
    const total = stockMap[cat] || 0;
    return `(${cat} : ${total})`;
  });

  return result.join(" ");
}

// Example:
// stockList(["ABAR 200", "CDXE 500", "BKWW 250", "BTSQ 890"], ["A","B","C","W"])
// => "(A : 200)(B : 1140)(C : 500)(W : 0)"
```

**Time Complexity:** O(n + m) where n = stock items, m = categories.
**Space Complexity:** O(k) where k = number of unique category letters in stock.

**Alternative:** Use `Array.reduce()` to build the map in a more functional style. The logic is identical.

**Pattern tags:** #hash-table #string-parsing #accumulation

> [!warning] Don't forget to handle the case where a requested category has no matching stock items — it should output `0`, not be skipped or throw an error. Also, the separator between entries is a single space in the output — check the exact format the kata expects.

---

## 7. Happy Number

🟡 [LeetCode 202](https://leetcode.com/problems/happy-number/description/)

**Description:** A **happy number** is defined by the process: replace the number by the sum of the squares of its digits, repeat until the number either reaches `1` (happy) or enters an infinite loop (not happy). Write a function that returns `true` if `n` is a happy number. For example, `19` → `82` → `68` → `100` → `1` (happy).

> [!tip] The key challenge is **loop detection**. If a number is not happy, it will eventually cycle. Use either a `Set` to track seen numbers, or Floyd's Cycle Detection algorithm (fast/slow pointers) for O(1) space.

**Step-by-step approach:**

**Method 1 — Set (intuitive):**
1. Use a `Set` to store seen numbers.
2. Repeatedly compute the sum of squared digits.
3. If the result is `1`, return `true`.
4. If the result is already in the set (cycle detected), return `false`.
5. Otherwise, add to the set and continue.

**Method 2 — Floyd's Cycle Detection:**
1. Define a `next(n)` helper that computes the sum of squared digits.
2. Use slow/fast pointers: slow moves one step, fast moves two steps.
3. If they meet at `1`, it's happy. If they meet at a non-1 cycle point, it's not.

```js
// Helper: sum of squares of digits
function sumOfSquaredDigits(n) {
  let sum = 0;
  while (n > 0) {
    const digit = n % 10;      // extract last digit
    sum += digit * digit;       // square it and add
    n = Math.floor(n / 10);    // remove last digit
  }
  return sum;
}

// Method 1: Set-based cycle detection — O(log n) time per step, O(k) space
function isHappy_set(n) {
  const seen = new Set();
  while (n !== 1) {
    if (seen.has(n)) return false; // cycle detected
    seen.add(n);
    n = sumOfSquaredDigits(n);
  }
  return true;
}

// Method 2: Floyd's cycle detection — O(log n) time, O(1) space
function isHappy(n) {
  let slow = n;
  let fast = sumOfSquaredDigits(n); // fast starts one step ahead

  while (fast !== 1 && slow !== fast) {
    slow = sumOfSquaredDigits(slow);            // 1 step
    fast = sumOfSquaredDigits(sumOfSquaredDigits(fast)); // 2 steps
  }

  return fast === 1;
}
```

**Time Complexity:** O(log n) per digit-squaring step. The cycle length is bounded by a constant (known unhappy numbers all pass through `4`), so overall O(log n).
**Space Complexity:** O(k) Set method | O(1) Floyd's method

**Alternative:** Hard-code the known cycle `{4, 16, 37, 58, 89, 145, 42, 20}` — if you ever hit one of these, it's not happy. Elegant but less generalizable.

**Pattern tags:** #cycle-detection #math #digit-operations #hash-table #two-pointers

> [!warning] A common mistake is writing the digit-extraction loop incorrectly. Remember to use `Math.floor(n / 10)` not `n / 10` (which in JS gives a float). Also, Floyd's cycle detection requires the fast pointer to advance **two** full `next()` steps, not just run the function twice on the same value.

---

## 8. Is a Number Prime?

🟢 [Codewars Kata](https://www.codewars.com/kata/5262119038c0985a5b00029f)

**Description:** Write a function that returns `true` if a given integer is prime, `false` otherwise. A prime number is a natural number greater than 1 that has no positive divisors other than 1 and itself. Handle edge cases like 0, 1, and 2.

> [!tip] Only check divisors up to √n. If `n` has a factor larger than √n, its complementary factor must be smaller than √n — so it would already have been found. This reduces the naive O(n) check to O(√n).

**Step-by-step approach:**
1. Handle small cases: `n < 2` → false; `n === 2` → true.
2. Check if `n` is even: if `n % 2 === 0` → false (and n > 2, so not prime).
3. Check odd divisors from 3 up to `Math.sqrt(n)`, stepping by 2 (skip even numbers).
4. If no divisor found, return true.

```js
function isPrime(n) {
  // Numbers less than 2 are not prime by definition
  if (n < 2) return false;

  // 2 is the only even prime
  if (n === 2) return true;

  // All other even numbers are not prime
  if (n % 2 === 0) return false;

  // Check odd divisors from 3 to √n
  // We can skip even numbers (step by 2) since we already handled n%2
  for (let i = 3; i <= Math.sqrt(n); i += 2) {
    if (n % i === 0) return false;
  }

  return true;
}

// Examples:
// isPrime(1)   => false
// isPrime(2)   => true
// isPrime(17)  => true
// isPrime(25)  => false (5 * 5)
```

**Time Complexity:** O(√n)
**Space Complexity:** O(1)

**Alternative approaches:**
- **Sieve of Eratosthenes** — O(n log log n) preprocessing, then O(1) per query. Use when checking many primes up to a limit.
- **Miller-Rabin primality test** — probabilistic, very fast for large numbers.
- **Optimized trial division** — check `i = 6k ± 1` (all primes > 3 are of this form), skipping multiples of 2 and 3.

```js
// Optimized: check divisors of form 6k ± 1
function isPrime_optimized(n) {
  if (n < 2) return false;
  if (n < 4) return true;       // 2 and 3 are prime
  if (n % 2 === 0 || n % 3 === 0) return false;

  for (let i = 5; i * i <= n; i += 6) {
    // Check i and i+2 (the 6k-1 and 6k+1 forms)
    if (n % i === 0 || n % (i + 2) === 0) return false;
  }
  return true;
}
```

**Pattern tags:** #math #prime-numbers #trial-division

> [!warning] The most common edge case mistake is forgetting `n < 2` returns false (many students return true for 0 or 1). Also, using `i < Math.sqrt(n)` instead of `i <= Math.sqrt(n)` will miss perfect squares — e.g., `25` would incorrectly be reported as prime because `5 < 5` is false.

---

## 9. Power of Three

🟡 [LeetCode 326](https://leetcode.com/problems/power-of-three/description/)

**Description:** Given an integer `n`, return `true` if it is a power of three, otherwise return `false`. `n` is a power of three if there exists an integer `x` such that `n = 3^x`. This problem has an elegant O(1) math solution and a straightforward recursive solution.

> [!tip] The math trick: the largest power of 3 that fits in a 32-bit signed integer is `3^19 = 1,162,261,467`. Every smaller power of 3 divides this number evenly. So `n > 0 && 1162261467 % n === 0` works — but only if `n` itself is a power of 3 (not a composite that happens to divide it).

**Step-by-step approach:**

**Method 1 — Recursion:**
1. Base cases: `n === 1` → true (3^0), `n <= 0 || n % 3 !== 0` → false.
2. Recursively check `n / 3`.

**Method 2 — Math divisibility trick:**
1. `n` must be positive.
2. `1162261467 % n === 0` — all powers of 3 divide the maximum power of 3.

**Method 3 — Logarithm:**
1. `Math.log(n) / Math.log(3)` should be an integer. Use `Number.isInteger()` but beware floating-point precision.

```js
// Method 1: Recursion — O(log₃n) time, O(log₃n) space
function isPowerOfThree_recursive(n) {
  if (n === 1) return true;                     // 3^0 = 1
  if (n <= 0 || n % 3 !== 0) return false;      // not divisible by 3
  return isPowerOfThree_recursive(n / 3);
}

// Method 2: Math divisibility trick — O(1) time, O(1) space
function isPowerOfThree(n) {
  // 3^19 = 1162261467 (largest power of 3 within 32-bit int)
  // If n is a power of 3, it must divide 3^19 evenly
  return n > 0 && 1162261467 % n === 0;
}

// Method 3: Logarithm (use with caution due to floating-point)
function isPowerOfThree_log(n) {
  if (n <= 0) return false;
  const exp = Math.log(n) / Math.log(3);
  return Math.abs(exp - Math.round(exp)) < 1e-10; // tolerance for float errors
}

// 3^19 = 1,162,261,467 — verification:
// 3^1=3, 3^2=9, 3^3=27, ..., 3^19=1162261467 ✓
```

**Time Complexity:** O(log₃n) recursive | O(1) math trick
**Space Complexity:** O(log₃n) recursive | O(1) math trick

**Why the divisibility trick works:** 3 is prime. The only divisors of `3^19` are `3^0, 3^1, ..., 3^19`. So any positive divisor of `3^19` is itself a power of 3.

**Pattern tags:** #recursion #math #bit-manipulation #power-of-n

> [!warning] The logarithm approach suffers from floating-point precision issues. For example, `Math.log(243) / Math.log(3)` might give `4.999999999999999` instead of `5`. Always use `Math.round()` with a tolerance or prefer the divisibility trick. The math trick only works because 3 is prime — it would not work for composite bases like 6.

---

## 10. Power of Four

🟡 [LeetCode 342](https://leetcode.com/problems/power-of-four/description/)

**Description:** Given an integer `n`, return `true` if it is a power of four, `false` otherwise. Powers of four: `1, 4, 16, 64, 256, ...`. This combines the power-of-two check with an additional constraint on the bit position.

> [!tip] Every power of 4 is also a power of 2 (since `4 = 2^2`). But not every power of 2 is a power of 4 — `2 = 2^1` is not. The distinguishing property: powers of 4 have their single set bit at an **even** position (0-indexed from the right). The mask `0x55555555` in hex captures all even bit positions.

**Step-by-step approach:**

**Method 1 — Recursion:**
1. Base cases: `n === 1` → true, `n <= 0 || n % 4 !== 0` → false.
2. Recursively check `n / 4`.

**Method 2 — Bit manipulation:**
1. Must be power of 2: `n > 0 && (n & (n-1)) === 0`.
2. The single set bit must be at an even index: `(n & 0x55555555) !== 0`.
   `0x55555555 = 01010101...01` in binary — all even-position bits are 1.

**Method 3 — Modulo trick:**
1. Powers of 4 are powers of 2 where `n % 3 === 1`. (Since `4 ≡ 1 mod 3`, `4^k ≡ 1 mod 3`.)

```js
// Method 1: Recursion — O(log₄n) time
function isPowerOfFour_recursive(n) {
  if (n === 1) return true;
  if (n <= 0 || n % 4 !== 0) return false;
  return isPowerOfFour_recursive(n / 4);
}

// Method 2: Bit manipulation — O(1) time, O(1) space
function isPowerOfFour_bit(n) {
  // Condition 1: exactly one bit set (power of 2)
  const isPow2 = n > 0 && (n & (n - 1)) === 0;
  // Condition 2: the set bit is at an even position
  // 0x55555555 = 0101 0101 0101 0101 0101 0101 0101 0101
  const evenBitPosition = (n & 0x55555555) !== 0;
  return isPow2 && evenBitPosition;
}

// Method 3: Math modulo — O(log n) or O(1) via power-of-2 check
function isPowerOfFour(n) {
  // Must be power of 2 AND when divided by 3, leaves remainder 1
  // 4^k mod 3 = 1^k = 1 for all k >= 0
  return n > 0 && (n & (n - 1)) === 0 && n % 3 === 1;
}

// Bit visualization:
// 1  = 00000001  (bit 0 — even position ✓)
// 4  = 00000100  (bit 2 — even position ✓)
// 16 = 00010000  (bit 4 — even position ✓)
// 2  = 00000010  (bit 1 — odd position ✗)
// 8  = 00001000  (bit 3 — odd position ✗)
```

**Time Complexity:** O(log₄n) recursive | O(1) bit manipulation
**Space Complexity:** O(log₄n) recursive | O(1) bit manipulation

**Alternative:** Like Power of Three, the divisibility trick: `4^15 = 1073741824` is the largest power of 4 in a 32-bit int. But this is less elegant than the bit approach.

**Pattern tags:** #recursion #bit-manipulation #math #power-of-n

> [!warning] Do not confuse powers of 4 with powers of 2. The check `(n & (n-1)) === 0` only confirms power of 2 — you still need the even bit position check. Also, `0x55555555` is a 32-bit mask; for very large numbers, this approach needs adjustment. The modulo trick (`n % 3 === 1`) is arguably the most readable and portable.

---

## 11. Extra Hard Interview Tasks Resource

🔴 [Tech Interview Handbook — Coding Interview Study Plan](https://www.techinterviewhandbook.org/coding-interview-study-plan/)

**Description:** The Tech Interview Handbook's **Grind 75** is a curated list of 75 LeetCode problems designed to be completed in 8 weeks, targeting the most common and high-signal interview questions at top tech companies (FAANG+). It is a modern, maintained successor to the famous "Blind 75" list, with a focus on efficiency and coverage of all major algorithm categories.

> [!tip] The Grind 75 approach is not about grinding as many problems as possible — it is about deeply understanding the **patterns**. Each problem maps to a pattern (two pointers, sliding window, BFS, etc.). Once you internalize a pattern, you can solve any new problem that uses it.

**The Grind 75 Approach — Summary:**

**8-Week Structure:**
- **Weeks 1–2:** Core data structures — Arrays, Strings, Hash Tables, Linked Lists
- **Weeks 3–4:** Non-linear structures — Trees, Graphs, Binary Search
- **Weeks 5–6:** Advanced techniques — Dynamic Programming, Backtracking, Heaps
- **Weeks 7–8:** Hard problems + mock interviews

**Key Algorithm Categories Covered:**

| Category | Example Problems | Pattern |
|---|---|---|
| Two Pointers | Two Sum, Container with Most Water | Converging pointers |
| Sliding Window | Longest Substring Without Repeating | Expand/shrink window |
| Binary Search | Search in Rotated Array | Eliminate half |
| Tree Traversal | Invert Binary Tree, LCA | DFS/BFS |
| Dynamic Programming | Coin Change, House Robber | Optimal substructure |
| Graphs | Number of Islands, Clone Graph | BFS/DFS |
| Backtracking | Permutations, N-Queens | Decision tree pruning |
| Heap/Priority Queue | Top K Frequent, Merge K Lists | Maintain order |

**Study Methodology:**

```
For each problem:
1. Read the problem (5 min)
2. Think about the brute force (5 min)
3. Identify the pattern/trick (10 min)
4. Code the solution without hints (20 min)
5. If stuck after 20 min → look at hint, NOT full solution
6. After solving: review time/space complexity
7. After solving: look at best solutions, understand alternatives
8. Revisit in 3–7 days (spaced repetition)
```

**High-Priority Problems from Grind 75:**
1. Two Sum (hash map)
2. Valid Parentheses (stack)
3. Merge Two Sorted Lists (pointers)
4. Best Time to Buy and Sell Stock (sliding window / greedy)
5. Valid Palindrome (two pointers)
6. Invert Binary Tree (DFS)
7. Valid Anagram (hash map)
8. Binary Search (template)
9. Flood Fill (BFS/DFS)
10. Lowest Common Ancestor of BST (tree)
11. Balanced Binary Tree (DFS)
12. Linked List Cycle (Floyd's algorithm)
13. Implement Queue using Stacks (design)

**Tips for Extra Hard Problems:**
- Hard problems are usually combinations of 2–3 medium patterns. Decompose them.
- If a problem involves optimization, think DP. If it involves exploration, think BFS/DFS.
- Practice explaining your thought process out loud — communication matters as much as the solution.
- Time yourself: easy 15 min, medium 25 min, hard 40 min.

**Pattern tags:** #study-plan #interview-prep #algorithm-patterns #grind75

> [!warning] A common trap is "passive reading" solutions without coding them. You must type out every solution yourself, without copy-pasting. Also, avoid jumping to hard problems before solidifying easy and medium patterns — the difficulty is often in applying known patterns under pressure, not in discovering entirely new algorithms.

---

*Last updated: 2026-07-23*
