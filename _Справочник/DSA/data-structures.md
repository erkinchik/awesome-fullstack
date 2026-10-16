> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Алгоритмы]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Data Structures — Coding Practice

> A comprehensive study guide covering theory, patterns, and solved problems for each major data structure category.

---

## Table of Contents

### [[#Hash Tables]]

| Task | Difficulty |
|------|-----------|
| [[#Theory — Hash Tables]] | — |
| [[#Roman to Integer]] | 🟡 Medium |
| [[#Two Sum]] | 🟡 Medium |
| [[#Contains Duplicate]] | 🟡 Medium |
| [[#First Unique Character in a String]] | 🟢 Easy |
| [[#Valid Anagram]] | 🟡 Medium |
| [[#Pair of Gloves]] | 🟡 Medium |

### [[#Stacks & Queues]]

| Task | Difficulty |
|------|-----------|
| [[#Theory — Stacks & Queues]] | — |
| [[#English Beggars]] | 🟡 Medium |
| [[#Implement Queue using Stacks]] | 🟡 Medium |
| [[#The Supermarket Queue]] | 🟡 Medium |
| [[#Daily Temperatures]] | 🔴 Hard |
| [[#Min Stack]] | 🔴 Hard |

### [[#Trees]]

| Task | Difficulty |
|------|-----------|
| [[#Theory — Trees]] | — |
| [[#Binary Tree Postorder Traversal]] | 🟢 Easy |
| [[#Maximum Depth of Binary Tree]] | 🟢 Easy |
| [[#Sum The Tree]] | 🟡 Medium |
| [[#Binary Tree Inorder Traversal]] | 🟢 Easy |
| [[#Binary Tree Preorder Traversal]] | 🟢 Easy |
| [[#Search in a Binary Search Tree]] | 🟢 Easy |
| [[#Invert Binary Tree]] | 🟡 Medium |
| [[#Minimum Height Trees]] | 🔴 Hard |

### [[#Graphs]]

| Task | Difficulty |
|------|-----------|
| [[#Theory — Graphs]] | — |
| [[#Find if Path Exists in Graph]] | 🟡 Medium |
| [[#Number of Provinces]] | 🔴 Hard |
| [[#Find the Town Judge]] | 🟡 Medium |
| [[#Minimum Number of Vertices to Reach All Nodes]] | 🔴 Hard |

### [[#Linked Lists]]

| Task | Difficulty |
|------|-----------|
| [[#Theory — Linked Lists]] | — |
| [[#Delete Node in a Linked List]] | 🟡 Medium |
| [[#Design Linked List]] | 🟡 Medium |
| [[#Middle of the Linked List]] | 🟢 Easy |
| [[#Remove Linked List Elements]] | 🔴 Hard |
| [[#Linked List Cycle]] | 🟢 Easy |
| [[#Reverse Linked List]] | 🟡 Medium |
| [[#Delete the Middle Node]] | 🔴 Hard |

---

## Hash Tables

### Theory — Hash Tables

A **hash table** (also called a hash map or dictionary) is a data structure that maps keys to values using a hash function. The hash function converts a key into an array index, allowing near-constant-time lookups, insertions, and deletions.

**Key properties:**
- Keys are unique; values can repeat
- Internally backed by an array; collisions are resolved via chaining (linked lists per bucket) or open addressing
- In JavaScript, plain objects `{}` and `Map` both serve as hash tables (`Map` is preferred for non-string keys and size tracking)

**Time Complexity:**

| Operation | Average | Worst (hash collision) |
|-----------|---------|----------------------|
| Insert    | O(1)    | O(n)                 |
| Delete    | O(1)    | O(n)                 |
| Search    | O(1)    | O(n)                 |
| Access    | O(1)    | O(n)                 |

Space complexity: O(n)

**When to use in interviews:**
- Need O(1) lookup, insert, or delete
- Counting frequencies of elements
- Detecting duplicates
- Mapping one value to another (complement lookup, character mapping)
- Grouping elements by a computed key (anagram grouping, etc.)

```
Hash Table (conceptual):

Key     Hash Fn    Index   Bucket
"cat" ─────────►  [2]  ─► "cat":"meow"
"dog" ─────────►  [5]  ─► "dog":"woof"
"fish"─────────►  [2]  ─► "cat":"meow" → "fish":"blub"  (collision: chaining)
```

---

## [Roman to Integer](https://leetcode.com/problems/roman-to-integer/description/) 🟡

Roman numerals use seven symbols: I(1), V(5), X(10), L(50), C(100), D(500), M(1000). When a smaller value precedes a larger one, it is subtracted (e.g., IV = 4). Given a Roman numeral string, convert it to an integer.

> [!tip] Key Insight
> Build a hash table mapping each symbol to its value. Traverse left to right — if the current value is less than the next value, subtract it; otherwise add it. This handles all subtraction cases in a single pass.

**Step-by-step approach:**
1. Create a map of Roman symbols to integer values.
2. Iterate through the string from left to right.
3. For each character, compare its value to the next character's value.
4. If current < next, subtract current from the result.
5. Otherwise, add current to the result.
6. Return the total.

```js
/**
 * @param {string} s
 * @return {number}
 */
function romanToInt(s) {
  // Map each Roman symbol to its integer value
  const map = {
    I: 1, V: 5, X: 10, L: 50,
    C: 100, D: 500, M: 1000
  };

  let result = 0;

  for (let i = 0; i < s.length; i++) {
    const curr = map[s[i]];
    const next = map[s[i + 1]]; // undefined if last char

    // Subtraction rule: smaller before larger means subtract
    if (next && curr < next) {
      result -= curr;
    } else {
      result += curr;
    }
  }

  return result;
}
```

**Complexity:**
- Time: O(n) — single pass through the string
- Space: O(1) — the map has a fixed 7 entries

#hash-table #string

---

## [Two Sum](https://leetcode.com/problems/two-sum/description/) 🟡

Given an array of integers `nums` and a target integer, return the indices of the two numbers that add up to the target. Each input has exactly one solution; the same element cannot be used twice.

> [!tip] Key Insight
> Instead of checking every pair (O(n²)), use a hash table to store each number's index as you iterate. For each number, check if its complement (`target - num`) already exists in the map. If yes, you found your pair in O(1).

**Step-by-step approach:**
1. Create an empty hash map (`num → index`).
2. Iterate through the array with index `i`.
3. Compute `complement = target - nums[i]`.
4. If `complement` exists in the map, return `[map[complement], i]`.
5. Otherwise, store `nums[i] → i` in the map.

```js
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
function twoSum(nums, target) {
  // Maps a number value to its index
  const seen = new Map();

  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];

    if (seen.has(complement)) {
      // Found the pair — return both indices
      return [seen.get(complement), i];
    }

    // Store current number for future lookups
    seen.set(nums[i], i);
  }
}
```

**Complexity:**
- Time: O(n) — single pass
- Space: O(n) — hash map stores up to n entries

#hash-table #complement-lookup

---

## [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/description/) 🟡

Given an integer array `nums`, return `true` if any value appears at least twice, and `false` if every element is distinct.

> [!tip] Key Insight
> Use a Set (or hash table) to track seen values. As soon as you encounter a value already in the set, a duplicate exists. A Set gives O(1) lookup and insert.

**Step-by-step approach:**
1. Create an empty Set.
2. Iterate through each number.
3. If the number is already in the set, return `true`.
4. Otherwise, add it to the set.
5. If the loop completes without a match, return `false`.

```js
/**
 * @param {number[]} nums
 * @return {boolean}
 */
function containsDuplicate(nums) {
  const seen = new Set();

  for (const num of nums) {
    if (seen.has(num)) return true; // Duplicate found
    seen.add(num);
  }

  return false; // All elements were unique
}
```

**Complexity:**
- Time: O(n) — single pass
- Space: O(n) — set stores up to n distinct values

#hash-table #set #duplicates

---

## [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/description/) 🟢

Given a string `s`, find the first non-repeating character and return its index. If none exists, return -1.

> [!tip] Key Insight
> Two-pass approach: first pass builds a frequency map (character → count). Second pass finds the first character with count === 1. Both passes are O(n), keeping overall complexity linear.

**Step-by-step approach:**
1. Build a frequency map by iterating through the string once.
2. Iterate through the string a second time.
3. Return the index of the first character whose count in the map is 1.
4. If no such character is found, return -1.

```js
/**
 * @param {string} s
 * @return {number}
 */
function firstUniqChar(s) {
  // Pass 1: count frequency of each character
  const freq = new Map();
  for (const char of s) {
    freq.set(char, (freq.get(char) ?? 0) + 1);
  }

  // Pass 2: find first character with frequency 1
  for (let i = 0; i < s.length; i++) {
    if (freq.get(s[i]) === 1) return i;
  }

  return -1;
}
```

**Complexity:**
- Time: O(n) — two linear passes
- Space: O(1) — at most 26 lowercase Latin letters in the map

#hash-table #frequency-count #string

---

## [Valid Anagram](https://leetcode.com/problems/valid-anagram/) 🟡

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s` (i.e., both strings contain the same characters with the same frequencies).

> [!tip] Key Insight
> Count character frequencies in both strings using hash tables. Two strings are anagrams if and only if their frequency maps are identical. Early exit if lengths differ.

**Step-by-step approach:**
1. If lengths differ, immediately return `false`.
2. Build a frequency map for string `s`.
3. Iterate through `t`, decrementing counts in the map.
4. If a character in `t` has count 0 (or doesn't exist in the map), return `false`.
5. Return `true` if all counts balanced out.

```js
/**
 * @param {string} s
 * @param {string} t
 * @return {boolean}
 */
function isAnagram(s, t) {
  if (s.length !== t.length) return false;

  const freq = new Map();

  // Count characters in s
  for (const char of s) {
    freq.set(char, (freq.get(char) ?? 0) + 1);
  }

  // Subtract counts using t
  for (const char of t) {
    if (!freq.get(char)) return false; // Missing or exhausted
    freq.set(char, freq.get(char) - 1);
  }

  return true;
}
```

**Complexity:**
- Time: O(n) — two passes over strings of length n
- Space: O(1) — at most 26 characters in the map

#hash-table #string #frequency-count

---

## [Pair of Gloves](https://www.codewars.com/kata/58235a167a8cb37e1a0000db) 🟡

Given an array of gloves (each represented as a color string), count how many matching pairs can be formed. Two gloves form a pair if they have the same color.

> [!tip] Key Insight
> Count the frequency of each glove color using a hash table. Each color contributes `Math.floor(count / 2)` pairs. Sum up all pair counts.

**Step-by-step approach:**
1. Build a frequency map counting occurrences of each glove color.
2. For each color in the map, add `Math.floor(count / 2)` to the total pairs.
3. Return the total.

```js
/**
 * @param {string[]} gloves
 * @return {number}
 */
function numberOfPairs(gloves) {
  const freq = new Map();

  // Count occurrences of each glove color
  for (const glove of gloves) {
    freq.set(glove, (freq.get(glove) ?? 0) + 1);
  }

  let pairs = 0;

  // Each group of 2 forms one pair
  for (const count of freq.values()) {
    pairs += Math.floor(count / 2);
  }

  return pairs;
}
```

**Complexity:**
- Time: O(n) — single pass to build map, one pass over unique keys
- Space: O(k) — k is the number of distinct glove colors

#hash-table #counting #frequency

---

## Stacks & Queues

### Theory — Stacks & Queues

A **stack** is a LIFO (Last-In, First-Out) structure. Think of a stack of plates — you add and remove only from the top.

A **queue** is a FIFO (First-In, First-Out) structure. Think of a line at a checkout — elements enter at the back and leave from the front.

**Key properties:**
- Stack operations: `push` (add to top), `pop` (remove from top), `peek` (view top)
- Queue operations: `enqueue` (add to back), `dequeue` (remove from front), `peek` (view front)
- In JavaScript, arrays support both: use `push`/`pop` for stacks and `push`/`shift` for queues (though `shift` is O(n); use a pointer or a proper deque for performance-critical code)

**Time Complexity:**

| Operation | Stack | Queue |
|-----------|-------|-------|
| Push/Enqueue | O(1) | O(1) |
| Pop/Dequeue  | O(1) | O(1)* |
| Peek         | O(1) | O(1) |
| Search       | O(n) | O(n) |

*O(1) with pointer-based or linked-list queue; O(n) with array `shift()`

Space: O(n)

**When to use in interviews:**
- Stack: matching brackets/parentheses, undo/redo, DFS iteratively, monotonic stack problems (next greater element, daily temperatures)
- Queue: BFS, level-order traversal, scheduling/simulation problems, sliding window maximum

```
Stack (LIFO):          Queue (FIFO):

  ┌───┐ ← push/pop      enqueue →  ┌───┬───┬───┐  → dequeue
  │ 3 │                             │ 1 │ 2 │ 3 │
  ├───┤                             └───┴───┴───┘
  │ 2 │                              front     back
  ├───┤
  │ 1 │
  └───┘
  bottom
```

---

## [English Beggars](https://www.codewars.com/kata/59590976838112bfea0000fa) 🟡

Given an array of values and a number of beggars `n`, distribute the values one-by-one to beggars in a round-robin (circular queue) fashion. Return an array of each beggar's total.

> [!tip] Key Insight
> Simulate a queue by iterating through the values and assigning each to `beggars[i % n]`. The modulo operator naturally cycles through beggar indices, eliminating the need for an actual queue data structure.

**Step-by-step approach:**
1. Initialize an array of `n` zeros for each beggar's total.
2. Iterate through the values array.
3. Add each value to `totals[i % n]` — this cycles through beggars in order.
4. Return the totals array.

```js
/**
 * @param {number[]} values - items to distribute
 * @param {number} n - number of beggars
 * @return {number[]}
 */
function beggars(values, n) {
  if (n === 0 || values.length === 0) return [];

  // Initialize totals for each beggar
  const totals = new Array(n).fill(0);

  // Round-robin distribution using modulo as a virtual queue
  for (let i = 0; i < values.length; i++) {
    totals[i % n] += values[i];
  }

  return totals;
}
```

**Complexity:**
- Time: O(v) — v is the number of values
- Space: O(n) — output array of size n

#queue #simulation #modulo

---

## [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/description/) 🟡

Implement a FIFO queue using only two stacks. Support `push`, `pop`, `peek`, and `empty` operations.

> [!tip] Key Insight
> Use two stacks: an `inbox` (for pushing) and an `outbox` (for popping/peeking). When `outbox` is empty and a pop is needed, transfer all elements from `inbox` to `outbox` — this reversal gives FIFO order. Each element is moved at most once, so amortized cost is O(1).

**Step-by-step approach:**
1. Maintain two arrays: `inbox` and `outbox`.
2. `push`: always push to `inbox`.
3. `pop`/`peek`: if `outbox` is empty, drain all of `inbox` into `outbox` (reversing order). Then pop/peek from `outbox`.
4. `empty`: return `true` only if both stacks are empty.

```js
class MyQueue {
  constructor() {
    this.inbox = [];   // New elements go here
    this.outbox = [];  // Elements are popped from here
  }

  /** @param {number} x */
  push(x) {
    this.inbox.push(x);
  }

  /** @return {number} */
  pop() {
    this._transfer();
    return this.outbox.pop();
  }

  /** @return {number} */
  peek() {
    this._transfer();
    return this.outbox[this.outbox.length - 1];
  }

  /** @return {boolean} */
  empty() {
    return this.inbox.length === 0 && this.outbox.length === 0;
  }

  // Move all inbox items to outbox only when outbox is empty
  _transfer() {
    if (this.outbox.length === 0) {
      while (this.inbox.length > 0) {
        this.outbox.push(this.inbox.pop());
      }
    }
  }
}
```

**Complexity:**
- Time: O(1) amortized per operation (each element crosses stacks at most once)
- Space: O(n) — total elements stored across both stacks

#stack #queue #two-stacks #amortized

---

## [The Supermarket Queue](https://www.codewars.com/kata/57b06f90e298a7b53d000a86) 🟡

Given an array of customer service times and `n` checkout tills, find the total time until all customers have been served (assuming each customer joins the shortest queue).

> [!tip] Key Insight
> Simulate each till as a queue tracking when it becomes free. For each customer, assign them to the till that finishes earliest (minimum value in the tills array). Update that till's finish time by adding the customer's service time.

**Step-by-step approach:**
1. Initialize an array `tills` of size `n` with zeros (all tills free at time 0).
2. For each customer's service time, find the till with the minimum current time.
3. Add the customer's service time to that till.
4. After all customers are assigned, return the maximum value in `tills` (the last till to finish).

```js
/**
 * @param {number[]} customers - service time for each customer
 * @param {number} n - number of tills
 * @return {number}
 */
function queueTime(customers, n) {
  if (customers.length === 0) return 0;

  // Each till tracks when it will be free next
  const tills = new Array(n).fill(0);

  for (const time of customers) {
    // Find the till that becomes free soonest
    const minIndex = tills.indexOf(Math.min(...tills));
    tills[minIndex] += time;
  }

  // The total time is when the last till finishes
  return Math.max(...tills);
}
```

**Complexity:**
- Time: O(c * n) — for each of c customers, we scan n tills
- Space: O(n) — tills array

#queue #simulation #greedy

---

## [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/description/) 🔴

Given an array `temperatures`, for each day find how many days you must wait until a warmer temperature. If no warmer day exists, the answer is 0 for that day.

> [!tip] Key Insight
> Use a **monotonic decreasing stack** of indices. Maintain a stack where temperatures at stored indices are in decreasing order. When a new temperature is warmer than the stack's top, we've found the answer for that day — pop and record the difference in indices.

**Step-by-step approach:**
1. Initialize a result array of zeros and an empty stack (stores indices).
2. Iterate through temperatures with index `i`.
3. While the stack is non-empty and `temperatures[i] > temperatures[stack top]`:
   - Pop the top index `j`.
   - Set `result[j] = i - j`.
4. Push the current index `i` onto the stack.
5. Any indices remaining in the stack have no warmer future day (result stays 0).

```js
/**
 * @param {number[]} temperatures
 * @return {number[]}
 */
function dailyTemperatures(temperatures) {
  const result = new Array(temperatures.length).fill(0);
  const stack = []; // Monotonic decreasing stack of indices

  for (let i = 0; i < temperatures.length; i++) {
    // Pop all days that are colder than today
    while (stack.length > 0 && temperatures[i] > temperatures[stack[stack.length - 1]]) {
      const prevDay = stack.pop();
      result[prevDay] = i - prevDay; // Days waited = index difference
    }

    stack.push(i); // Push current day's index
  }

  return result;
}
```

**Complexity:**
- Time: O(n) — each index is pushed and popped at most once
- Space: O(n) — stack can hold up to n indices

#stack #monotonic-stack

---

## [Min Stack](https://leetcode.com/problems/min-stack/description/) 🔴

Design a stack that supports `push`, `pop`, `top`, and `getMin` — where `getMin` retrieves the minimum element in O(1) time.

> [!tip] Key Insight
> Maintain a second **auxiliary stack** that tracks the current minimum at each level. When you push a value, also push the new minimum (either the value itself or the previous minimum, whichever is smaller). When you pop, pop from both stacks. `getMin` just peeks the auxiliary stack's top.

**Step-by-step approach:**
1. Maintain `stack` (main) and `minStack` (tracks running minimums).
2. `push(val)`: push `val` to main stack; push `min(val, minStack.top)` to minStack.
3. `pop()`: pop from both stacks simultaneously.
4. `top()`: return top of main stack.
5. `getMin()`: return top of minStack.

```js
class MinStack {
  constructor() {
    this.stack = [];    // Main stack
    this.minStack = []; // Tracks current min at each push level
  }

  /** @param {number} val */
  push(val) {
    this.stack.push(val);

    // Track the minimum: either new val or the current minimum
    const currentMin = this.minStack.length === 0
      ? val
      : Math.min(val, this.minStack[this.minStack.length - 1]);

    this.minStack.push(currentMin);
  }

  pop() {
    this.stack.pop();
    this.minStack.pop(); // Keep both stacks in sync
  }

  /** @return {number} */
  top() {
    return this.stack[this.stack.length - 1];
  }

  /** @return {number} */
  getMin() {
    return this.minStack[this.minStack.length - 1];
  }
}
```

**Complexity:**
- Time: O(1) for all operations
- Space: O(n) — two stacks, each up to n elements

#stack #design #auxiliary-stack

---

## Trees

### Theory — Trees

A **tree** is a hierarchical data structure with a root node and subtrees of children, connected by edges. Each node has exactly one parent (except the root, which has none).

**Key terminology:**
- **Root**: topmost node (no parent)
- **Leaf**: node with no children
- **Height**: longest path from root to a leaf
- **Depth**: distance from root to a given node
- **Binary Tree**: each node has at most 2 children (left, right)
- **BST (Binary Search Tree)**: a binary tree where `left < root < right` for all nodes

**Time Complexity (Binary Search Tree — balanced):**

| Operation | Average (balanced) | Worst (skewed) |
|-----------|-------------------|----------------|
| Insert    | O(log n)          | O(n)           |
| Delete    | O(log n)          | O(n)           |
| Search    | O(log n)          | O(n)           |
| Traversal | O(n)              | O(n)           |

Space: O(n) for storage; O(h) for recursive call stack (h = height)

**Traversal orders:**
- **Preorder** (Root → Left → Right): good for copying/serializing a tree
- **Inorder** (Left → Root → Right): produces sorted output for BST
- **Postorder** (Left → Right → Root): good for deletion, evaluating expression trees
- **Level-order** (BFS): good for finding shortest paths, level-based problems

**When to use in interviews:**
- Hierarchical data (file systems, org charts)
- Sorted data with fast search (BST)
- Any problem involving "parent/child" relationships
- DFS/BFS traversal variants are extremely common

```
Binary Search Tree:

        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13

Inorder traversal: 1, 3, 4, 6, 7, 8, 10, 13, 14  (sorted!)
```

---

## [Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/description/) 🟢

Given the root of a binary tree, return the postorder traversal of its nodes' values (Left → Right → Root).

> [!tip] Key Insight
> Postorder visits children before their parent. Use a simple recursive DFS: recurse left, recurse right, then append the current node's value. The call stack naturally handles backtracking.

**Step-by-step approach:**
1. Base case: if node is null, return.
2. Recursively traverse left subtree.
3. Recursively traverse right subtree.
4. Append current node's value to result.

```js
/**
 * @param {TreeNode} root
 * @return {number[]}
 */
function postorderTraversal(root) {
  const result = [];

  function dfs(node) {
    if (!node) return;
    dfs(node.left);   // Left subtree first
    dfs(node.right);  // Right subtree second
    result.push(node.val); // Root last
  }

  dfs(root);
  return result;
}
```

**Complexity:**
- Time: O(n) — visits every node once
- Space: O(h) — recursion stack depth equals tree height; O(log n) balanced, O(n) worst case

#tree #dfs #postorder #recursion

---

## [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/description/) 🟢

Given the root of a binary tree, return its maximum depth — the number of nodes along the longest path from root to the farthest leaf.

> [!tip] Key Insight
> The max depth of a tree equals 1 (for the current node) plus the maximum of the left and right subtree depths. This recursive definition bottoms out at null nodes (depth 0).

**Step-by-step approach:**
1. Base case: if node is null, return 0.
2. Recursively compute the depth of the left subtree.
3. Recursively compute the depth of the right subtree.
4. Return `1 + Math.max(leftDepth, rightDepth)`.

```js
/**
 * @param {TreeNode} root
 * @return {number}
 */
function maxDepth(root) {
  // Base case: empty subtree contributes 0 depth
  if (!root) return 0;

  const leftDepth = maxDepth(root.left);
  const rightDepth = maxDepth(root.right);

  // Current node adds 1 to the deeper subtree's depth
  return 1 + Math.max(leftDepth, rightDepth);
}
```

**Complexity:**
- Time: O(n) — visits every node
- Space: O(h) — recursion stack

#tree #dfs #recursion #depth

---

## [Sum The Tree](https://www.codewars.com/kata/5800580f8f7ddaea13000025) 🟡

Given the root of a binary tree, return the sum of all node values in the tree.

> [!tip] Key Insight
> The sum of a tree equals the current node's value plus the sum of its left subtree plus the sum of its right subtree. This is a clean recursive decomposition — base case is null (contributes 0).

**Step-by-step approach:**
1. Base case: if node is null, return 0.
2. Recursively sum the left subtree.
3. Recursively sum the right subtree.
4. Return `node.value + leftSum + rightSum`.

```js
/**
 * @param {TreeNode} root
 * @return {number}
 */
function sumTree(root) {
  if (!root) return 0; // Null node contributes nothing

  return root.value + sumTree(root.left) + sumTree(root.right);
}
```

**Complexity:**
- Time: O(n) — every node is visited once
- Space: O(h) — recursion stack depth

#tree #recursion #dfs

---

## [Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/description/) 🟢

Given the root of a binary tree, return the inorder traversal of its nodes' values (Left → Root → Right).

> [!tip] Key Insight
> Inorder traversal visits the left subtree fully before the root, then the right subtree. For a BST, this yields values in sorted ascending order — a useful property to remember.

**Step-by-step approach:**
1. Base case: if node is null, return.
2. Recursively traverse left subtree.
3. Append current node's value.
4. Recursively traverse right subtree.

```js
/**
 * @param {TreeNode} root
 * @return {number[]}
 */
function inorderTraversal(root) {
  const result = [];

  function dfs(node) {
    if (!node) return;
    dfs(node.left);          // Visit left first
    result.push(node.val);   // Then root
    dfs(node.right);         // Then right
  }

  dfs(root);
  return result;
}
```

**Complexity:**
- Time: O(n)
- Space: O(h)

#tree #dfs #inorder #recursion

---

## [Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/description/) 🟢

Given the root of a binary tree, return the preorder traversal of its nodes' values (Root → Left → Right).

> [!tip] Key Insight
> Preorder visits the root before any children. This is the natural order for creating a copy of the tree or serializing it — you always see the parent before its children.

**Step-by-step approach:**
1. Base case: if node is null, return.
2. Append current node's value.
3. Recursively traverse left subtree.
4. Recursively traverse right subtree.

```js
/**
 * @param {TreeNode} root
 * @return {number[]}
 */
function preorderTraversal(root) {
  const result = [];

  function dfs(node) {
    if (!node) return;
    result.push(node.val); // Root first
    dfs(node.left);        // Then left
    dfs(node.right);       // Then right
  }

  dfs(root);
  return result;
}
```

**Complexity:**
- Time: O(n)
- Space: O(h)

#tree #dfs #preorder #recursion

---

## [Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/description/) 🟢

Given the root of a BST and an integer `val`, find the node with that value and return its subtree. If the node does not exist, return null.

> [!tip] Key Insight
> Exploit the BST property: if `val < root.val`, the target must be in the left subtree; if `val > root.val`, it's in the right subtree. Each comparison eliminates half the tree, giving O(log n) in a balanced BST.

**Step-by-step approach:**
1. Base case: if node is null, return null (not found).
2. If `val === node.val`, return the current node.
3. If `val < node.val`, recursively search the left subtree.
4. Otherwise, recursively search the right subtree.

```js
/**
 * @param {TreeNode} root
 * @param {number} val
 * @return {TreeNode}
 */
function searchBST(root, val) {
  if (!root) return null; // Value not found

  if (val === root.val) return root; // Found it

  // BST property: go left if smaller, right if larger
  if (val < root.val) return searchBST(root.left, val);
  return searchBST(root.right, val);
}
```

**Complexity:**
- Time: O(log n) balanced / O(n) worst case (skewed tree)
- Space: O(h) recursion stack

#tree #bst #binary-search #recursion

---

## [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/description/) 🟡

Given the root of a binary tree, invert it (mirror it) and return the root. Every node's left and right children are swapped at every level.

> [!tip] Key Insight
> Recursively swap the left and right children of every node. The base case is a null node (nothing to swap). After swapping, recursively invert both subtrees.

**Step-by-step approach:**
1. Base case: if node is null, return null.
2. Swap `node.left` and `node.right`.
3. Recursively invert the (new) left subtree.
4. Recursively invert the (new) right subtree.
5. Return the node.

```js
/**
 * @param {TreeNode} root
 * @return {TreeNode}
 */
function invertTree(root) {
  if (!root) return null;

  // Swap children at the current level
  [root.left, root.right] = [root.right, root.left];

  // Recursively invert both subtrees
  invertTree(root.left);
  invertTree(root.right);

  return root;
}
```

**Complexity:**
- Time: O(n) — every node visited once
- Space: O(h) — recursion stack

#tree #recursion #dfs

---

## [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/description/) 🔴

Given `n` nodes (0 to n-1) and a list of undirected edges forming a tree, find all roots that minimize the tree's height. Return their node labels.

> [!tip] Key Insight
> The optimal roots are always the **centroids** of the tree — at most 2 nodes. Use a topological sort approach: iteratively remove leaf nodes (degree 1) layer by layer, like peeling an onion, until 1 or 2 nodes remain. Those are your answer.

**Step-by-step approach:**
1. Build an adjacency list and a degree array.
2. Collect all initial leaves (nodes with degree 1) into a queue.
3. Iteratively trim leaves: while more than 2 nodes remain, remove all current leaves, decrement neighbor degrees, add new leaves (neighbors that now have degree 1) to the queue.
4. Return the remaining nodes.

```js
/**
 * @param {number} n
 * @param {number[][]} edges
 * @return {number[]}
 */
function findMinHeightTrees(n, edges) {
  if (n === 1) return [0];

  // Build adjacency list
  const adj = Array.from({ length: n }, () => new Set());
  for (const [a, b] of edges) {
    adj[a].add(b);
    adj[b].add(a);
  }

  // Start with all leaf nodes (degree 1)
  let leaves = [];
  for (let i = 0; i < n; i++) {
    if (adj[i].size === 1) leaves.push(i);
  }

  let remainingNodes = n;

  // Peel leaves layer by layer until 1 or 2 nodes remain (the centroids)
  while (remainingNodes > 2) {
    remainingNodes -= leaves.length;
    const newLeaves = [];

    for (const leaf of leaves) {
      const neighbor = [...adj[leaf]][0]; // Leaf has exactly one neighbor
      adj[neighbor].delete(leaf);         // Remove the leaf

      if (adj[neighbor].size === 1) {
        newLeaves.push(neighbor); // Neighbor became a new leaf
      }
    }

    leaves = newLeaves;
  }

  return leaves;
}
```

**Complexity:**
- Time: O(n) — each node and edge processed at most once
- Space: O(n) — adjacency list

#tree #topological-sort #bfs #graph #centroid

---

## Graphs

### Theory — Graphs

A **graph** is a collection of nodes (vertices) connected by edges. Unlike trees, graphs can have cycles, multiple paths between nodes, and disconnected components.

**Types:**
- **Directed** (digraph): edges have direction (A → B does not imply B → A)
- **Undirected**: edges are bidirectional
- **Weighted**: edges have costs/distances
- **Unweighted**: all edges are equal
- **DAG**: Directed Acyclic Graph — directed with no cycles (used in topological sort)

**Representations:**
- **Adjacency List**: `Map<node, [neighbors]>` — efficient for sparse graphs; O(V + E) space
- **Adjacency Matrix**: 2D boolean array — efficient for dense graphs or quick edge-existence checks; O(V²) space

**Time Complexity:**

| Operation              | Adjacency List | Adjacency Matrix |
|------------------------|----------------|-----------------|
| Add vertex             | O(1)           | O(V²)           |
| Add edge               | O(1)           | O(1)            |
| Check edge existence   | O(degree)      | O(1)            |
| BFS / DFS traversal    | O(V + E)       | O(V²)           |

**When to use in interviews:**
- Network connectivity problems (are nodes reachable?)
- Finding shortest paths (BFS for unweighted)
- Detecting cycles
- Topological ordering of dependencies
- Counting connected components

```
Directed Graph (adjacency list):

  0 ──► 1 ──► 3
  │     │
  └──►  2 ──► 4

adj[0] = [1, 2]
adj[1] = [3, 2]
adj[2] = [4]
adj[3] = []
adj[4] = []
```

---

## [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/description/) 🟡

Given `n` nodes, a list of bidirectional edges, a `source`, and a `destination`, return `true` if a valid path exists from source to destination.

> [!tip] Key Insight
> Use BFS or DFS from the source node. Maintain a `visited` set to avoid revisiting nodes. If you reach the destination during traversal, return `true`. If traversal exhausts without reaching it, return `false`.

**Step-by-step approach:**
1. Build an adjacency list from the edges.
2. Use a BFS queue initialized with `source`.
3. Mark nodes as visited when added to the queue.
4. For each dequeued node, if it equals `destination`, return `true`.
5. Add all unvisited neighbors to the queue.
6. If the queue empties, return `false`.

```js
/**
 * @param {number} n
 * @param {number[][]} edges
 * @param {number} source
 * @param {number} destination
 * @return {boolean}
 */
function validPath(n, edges, source, destination) {
  // Build adjacency list
  const adj = Array.from({ length: n }, () => []);
  for (const [a, b] of edges) {
    adj[a].push(b);
    adj[b].push(a);
  }

  const visited = new Set([source]);
  const queue = [source];

  while (queue.length > 0) {
    const node = queue.shift();

    if (node === destination) return true;

    for (const neighbor of adj[node]) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push(neighbor);
      }
    }
  }

  return false;
}
```

**Complexity:**
- Time: O(V + E) — BFS visits all vertices and edges once
- Space: O(V + E) — adjacency list + visited set + queue

#graph #bfs #dfs #connectivity

---

## [Number of Provinces](https://leetcode.com/problems/number-of-provinces/description/) 🔴

Given an `n x n` adjacency matrix where `isConnected[i][j] = 1` means cities `i` and `j` are directly connected, find the number of provinces (connected components).

> [!tip] Key Insight
> Use DFS (or Union-Find) to count connected components. Start a DFS from each unvisited city — one DFS call explores an entire province. Count how many times you start a fresh DFS.

**Step-by-step approach:**
1. Initialize a `visited` set and a `provinces` counter.
2. For each city `i`, if not visited, increment `provinces` and run DFS from `i`.
3. DFS: mark the city visited, then recursively DFS all its directly connected unvisited neighbors (check the row in the matrix).
4. Return `provinces`.

```js
/**
 * @param {number[][]} isConnected
 * @return {number}
 */
function findCircleNum(isConnected) {
  const n = isConnected.length;
  const visited = new Set();
  let provinces = 0;

  function dfs(city) {
    visited.add(city);

    // Check every other city for a direct connection
    for (let neighbor = 0; neighbor < n; neighbor++) {
      if (isConnected[city][neighbor] === 1 && !visited.has(neighbor)) {
        dfs(neighbor);
      }
    }
  }

  for (let i = 0; i < n; i++) {
    if (!visited.has(i)) {
      provinces++;   // New connected component found
      dfs(i);
    }
  }

  return provinces;
}
```

**Complexity:**
- Time: O(n²) — we examine every cell of the matrix
- Space: O(n) — visited set + recursion stack

#graph #dfs #union-find #connected-components

---

## [Find the Town Judge](https://leetcode.com/problems/find-the-town-judge/description/) 🟡

Among `n` people, a potential "town judge" is trusted by everyone else but trusts nobody. Given a list of `[a, b]` pairs meaning "a trusts b", find the judge or return -1.

> [!tip] Key Insight
> Model this as a directed graph problem using **in-degree** and **out-degree**. The judge has in-degree = `n - 1` (everyone else trusts them) and out-degree = 0 (trusts nobody). Track both counts, then find the person satisfying both conditions.

**Step-by-step approach:**
1. Create two arrays: `inDegree` and `outDegree` of size `n + 1`.
2. For each trust pair `[a, b]`: increment `outDegree[a]` and `inDegree[b]`.
3. Find person `i` where `inDegree[i] === n - 1` and `outDegree[i] === 0`.
4. Return that person, or -1 if none found.

```js
/**
 * @param {number} n
 * @param {number[][]} trust
 * @return {number}
 */
function findJudge(n, trust) {
  const inDegree = new Array(n + 1).fill(0);   // Number of people who trust i
  const outDegree = new Array(n + 1).fill(0);  // Number of people i trusts

  for (const [a, b] of trust) {
    outDegree[a]++;
    inDegree[b]++;
  }

  for (let i = 1; i <= n; i++) {
    // Judge is trusted by everyone (n-1) and trusts no one (0)
    if (inDegree[i] === n - 1 && outDegree[i] === 0) {
      return i;
    }
  }

  return -1;
}
```

**Complexity:**
- Time: O(V + E) — process all trust pairs + scan all nodes
- Space: O(V) — two arrays of size n

#graph #in-degree #out-degree

---

## [Minimum Number of Vertices to Reach All Nodes](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/description/) 🔴

Given a directed acyclic graph with `n` vertices and a list of directed edges, find the smallest set of vertices from which all nodes are reachable.

> [!tip] Key Insight
> Any node with at least one incoming edge can be reached from another node — so it does NOT need to be in our starting set. Nodes with **zero incoming edges** have no predecessor, meaning they can only be reached if we start from them. The answer is simply all nodes with in-degree 0.

**Step-by-step approach:**
1. Create an array `inDegree` of size `n` initialized to 0.
2. For each edge `[a, b]`, increment `inDegree[b]`.
3. Collect all nodes where `inDegree[i] === 0`.
4. Return that collection.

```js
/**
 * @param {number} n
 * @param {number[][]} edges
 * @return {number[]}
 */
function findSmallestSetOfVertices(n, edges) {
  const inDegree = new Array(n).fill(0);

  // Count incoming edges for each node
  for (const [, dest] of edges) {
    inDegree[dest]++;
  }

  // All nodes with no incoming edges must be starting points
  const result = [];
  for (let i = 0; i < n; i++) {
    if (inDegree[i] === 0) result.push(i);
  }

  return result;
}
```

**Complexity:**
- Time: O(V + E) — process edges + scan vertices
- Space: O(V) — inDegree array

#graph #in-degree #dag #topological-sort

---

## Linked Lists

### Theory — Linked Lists

A **linked list** is a linear data structure where elements (nodes) are stored non-contiguously in memory. Each node contains a value and a pointer to the next node.

**Types:**
- **Singly linked**: each node points only to the next
- **Doubly linked**: each node points to both next and previous
- **Circular**: the last node points back to the head

**Key properties:**
- No random access (must traverse from head)
- Efficient insertions/deletions at known positions (no shifting needed)
- Dynamic size (unlike arrays)

**Time Complexity:**

| Operation         | Singly Linked List |
|-------------------|--------------------|
| Access (by index) | O(n)               |
| Search            | O(n)               |
| Insert (at head)  | O(1)               |
| Insert (at tail)  | O(n) / O(1) w/ tail ptr |
| Delete (known node) | O(1)             |
| Delete (by value) | O(n)               |

Space: O(n)

**When to use in interviews:**
- Problems involving reordering, reversal, or partial deletion of a sequence
- Cycle detection (Floyd's algorithm)
- Finding the middle element (slow/fast pointer technique)
- Implementing stacks, queues, or LRU caches
- When insertion/deletion at arbitrary positions is more important than random access

```
Singly Linked List:

head
  │
  ▼
┌───┬──┐   ┌───┬──┐   ┌───┬──┐   ┌───┬──┐
│ 1 │ ─┼──►│ 2 │ ─┼──►│ 3 │ ─┼──►│ 4 │∅ │
└───┴──┘   └───┴──┘   └───┴──┘   └───┴──┘

Doubly Linked List:

┌──┬───┬──┐   ┌──┬───┬──┐   ┌──┬───┬──┐
│∅ │ 1 │ ─┼──►│◄─│ 2 │ ─┼──►│◄─│ 3 │∅ │
└──┴───┴──┘   └──┴───┴──┘   └──┴───┴──┘
```

---

## [Delete Node in a Linked List](https://leetcode.com/problems/delete-node-in-a-linked-list/description/) 🟡

Given access only to a node in the middle of a singly linked list (not the head), delete it. You are guaranteed it is not the tail.

> [!tip] Key Insight
> You can't access the previous node to update its pointer. Instead, **copy the next node's value** into the current node, then skip over the next node. This effectively "deletes" the current node by overwriting it with its successor.

**Step-by-step approach:**
1. Copy the value of `node.next` into `node.val`.
2. Set `node.next = node.next.next` to skip the now-duplicated node.

```js
/**
 * @param {ListNode} node - the node to delete (not the tail)
 */
function deleteNode(node) {
  // Copy successor's value into current node
  node.val = node.next.val;

  // Skip the now-duplicated successor node
  node.next = node.next.next;
}
```

**Complexity:**
- Time: O(1) — constant operations
- Space: O(1)

#linked-list #copy-trick

---

## [Design Linked List](https://leetcode.com/problems/design-linked-list/) 🟡

Design a singly linked list supporting: `get(index)`, `addAtHead(val)`, `addAtTail(val)`, `addAtIndex(index, val)`, and `deleteAtIndex(index)`.

> [!tip] Key Insight
> Use a **dummy head node** to simplify edge cases — adding/deleting at the head becomes the same as any other insertion since there's always a node before the first real node. Track `size` for bounds checking.

**Step-by-step approach:**
1. Create a `Node` class with `val` and `next`.
2. Initialize a dummy head node and a `size` counter.
3. For `get(index)`: traverse from dummy.next to the index-th node.
4. For insertions: traverse to the node just before the target position, then rewire pointers.
5. For deletion: traverse to the node before the target, then skip the target node.

```js
class ListNode {
  constructor(val = 0, next = null) {
    this.val = val;
    this.next = next;
  }
}

class MyLinkedList {
  constructor() {
    this.dummy = new ListNode(0); // Sentinel node simplifies edge cases
    this.size = 0;
  }

  /** @param {number} index @return {number} */
  get(index) {
    if (index < 0 || index >= this.size) return -1;
    let curr = this.dummy.next;
    for (let i = 0; i < index; i++) curr = curr.next;
    return curr.val;
  }

  /** @param {number} val */
  addAtHead(val) {
    this.addAtIndex(0, val);
  }

  /** @param {number} val */
  addAtTail(val) {
    this.addAtIndex(this.size, val);
  }

  /** @param {number} index @param {number} val */
  addAtIndex(index, val) {
    if (index < 0 || index > this.size) return;

    // Navigate to the node just before the insertion point
    let prev = this.dummy;
    for (let i = 0; i < index; i++) prev = prev.next;

    prev.next = new ListNode(val, prev.next); // Insert new node
    this.size++;
  }

  /** @param {number} index */
  deleteAtIndex(index) {
    if (index < 0 || index >= this.size) return;

    let prev = this.dummy;
    for (let i = 0; i < index; i++) prev = prev.next;

    prev.next = prev.next.next; // Skip the target node
    this.size--;
  }
}
```

**Complexity:**
- Time: O(n) for get/add/delete by index; O(1) for addAtHead/addAtTail
- Space: O(n) — n nodes stored

#linked-list #design #dummy-head

---

## [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/description/) 🟢

Given the head of a singly linked list, return the middle node. If the list has even length, return the second middle node.

> [!tip] Key Insight
> Use the **slow/fast pointer** (Floyd's) technique. `slow` moves one step at a time, `fast` moves two. When `fast` reaches the end, `slow` is at the middle. This finds the middle in a single pass without knowing the length upfront.

**Step-by-step approach:**
1. Initialize both `slow` and `fast` at the head.
2. While `fast` and `fast.next` are not null: move `slow` one step, `fast` two steps.
3. Return `slow` — it points to the middle node.

```js
/**
 * @param {ListNode} head
 * @return {ListNode}
 */
function middleNode(head) {
  let slow = head;
  let fast = head;

  // fast moves 2x speed — when fast ends, slow is at middle
  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;
  }

  return slow;
}
```

**Complexity:**
- Time: O(n) — single pass
- Space: O(1) — only two pointers

#linked-list #slow-fast-pointers #two-pointers

---

## [Remove Linked List Elements](https://leetcode.com/problems/remove-linked-list-elements/description/) 🔴

Given the head of a linked list and an integer `val`, remove all nodes with `Node.val === val` and return the new head.

> [!tip] Key Insight
> Use a **dummy head** node pointing to the real head — this unifies the edge case of removing the head node with removing any other node. Traverse with a `prev` pointer; when you find a node to remove, skip it by updating `prev.next`.

**Step-by-step approach:**
1. Create a dummy node pointing to head.
2. Set `curr = dummy`.
3. While `curr.next` is not null:
   - If `curr.next.val === val`, skip it: `curr.next = curr.next.next`.
   - Otherwise, advance `curr = curr.next`.
4. Return `dummy.next`.

```js
/**
 * @param {ListNode} head
 * @param {number} val
 * @return {ListNode}
 */
function removeElements(head, val) {
  const dummy = { val: -1, next: head }; // Dummy simplifies head removal
  let curr = dummy;

  while (curr.next !== null) {
    if (curr.next.val === val) {
      curr.next = curr.next.next; // Skip the unwanted node
    } else {
      curr = curr.next; // Only advance if no deletion occurred
    }
  }

  return dummy.next;
}
```

**Complexity:**
- Time: O(n) — single pass
- Space: O(1) — in-place with pointers

#linked-list #dummy-head #pointer-manipulation

---

## [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/description/) 🟢

Given the head of a linked list, determine if it contains a cycle (a node whose `next` pointer is revisited).

> [!tip] Key Insight
> **Floyd's Cycle Detection** (tortoise and hare): use a slow pointer (1 step) and a fast pointer (2 steps). If there's a cycle, the fast pointer will eventually lap the slow pointer and they will meet. If there's no cycle, fast reaches null.

**Step-by-step approach:**
1. Initialize `slow` and `fast` at head.
2. While `fast` and `fast.next` are not null: advance `slow` by 1, `fast` by 2.
3. If `slow === fast` at any point, there is a cycle — return `true`.
4. If the loop exits normally, return `false`.

```js
/**
 * @param {ListNode} head
 * @return {boolean}
 */
function hasCycle(head) {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow.next;       // Tortoise: 1 step
    fast = fast.next.next;  // Hare: 2 steps

    if (slow === fast) return true; // They met — cycle detected
  }

  return false; // fast reached end — no cycle
}
```

**Complexity:**
- Time: O(n) — at most n steps before meeting or reaching null
- Space: O(1) — only two pointers (no extra storage)

#linked-list #slow-fast-pointers #cycle-detection #floyd

---

## [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/description/) 🟡

Given the head of a singly linked list, reverse the list and return the new head.

> [!tip] Key Insight
> Iterative approach: maintain three pointers — `prev`, `curr`, and `next`. At each step, reverse the current node's pointer to point backwards, then advance all three pointers forward. When `curr` is null, `prev` is the new head.

**Step-by-step approach:**
1. Initialize `prev = null`, `curr = head`.
2. While `curr` is not null:
   - Save `next = curr.next`.
   - Reverse: `curr.next = prev`.
   - Advance: `prev = curr`, `curr = next`.
3. Return `prev` (the new head).

```js
/**
 * @param {ListNode} head
 * @return {ListNode}
 */
function reverseList(head) {
  let prev = null;
  let curr = head;

  while (curr !== null) {
    const next = curr.next; // Save next before overwriting
    curr.next = prev;       // Reverse the pointer
    prev = curr;            // Move prev forward
    curr = next;            // Move curr forward
  }

  return prev; // prev is now the new head
}
```

**Complexity:**
- Time: O(n) — single pass
- Space: O(1) — only three pointers

#linked-list #reversal #iterative

---

## [Delete the Middle Node](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/description/) 🔴

Given the head of a linked list, delete the middle node (floor of n/2 index) and return the modified head.

> [!tip] Key Insight
> Combine the **slow/fast pointer** technique with a `prev` pointer. While finding the middle, also track the node just before it. When `fast` reaches the end, `slow` is at the middle and `prev` is one step behind — use `prev` to skip the middle node.

**Step-by-step approach:**
1. Handle edge case: if only one node, return null.
2. Initialize `prev = null`, `slow = head`, `fast = head`.
3. While `fast` and `fast.next` are not null: advance `prev = slow`, then `slow` and `fast` as usual.
4. Skip the middle: `prev.next = slow.next`.
5. Return `head`.

```js
/**
 * @param {ListNode} head
 * @return {ListNode}
 */
function deleteMiddle(head) {
  // Edge case: single node has no middle to preserve
  if (!head || !head.next) return null;

  let prev = null;
  let slow = head;
  let fast = head;

  // Advance until fast reaches end; slow lands on middle
  while (fast !== null && fast.next !== null) {
    prev = slow;
    slow = slow.next;
    fast = fast.next.next;
  }

  // slow is now the middle node; skip it
  prev.next = slow.next;

  return head;
}
```

**Complexity:**
- Time: O(n) — single pass
- Space: O(1) — three pointers only

#linked-list #slow-fast-pointers #two-pointers #deletion
