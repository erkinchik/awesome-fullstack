> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Алгоритмы]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Strings & Arrays — Coding Interview Practice

> A curated set of 52 LeetCode / Codewars problems focused on string manipulation and array algorithms. Work through them in order: easy problems build intuition; medium problems introduce key patterns; hard problems combine multiple techniques.

---

## Table of Contents

### [[#Core Patterns Overview]]

| Pattern | |
|---------|--|
| [[#Two Pointers]] | |
| [[#Sliding Window]] | |
| [[#Hash Table]] | |
| [[#Binary Search]] | |
| [[#Sorting Tricks]] | |
| [[#Stack]] | |

### Tasks

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#1. Sum of Digits / Digital Root 🟡\|Sum of Digits / Digital Root]] | 🟡 Medium |
| 2 | [[#2. WeIrD StRiNg CaSe 🟢\|WeIrD StRiNg CaSe]] | 🟢 Easy |
| 3 | [[#3. Longest Common Prefix 🟡\|Longest Common Prefix]] | 🟡 Medium |
| 4 | [[#4. Valid Braces 🟡\|Valid Braces]] | 🟡 Medium |
| 5 | [[#5. Valid Anagram 🟡\|Valid Anagram]] | 🟡 Medium |
| 6 | [[#6. String Incrementer 🟡\|String Incrementer]] | 🟡 Medium |
| 7 | [[#7. Shuffle String 🟢\|Shuffle String]] | 🟢 Easy |
| 8 | [[#8. Count Items Matching a Rule 🟢\|Count Items Matching a Rule]] | 🟢 Easy |
| 9 | [[#9. Unique Email Addresses 🟢\|Unique Email Addresses]] | 🟢 Easy |
| 10 | [[#10. Human Readable Time 🟢\|Human Readable Time]] | 🟢 Easy |
| 11 | [[#11. Isomorphic Strings 🟡\|Isomorphic Strings]] | 🟡 Medium |
| 12 | [[#12. Simple Pig Latin 🟢\|Simple Pig Latin]] | 🟢 Easy |
| 13 | [[#13. Replace With Alphabet Position 🟡\|Replace With Alphabet Position]] | 🟡 Medium |
| 14 | [[#14. Replace All Items 🟢\|Replace All Items]] | 🟢 Easy |
| 15 | [[#15. Character with Longest Consecutive Repetition 🟡\|Character with Longest Consecutive Repetition]] | 🟡 Medium |
| 16 | [[#16. Counting Duplicates 🟢\|Counting Duplicates]] | 🟢 Easy |
| 17 | [[#17. Duplicate Encoder 🟡\|Duplicate Encoder]] | 🟡 Medium |
| 18 | [[#18. Title Case 🟢\|Title Case]] | 🟢 Easy |
| 19 | [[#19. Good vs Evil 🟡\|Good vs Evil]] | 🟡 Medium |
| 20 | [[#20. IP Validation 🟢\|IP Validation]] | 🟢 Easy |
| 21 | [[#21. Primes in Numbers 🔴\|Primes in Numbers]] | 🔴 Hard |
| 22 | [[#22. Sums of Parts 🟡\|Sums of Parts]] | 🟡 Medium |
| 23 | [[#23. Which Are In? 🟡\|Which Are In?]] | 🟡 Medium |
| 24 | [[#24. Remove Duplicates from Sorted Array 🟡\|Remove Duplicates from Sorted Array]] | 🟡 Medium |
| 25 | [[#25. Missing Number 🟢\|Missing Number]] | 🟢 Easy |
| 26 | [[#26. Find First and Last Position of Element in Sorted Array 🟡\|Find First and Last Position of Element in Sorted Array]] | 🟡 Medium |
| 27 | [[#27. Eureka (Digit Powers) 🟡\|Eureka (Digit Powers)]] | 🟡 Medium |
| 28 | [[#28. Search Insert Position 🟢\|Search Insert Position]] | 🟢 Easy |
| 29 | [[#29. Find the Unique Number 🟡\|Find the Unique Number]] | 🟡 Medium |
| 30 | [[#30. Intersection of Two Arrays 🔴\|Intersection of Two Arrays]] | 🔴 Hard |
| 31 | [[#31. Pair of Gloves 🟡\|Pair of Gloves]] | 🟡 Medium |
| 32 | [[#32. Longest Harmonious Subsequence 🟡\|Longest Harmonious Subsequence]] | 🟡 Medium |
| 33 | [[#33. Find the Difference 🟢\|Find the Difference]] | 🟢 Easy |
| 34 | [[#34. Sort the Odd 🟡\|Sort the Odd]] | 🟡 Medium |
| 35 | [[#35. Moving Zeros to the End 🟢\|Moving Zeros to the End]] | 🟢 Easy |
| 36 | [[#36. Filter Elements from Array 🟡\|Filter Elements from Array]] | 🟡 Medium |
| 37 | [[#37. Flatten and Sort an Array 🟢\|Flatten and Sort an Array]] | 🟢 Easy |
| 38 | [[#38. Flatten 🟢\|Flatten]] | 🟢 Easy |
| 39 | [[#39. Count IP Addresses 🔴\|Count IP Addresses]] | 🔴 Hard |
| 40 | [[#40. List Filtering 🟢\|List Filtering]] | 🟢 Easy |
| 41 | [[#41. Unique in Order 🟡\|Unique in Order]] | 🟡 Medium |
| 42 | [[#42. Binary Search 🟢\|Binary Search]] | 🟢 Easy |
| 43 | [[#43. Directions Reduction 🟡\|Directions Reduction]] | 🟡 Medium |
| 44 | [[#44. Best Travel 🟡\|Best Travel]] | 🟡 Medium |
| 45 | [[#45. Wave Sorting 🟡\|Wave Sorting]] | 🟡 Medium |
| 46 | [[#46. Maximum Subarray Sum (Kadane's) 🔴\|Maximum Subarray Sum (Kadane's)]] | 🔴 Hard |
| 47 | [[#47. Merge Two Sorted Lists 🟡\|Merge Two Sorted Lists]] | 🟡 Medium |
| 48 | [[#48. Build Tower 🟡\|Build Tower]] | 🟡 Medium |
| 49 | [[#49. Build Tower Advanced 🔴\|Build Tower Advanced]] | 🔴 Hard |
| 50 | [[#50. Run-Length Encoding 🟡\|Run-Length Encoding]] | 🟡 Medium |
| 51 | [[#51. FizzBuzz — Data-Driven / Extensible Refactor 🟢\|FizzBuzz — Data-Driven Refactor]] | 🟢 Easy |
| 52 | [[#52. Remove Duplicates from an Array 🟢\|Remove Duplicates from an Array]] | 🟢 Easy |

---

## Core Patterns Overview

### Two Pointers

Use two index variables that move through an array (or string) — usually from both ends toward the middle, or both moving forward at different speeds. The key benefit is reducing an O(n²) brute-force nested loop to O(n).

**When to reach for it:** sorted arrays, finding pairs that satisfy a condition, removing duplicates in-place, reversing in-place.

**Template:**
```js
let left = 0, right = arr.length - 1;
while (left < right) {
  // evaluate arr[left] and arr[right]
  // move left++, right--, or both
}
```

---

### Sliding Window

Maintain a contiguous subarray (the "window") and slide it across the input rather than recomputing from scratch each step. Reduces O(n²) to O(n) for subarray/substring problems.

**When to reach for it:** longest/shortest substring with constraint, fixed-size subarray sums, counting distinct characters.

**Template:**
```js
let left = 0, windowState = {};
for (let right = 0; right < arr.length; right++) {
  // expand window: add arr[right] to state
  while (/* window violates constraint */) {
    // shrink window: remove arr[left] from state
    left++;
  }
  // update answer
}
```

---

### Hash Table

Trade memory for speed. Store counts, mappings, or "seen" flags in an object or `Map`/`Set` to achieve O(1) lookups instead of O(n) linear scans.

**When to reach for it:** frequency counts, two-sum style lookups, detecting duplicates, building character maps for anagram / isomorphic problems.

**Template:**
```js
const freq = {};
for (const ch of str) {
  freq[ch] = (freq[ch] ?? 0) + 1;
}
```

---

### Binary Search

When the input is sorted (or the answer space is monotonic), binary search finds an element in O(log n) by halving the search range each iteration.

**When to reach for it:** sorted array lookups, finding boundaries, search-insert position, first/last occurrence.

**Template:**
```js
let lo = 0, hi = arr.length - 1;
while (lo <= hi) {
  const mid = lo + Math.floor((hi - lo) / 2);
  if (arr[mid] === target) return mid;
  else if (arr[mid] < target) lo = mid + 1;
  else hi = mid - 1;
}
return -1;
```

> [!warning] Off-by-one errors
> Use `lo + Math.floor((hi - lo) / 2)` instead of `(lo + hi) / 2` to avoid integer overflow (matters in compiled languages; good habit in JS too).

---

### Sorting Tricks

Sorting costs O(n log n) but often simplifies comparisons dramatically — anagram detection, finding medians, merging lists.

**Common trick:** sort both strings/arrays and compare as strings with `.join('')` or direct equality.

---

### Stack

A LIFO structure perfect for problems with "matching" or "nesting" — brackets, undo operations, direction cancellation.

**Template:**
```js
const stack = [];
for (const item of input) {
  if (/* item cancels stack top */) stack.pop();
  else stack.push(item);
}
```

---

## 1. Sum of Digits / Digital Root 🟡

**Link:** https://www.codewars.com/kata/541c8630095125aba6000c00

**Problem:** Given a non-negative integer, find its digital root — repeatedly sum its digits until you have a single digit.

**Key insight:**

> [!tip] Math shortcut
> The digital root of any number `n > 0` equals `1 + (n - 1) % 9`. This is derived from the properties of modular arithmetic base 10. No loops needed — O(1).

**Approach:**
1. Handle the edge case: if `n === 0`, return `0`.
2. Otherwise return `1 + (n - 1) % 9`.
3. Alternatively (for clarity): convert to string, split into digits, sum, repeat until single digit.

**JavaScript solution:**
```js
function digitalRoot(n) {
  // Math shortcut: digital root formula
  if (n === 0) return 0;
  return 1 + (n - 1) % 9;
}

// Iterative approach (easier to understand):
function digitalRootIterative(n) {
  while (n >= 10) {
    n = String(n)
      .split('')
      .reduce((sum, d) => sum + Number(d), 0);
  }
  return n;
}
```

> [!note] Alternative
> The iterative version is self-documenting and fine for interviews. Use the formula version to impress.

**Complexity:** O(1) (formula) / O(log n) (iterative — number of digits shrinks each pass)
**Space:** O(1)

`#math` `#strings` `#reduce`

---

## 2. WeIrD StRiNg CaSe 🟢

**Link:** https://www.codewars.com/kata/52b757663a95b11b3d00062d/javascript

**Problem:** Given a string, uppercase every odd-indexed character and lowercase every even-indexed character (0-based).

**Key insight:**

> [!tip]
> Treat the string as an array of characters. Use the character's index modulo 2 to decide case.

**Approach:**
1. Split the string into an array of characters.
2. Map each character: if index is even → `toLowerCase`, if odd → `toUpperCase`.
3. Join back to a string.

**JavaScript solution:**
```js
function toWeirdCase(str) {
  return str
    .split('')
    .map((char, i) => i % 2 === 0 ? char.toLowerCase() : char.toUpperCase())
    .join('');
}
```

> [!warning] Common mistake
> The problem counts position within each word, not within the whole string. Re-read the kata — if each word resets, apply the transform word-by-word.

**Complexity:** O(n) where n = string length
**Space:** O(n)

`#strings` `#map`

---

## 3. Longest Common Prefix 🟡

**Link:** https://leetcode.com/problems/longest-common-prefix/description/

**Problem:** Find the longest common prefix string among an array of strings. Return `""` if none exists.

**Key insight:**

> [!tip] Vertical scanning
> Sort the array. After sorting, only the first and last strings can differ the most — the common prefix of all strings must be a prefix of both. Compare only those two.

**Approach:**
1. If the array is empty, return `""`.
2. Sort the array lexicographically.
3. Take the first and last strings.
4. Walk character by character until they diverge or one ends.
5. Return the matched prefix.

**JavaScript solution:**
```js
function longestCommonPrefix(strs) {
  if (!strs.length) return '';

  // Sort so most different strings are at ends
  strs.sort();
  const first = strs[0];
  const last = strs[strs.length - 1];
  let i = 0;

  while (i < first.length && first[i] === last[i]) {
    i++;
  }

  return first.slice(0, i);
}
```

> [!note] Alternative — horizontal scanning
> Start with `strs[0]` as the prefix candidate. For each subsequent string, shrink the prefix until it matches the string's start. Cleaner but slightly slower in the worst case.

**Complexity:** O(n log n + m) where n = array length, m = length of shortest string
**Space:** O(1) extra (sort is in-place)

`#strings` `#sorting`

---

## 4. Valid Braces 🟡

**Link:** https://www.codewars.com/kata/5277c8a221e209d3f6000b56

**Problem:** Given a string of brackets `()[]{}`, determine if it is valid — every opening bracket has a matching closing bracket in the correct order.

**Key insight:**

> [!tip] Stack is the natural data structure
> Push opening brackets. When a closing bracket is encountered, check if the top of the stack is the matching opener. If not, the string is invalid.

**Approach:**
1. Build a map of closing → opening bracket pairs.
2. Iterate characters: push opening brackets onto the stack.
3. For a closing bracket, pop the stack and verify it matches the expected opener.
4. At the end, the stack must be empty.

**JavaScript solution:**
```js
function validBraces(str) {
  const pairs = { ')': '(', ']': '[', '}': '{' };
  const stack = [];

  for (const ch of str) {
    if ('([{'.includes(ch)) {
      stack.push(ch);
    } else {
      // closing bracket: top of stack must match
      if (stack.pop() !== pairs[ch]) return false;
    }
  }

  return stack.length === 0;
}
```

> [!warning] Common mistake
> Forgetting to check `stack.length === 0` at the end. A string like `"((("` would never fail inside the loop but is invalid.

**Complexity:** O(n)
**Space:** O(n) — worst case all openers on stack

`#stack` `#hash-table`

---

## 5. Valid Anagram 🟡

**Link:** https://leetcode.com/problems/valid-anagram/description/

**Problem:** Determine if string `t` is an anagram of string `s` (same characters, same frequencies, possibly different order).

**Key insight:**

> [!tip] Two approaches
> 1. Sort both strings and compare — simple, O(n log n).
> 2. Build a frequency map for `s`, decrement for `t`, check all zero — O(n).

**Approach (hash table):**
1. If lengths differ, return `false`.
2. Build a frequency count of characters in `s`.
3. For each character in `t`, decrement its count. If it goes below 0, return `false`.
4. Return `true`.

**JavaScript solution:**
```js
function isAnagram(s, t) {
  if (s.length !== t.length) return false;

  const freq = {};
  for (const ch of s) freq[ch] = (freq[ch] ?? 0) + 1;
  for (const ch of t) {
    if (!freq[ch]) return false;
    freq[ch]--;
  }

  return true;
}

// Sorting approach (one-liner, O(n log n)):
const isAnagramSort = (s, t) =>
  s.split('').sort().join('') === t.split('').sort().join('');
```

**Complexity:** O(n) hash table / O(n log n) sort
**Space:** O(1) — at most 26 lowercase letters in the map

`#hash-table` `#sorting` `#strings`

---

## 6. String Incrementer 🟡

**Link:** https://www.codewars.com/kata/54a91a4883a7de5d7800009c

**Problem:** Given a string, increment the trailing number by 1. If no trailing number, append `1`. Preserve leading zeros (e.g., `"foo007"` → `"foo008"`, `"foo099"` → `"foo100"`).

**Key insight:**

> [!tip] Regex extracts the trailing number cleanly
> Use `/(\d+)$/` to capture the trailing digits. The tricky part is preserving leading zeros — pad the incremented number back to the original width.

**Approach:**
1. Use regex to split the string into a non-digit prefix and a trailing digit part.
2. Parse the digit part, add 1.
3. Pad the result back to at least the original digit length (handles `099` → `100`).
4. Concatenate prefix + padded number.

**JavaScript solution:**
```js
function incrementString(str) {
  // Match optional prefix + optional trailing digits
  return str.replace(/(\d+$)/, (match) => {
    const incremented = String(Number(match) + 1);
    // Pad to original length (for cases like '099' → '100', length grows naturally)
    return incremented.padStart(match.length, '0');
  });
  // If no trailing digits, ''.replace() with $ appends '1'
  // But the regex won't match — handle that:
}

// Safer version:
function incrementStringSafe(str) {
  const match = str.match(/(\d+)$/);
  if (!match) return str + '1';

  const numStr = match[1];
  const incremented = String(Number(numStr) + 1);
  const padded = incremented.padStart(numStr.length, '0');
  return str.slice(0, str.length - numStr.length) + padded;
}
```

> [!warning] Edge case
> `"099"` → `"100"`: the incremented number is longer than the original. `padStart` handles this correctly because it only pads if the string is shorter than the target length.

**Complexity:** O(n)
**Space:** O(n)

`#regex` `#strings`

---

## 7. Shuffle String 🟢

**Link:** https://leetcode.com/problems/shuffle-string/description/

**Problem:** Given a string `s` and an array `indices`, return the string where character `s[i]` is placed at `indices[i]`.

**Key insight:**

> [!tip]
> Allocate a result array of the same length and place each character directly at its target index. No sorting needed.

**Approach:**
1. Create an array of the same length.
2. For each index `i`, assign `result[indices[i]] = s[i]`.
3. Join and return.

**JavaScript solution:**
```js
function restoreString(s, indices) {
  const result = new Array(s.length);
  for (let i = 0; i < s.length; i++) {
    result[indices[i]] = s[i];
  }
  return result.join('');
}
```

**Complexity:** O(n)
**Space:** O(n)

`#strings` `#arrays`

---

## 8. Count Items Matching a Rule 🟢

**Link:** https://leetcode.com/problems/count-items-matching-a-rule/description/

**Problem:** Given a list of items `[type, color, name]` and a rule `[ruleKey, ruleValue]`, count how many items match.

**Key insight:**

> [!tip]
> Map `ruleKey` to its index (0, 1, or 2), then filter the array.

**Approach:**
1. Build a mapping: `{ "type": 0, "color": 1, "name": 2 }`.
2. Find the index for `ruleKey`.
3. Filter items where `item[index] === ruleValue` and return the count.

**JavaScript solution:**
```js
function countMatches(items, ruleKey, ruleValue) {
  const keyIndex = { type: 0, color: 1, name: 2 };
  const idx = keyIndex[ruleKey];
  return items.filter(item => item[idx] === ruleValue).length;
}
```

**Complexity:** O(n)
**Space:** O(1)

`#arrays` `#strings`

---

## 9. Unique Email Addresses 🟢

**Link:** https://leetcode.com/problems/unique-email-addresses/description/

**Problem:** Email rules: in the local part, ignore `.` and treat everything after `+` as a comment. Count unique destination addresses.

**Key insight:**

> [!tip]
> Normalize each email by applying the rules, then use a `Set` to count unique results.

**Approach:**
1. For each email, split on `@`.
2. In the local part: remove all `.`, then cut off everything at `+`.
3. Reconstruct with the domain and add to a Set.
4. Return the Set's size.

**JavaScript solution:**
```js
function numUniqueEmails(emails) {
  const seen = new Set();

  for (const email of emails) {
    const [local, domain] = email.split('@');
    const normalized = local
      .split('+')[0]   // ignore everything after +
      .replace(/\./g, ''); // remove all dots
    seen.add(`${normalized}@${domain}`);
  }

  return seen.size;
}
```

**Complexity:** O(n * m) where m = average email length
**Space:** O(n * m)

`#hash-table` `#strings`

---

## 10. Human Readable Time 🟢

**Link:** https://www.codewars.com/kata/52685f7382004e774f0001f7

**Problem:** Convert a number of seconds into a `HH:MM:SS` string.

**Key insight:**

> [!tip]
> Use integer division and modulo to extract hours, minutes, seconds. Pad each unit to 2 digits.

**Approach:**
1. Hours = `Math.floor(seconds / 3600)`.
2. Remaining = `seconds % 3600`.
3. Minutes = `Math.floor(remaining / 60)`.
4. Seconds = `remaining % 60`.
5. Pad each with `String.padStart(2, '0')` and join with `:`.

**JavaScript solution:**
```js
function humanReadableTime(seconds) {
  const h = Math.floor(seconds / 3600);
  const m = Math.floor((seconds % 3600) / 60);
  const s = seconds % 60;
  return [h, m, s].map(n => String(n).padStart(2, '0')).join(':');
}
```

**Complexity:** O(1)
**Space:** O(1)

`#math` `#strings`

---

## 11. Isomorphic Strings 🟡

**Link:** https://leetcode.com/problems/isomorphic-strings/description/

**Problem:** Two strings are isomorphic if characters in `s` can be replaced to get `t`, with each character mapping to exactly one other (bijection).

**Key insight:**

> [!tip] Two maps, not one
> You need both `s→t` and `t→s` maps. A single map allows two different characters in `s` to map to the same character in `t`, which violates bijectivity.

**Approach:**
1. Build two maps: `sToT` and `tToS`.
2. For each position, check consistency: if `sToT[s[i]]` exists and isn't `t[i]`, return false. Same for the reverse map.
3. Record the mapping in both maps.
4. Return true.

**JavaScript solution:**
```js
function isIsomorphic(s, t) {
  const sToT = {}, tToS = {};

  for (let i = 0; i < s.length; i++) {
    const sc = s[i], tc = t[i];

    if (sToT[sc] !== undefined && sToT[sc] !== tc) return false;
    if (tToS[tc] !== undefined && tToS[tc] !== sc) return false;

    sToT[sc] = tc;
    tToS[tc] = sc;
  }

  return true;
}
```

> [!warning] Classic trap
> `"badc"` and `"baba"`: without a reverse map, `b→b` and `a→a` passes, but then `d→b` conflicts because `b` already maps from `b`. The reverse map catches this.

**Complexity:** O(n)
**Space:** O(1) — bounded by alphabet size

`#hash-table` `#strings`

---

## 12. Simple Pig Latin 🟢

**Link:** https://www.codewars.com/kata/520b9d2ad5c005041100000f

**Problem:** Move the first letter of each word to the end and append `"ay"`. Keep punctuation attached to the word.

**Key insight:**

> [!tip]
> Split on spaces, transform each word, rejoin. Use string slicing to move the first character.

**Approach:**
1. Split the string into words.
2. For each word: take `word.slice(1) + word[0] + 'ay'`.
3. Rejoin with spaces.

**JavaScript solution:**
```js
function pigIt(str) {
  return str
    .split(' ')
    .map(word => {
      // If it's punctuation-only, leave it alone
      if (/^[^a-zA-Z]+$/.test(word)) return word;
      return word.slice(1) + word[0] + 'ay';
    })
    .join(' ');
}
```

> [!note] Using reduce
> You can chain this into a single `.split().reduce()` expression, though `.map().join()` is more readable.

**Complexity:** O(n)
**Space:** O(n)

`#strings` `#map`

---

## 13. Replace With Alphabet Position 🟡

**Link:** https://www.codewars.com/kata/546f922b54af40e1e90001da/javascript

**Problem:** Replace each letter in a string with its alphabet position (a=1, b=2, ...). Non-letters are removed. Return numbers joined by spaces.

**Key insight:**

> [!tip]
> `char.toLowerCase().charCodeAt(0) - 96` gives the alphabet position (a=1).

**Approach:**
1. Split into characters.
2. Filter only letters with a regex test.
3. Map each to its position using `charCodeAt`.
4. Join with `' '`.

**JavaScript solution:**
```js
function alphabetPosition(text) {
  return text
    .toLowerCase()
    .split('')
    .filter(c => /[a-z]/.test(c))
    .map(c => c.charCodeAt(0) - 96)
    .join(' ');
}
```

**Complexity:** O(n)
**Space:** O(n)

`#strings` `#map` `#filter`

---

## 14. Replace All Items 🟢

**Link:** https://www.codewars.com/kata/57ae18c6e298a7a6d5000c7a

**Problem:** Given a list of items and two arrays (`before` and `after`), replace each occurrence of `before[i]` in the list with `after[i]`.

**Key insight:**

> [!tip]
> Build a replacement map from `before`/`after` arrays, then map over the item list doing a single O(1) lookup per item.

**Approach:**
1. Build a `Map` or object pairing `before[i] → after[i]`.
2. Map over the items list, replacing each item via the lookup (return original if not found).

**JavaScript solution:**
```js
function replaceAll(list, before, after) {
  const replacements = {};
  before.forEach((item, i) => { replacements[item] = after[i]; });
  return list.map(item => replacements[item] ?? item);
}
```

**Complexity:** O(n + m) where n = list length, m = replacements length
**Space:** O(m)

`#strings` `#hash-table`

---

## 15. Character with Longest Consecutive Repetition 🟡

**Link:** https://www.codewars.com/kata/586d6cefbcc21eed7a001155

**Problem:** Given a string, find the character that repeats consecutively the most times. Return `[character, count]`. Return `["", 0]` for empty string.

**Key insight:**

> [!tip]
> Single pass: track the current run (character + count) and the best run seen so far.

**Approach:**
1. Initialise `best = ["", 0]`, `current = { char: "", count: 0 }`.
2. Walk each character. If it matches the current run's char, increment count. Otherwise start a new run.
3. Update best whenever current count exceeds it.
4. Return best.

**JavaScript solution:**
```js
function longestRepetition(s) {
  if (!s) return ['', 0];

  let bestChar = s[0], bestCount = 1;
  let curChar = s[0], curCount = 1;

  for (let i = 1; i < s.length; i++) {
    if (s[i] === curChar) {
      curCount++;
    } else {
      curChar = s[i];
      curCount = 1;
    }
    if (curCount > bestCount) {
      bestCount = curCount;
      bestChar = curChar;
    }
  }

  return [bestChar, bestCount];
}
```

**Complexity:** O(n)
**Space:** O(1)

`#strings` `#two-pointers` `#counting`

---

## 16. Counting Duplicates 🟢

**Link:** https://www.codewars.com/kata/54bf1c2cd5b56cc47f0007a1

**Problem:** Count the number of distinct characters (case-insensitive) that appear more than once in a string.

**Key insight:**

> [!tip]
> Build a frequency map, then count entries where frequency > 1.

**Approach:**
1. Lowercase the string.
2. Build a frequency map.
3. Count keys with value > 1.

**JavaScript solution:**
```js
function duplicateCount(text) {
  const freq = {};
  for (const ch of text.toLowerCase()) {
    freq[ch] = (freq[ch] ?? 0) + 1;
  }
  return Object.values(freq).filter(v => v > 1).length;
}
```

**Complexity:** O(n)
**Space:** O(1) — bounded by alphabet

`#hash-table` `#strings`

---

## 17. Duplicate Encoder 🟡

**Link:** https://www.codewars.com/kata/54b42f9314d9229fd6000d9c

**Problem:** Return a string where each character is replaced by `(` if it appears once, or `)` if it appears more than once (case-insensitive).

**Key insight:**

> [!tip]
> Two passes: first build the frequency map, then map each character.

**Approach:**
1. Lowercase and build a frequency map.
2. Map each character in the original (lowercased) string to `(` or `)` based on frequency.

**JavaScript solution:**
```js
function duplicateEncode(word) {
  const lower = word.toLowerCase();
  const freq = {};
  for (const ch of lower) freq[ch] = (freq[ch] ?? 0) + 1;
  return lower.split('').map(ch => freq[ch] > 1 ? ')' : '(').join('');
}
```

**Complexity:** O(n)
**Space:** O(1)

`#hash-table` `#strings`

---

## 18. Title Case 🟢

**Link:** https://www.codewars.com/kata/5202ef17a402dd033c000009

**Problem:** Capitalize the first letter of each word in a string. Words are separated by spaces.

**Key insight:**

> [!tip]
> Split on spaces, capitalize first character of each word, lowercase the rest.

**Approach:**
1. Split on `' '`.
2. Map each word: `word[0].toUpperCase() + word.slice(1).toLowerCase()`.
3. Rejoin.

**JavaScript solution:**
```js
function titleCase(title) {
  if (!title) return '';
  return title
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1).toLowerCase())
    .join(' ');
}
```

**Complexity:** O(n)
**Space:** O(n)

`#strings` `#map`

---

## 19. Good vs Evil 🟡

**Link:** https://www.codewars.com/kata/52761ee4cffbc69732000738

**Problem:** Good and evil armies have unit types with different strengths. Given counts of each unit, compute total strength and determine who wins.

**Key insight:**

> [!tip]
> Map unit counts to strength values using an array of weights, sum with `.reduce()`, then compare totals.

**Approach:**
1. Define good and evil unit strengths as arrays.
2. Split the input strings into arrays of numbers.
3. Multiply each count by its unit strength and sum.
4. Compare totals and return the winner string.

**JavaScript solution:**
```js
function goodVsEvil(good, evil) {
  const goodStr  = [1, 2, 3, 3, 4, 10];
  const evilStr  = [1, 2, 2, 2, 3, 5, 10];

  const score = (counts, strengths) =>
    counts.split(' ')
      .reduce((sum, n, i) => sum + Number(n) * strengths[i], 0);

  const g = score(good, goodStr);
  const e = score(evil, evilStr);

  if (g > e) return 'Battle Result: Good triumphs over Evil';
  if (e > g) return 'Battle Result: Evil eradicates all trace of Good';
  return 'Battle Result: No victor on this battle field';
}
```

**Complexity:** O(n)
**Space:** O(1)

`#hash-table` `#strings` `#reduce`

---

## 20. IP Validation 🟢

**Link:** https://www.codewars.com/kata/515decfd9dcfc23bb6000006

**Problem:** Validate whether a string is a valid IPv4 address (four octets, each 0–255, no leading zeros).

**Key insight:**

> [!tip] Regex + numeric check
> Split on `.`, verify exactly 4 parts, each is a number 0–255 with no leading zeros.

**Approach:**
1. Split on `.`. Must have exactly 4 parts.
2. Each part: must be numeric, no leading zeros (unless it's `"0"`), and value 0–255.

**JavaScript solution:**
```js
function isValidIP(str) {
  const parts = str.split('.');
  if (parts.length !== 4) return false;

  return parts.every(part => {
    if (!/^\d+$/.test(part)) return false;       // non-numeric
    if (part !== String(Number(part))) return false; // leading zeros
    const n = Number(part);
    return n >= 0 && n <= 255;
  });
}
```

> [!warning] Leading zero trap
> `"01"` is invalid. `String(Number("01")) === "1" !== "01"` catches this cleanly.

**Complexity:** O(1) — fixed 4 parts
**Space:** O(1)

`#strings` `#regex`

---

## 21. Primes in Numbers 🔴

**Link:** https://www.codewars.com/kata/54d512e62a5e54c96200019e

**Problem:** Given an integer > 1, return its prime factorisation as a string: `"(2**3)(3)(5**2)"`.

**Key insight:**

> [!tip]
> Trial division: divide by each prime factor repeatedly, counting the exponent.

**Approach:**
1. Start with divisor `d = 2`.
2. While `d * d <= n`: if `n % d === 0`, count how many times `d` divides `n`, build factor string.
3. If `n > 1` after the loop, `n` itself is prime — add it.

**JavaScript solution:**
```js
function primeFactors(n) {
  let result = '';
  let d = 2;

  while (d * d <= n) {
    if (n % d === 0) {
      let count = 0;
      while (n % d === 0) {
        count++;
        n = Math.floor(n / d);
      }
      result += count === 1 ? `(${d})` : `(${d}**${count})`;
    }
    d++;
  }

  if (n > 1) result += `(${n})`;
  return result;
}
```

**Complexity:** O(sqrt(n))
**Space:** O(log n) — number of prime factors

`#math` `#strings` `#hash-table`

---

## 22. Sums of Parts 🟡

**Link:** https://www.codewars.com/kata/5ce399e0047a45001c853c2b

**Problem:** Given an array, return an array where the `i`th element is the sum of `arr[i..end]`. Include a trailing `0` (empty suffix).

**Key insight:**

> [!tip]
> Build suffix sums from right to left — each suffix sum is the previous one minus the element we just removed.

**Approach:**
1. Start with `sum = total sum of array`, result starts with `[sum]`.
2. Walk from left to right: subtract `arr[i]` from `sum`, push `sum`.
3. The final element will be `0`.

**JavaScript solution:**
```js
function partsSums(ls) {
  let sum = ls.reduce((a, b) => a + b, 0);
  const result = [sum];

  for (const n of ls) {
    sum -= n;
    result.push(sum);
  }

  return result;
}
```

**Complexity:** O(n)
**Space:** O(n)

`#arrays` `#reduce`

---

## 23. Which Are In? 🟡

**Link:** https://www.codewars.com/kata/550554fd08b86f84fe000a58

**Problem:** Given two arrays of strings `a1` and `a2`, return a sorted array of elements from `a1` that are substrings of any element in `a2`.

**Key insight:**

> [!tip]
> For each element in `a1`, check if any element in `a2` includes it as a substring.

**Approach:**
1. Filter `a1`: keep elements where `a2.some(s => s.includes(element))`.
2. Sort the result.

**JavaScript solution:**
```js
function inArray(a1, a2) {
  return a1
    .filter(s => a2.some(t => t.includes(s)))
    .sort();
}
```

**Complexity:** O(n * m * k) where n = a1 length, m = a2 length, k = average string length
**Space:** O(n)

`#arrays` `#strings`

---

## 24. Remove Duplicates from Sorted Array 🟡

**Link:** https://leetcode.com/problems/remove-duplicates-from-sorted-array/description/

**Problem:** Given a sorted array, remove duplicates in-place and return the count of unique elements.

**Key insight:**

> [!tip] Two pointers — slow and fast
> `slow` marks the position of the last unique element written. `fast` scans ahead for new unique values.

**Approach:**
1. If array is empty, return `0`.
2. `slow = 0`. For `fast = 1` to end: if `arr[fast] !== arr[slow]`, increment `slow` and copy `arr[fast]` to `arr[slow]`.
3. Return `slow + 1`.

**JavaScript solution:**
```js
function removeDuplicates(nums) {
  if (!nums.length) return 0;

  let slow = 0;
  for (let fast = 1; fast < nums.length; fast++) {
    if (nums[fast] !== nums[slow]) {
      slow++;
      nums[slow] = nums[fast];
    }
  }
  return slow + 1;
}
```

> [!warning]
> The problem requires in-place modification. Don't use `Set` or `filter` — the interviewer is testing two-pointer technique.

**Complexity:** O(n)
**Space:** O(1)

`#two-pointers` `#arrays`

---

## 25. Missing Number 🟢

**Link:** https://leetcode.com/problems/missing-number/description/

**Problem:** Given an array of `n` distinct numbers from `[0, n]`, find the missing number.

**Key insight:**

> [!tip] Gauss formula
> Expected sum of `0..n` is `n*(n+1)/2`. Subtract actual sum. The difference is the missing number.

**Approach:**
1. Compute expected sum: `n * (n + 1) / 2`.
2. Compute actual sum of the array.
3. Return the difference.

**JavaScript solution:**
```js
function missingNumber(nums) {
  const n = nums.length;
  const expected = n * (n + 1) / 2;
  const actual = nums.reduce((a, b) => a + b, 0);
  return expected - actual;
}

// XOR approach (also O(1) space, no arithmetic overflow risk):
function missingNumberXOR(nums) {
  let xor = nums.length;
  for (let i = 0; i < nums.length; i++) {
    xor ^= i ^ nums[i];
  }
  return xor;
}
```

**Complexity:** O(n)
**Space:** O(1)

`#math` `#hash-table` `#arrays`

---

## 26. Find First and Last Position of Element in Sorted Array 🟡

**Link:** https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/

**Problem:** Given a sorted array and a target, return `[first index, last index]` of the target. Return `[-1, -1]` if not found. Must run in O(log n).

**Key insight:**

> [!tip] Two binary searches
> Run binary search twice: once biased to find the leftmost occurrence, once for the rightmost.

**Approach:**
1. Binary search for leftmost: when `arr[mid] === target`, record `mid` and continue searching left (`hi = mid - 1`).
2. Binary search for rightmost: when `arr[mid] === target`, record `mid` and continue right (`lo = mid + 1`).

**JavaScript solution:**
```js
function searchRange(nums, target) {
  function binarySearch(findFirst) {
    let lo = 0, hi = nums.length - 1, result = -1;
    while (lo <= hi) {
      const mid = lo + Math.floor((hi - lo) / 2);
      if (nums[mid] === target) {
        result = mid;
        if (findFirst) hi = mid - 1; // keep searching left
        else lo = mid + 1;           // keep searching right
      } else if (nums[mid] < target) {
        lo = mid + 1;
      } else {
        hi = mid - 1;
      }
    }
    return result;
  }

  return [binarySearch(true), binarySearch(false)];
}
```

**Complexity:** O(log n)
**Space:** O(1)

`#binary-search` `#arrays`

---

## 27. Eureka (Digit Powers) 🟡

**Link:** https://www.codewars.com/kata/5626b561280a42ecc50000d1

**Problem:** Find all numbers from 1 to `n` where the sum of each digit raised to a power equals the number itself (narcissistic numbers). Return the count.

**Key insight:**

> [!tip]
> For a number with `d` digits, check if the sum of each digit^d equals the number.

**Approach:**
1. Loop from 1 to n.
2. For each number, get its digits, compute sum of `digit^numDigits`.
3. Count matches.

**JavaScript solution:**
```js
function sumDigPow(a, b) {
  let count = 0;
  for (let n = a; n <= b; n++) {
    const digits = String(n).split('').map(Number);
    const power = digits.length;
    const sum = digits.reduce((acc, d) => acc + Math.pow(d, power), 0);
    if (sum === n) count++;
  }
  return count;
}
```

**Complexity:** O(n * d) where d = number of digits (effectively O(n log n))
**Space:** O(d)

`#math` `#reduce` `#arrays`

---

## 28. Search Insert Position 🟢

**Link:** https://leetcode.com/problems/search-insert-position/description/

**Problem:** Given a sorted array and a target, return the index where target is found, or where it would be inserted to keep the array sorted.

**Key insight:**

> [!tip]
> Standard binary search. When the loop ends, `lo` is the insertion point.

**Approach:**
1. Binary search. If found, return `mid`.
2. If not found, return `lo` (the position where target would go).

**JavaScript solution:**
```js
function searchInsert(nums, target) {
  let lo = 0, hi = nums.length - 1;

  while (lo <= hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (nums[mid] === target) return mid;
    else if (nums[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }

  return lo; // insertion point
}
```

**Complexity:** O(log n)
**Space:** O(1)

`#binary-search` `#arrays`

---

## 29. Find the Unique Number 🟡

**Link:** https://www.codewars.com/kata/585d7d5adb20cf33cb000235

**Problem:** Given an array where all numbers appear exactly twice except one, find that unique number.

**Key insight:**

> [!tip] XOR trick
> XOR of identical numbers is 0. XOR all elements together and every duplicate cancels out, leaving only the unique number.

**Approach:**
1. XOR all elements in the array.
2. Return the result.

**JavaScript solution:**
```js
function findUniq(arr) {
  return arr.reduce((xor, n) => xor ^ n, 0);
}

// Hash table alternative (more readable):
function findUniqHash(arr) {
  const freq = {};
  for (const n of arr) freq[n] = (freq[n] ?? 0) + 1;
  return Number(Object.keys(freq).find(k => freq[k] === 1));
}
```

**Complexity:** O(n)
**Space:** O(1) for XOR / O(n) for hash

`#xor` `#hash-table` `#arrays`

---

## 30. Intersection of Two Arrays 🔴

**Link:** https://leetcode.com/problems/intersection-of-two-arrays/description/

**Problem:** Return the intersection of two arrays — elements present in both, no duplicates.

**Key insight:**

> [!tip] Three valid approaches
> 1. Hash Set — O(n + m) time, O(n) space (O(min(n,m)) if you build the Set from the smaller array).
> 2. Two Pointers on sorted arrays — O(n log n) time, O(1) extra space.
> 3. Binary search — O(n log m) time.

**Approach (Hash Set):**
1. Build a Set from `nums1`.
2. Filter `nums2` keeping only elements in the Set.
3. Return unique results (convert to Set to remove duplicates).

**JavaScript solution:**
```js
// Hash Set approach
function intersection(nums1, nums2) {
  const set1 = new Set(nums1);
  return [...new Set(nums2.filter(n => set1.has(n)))];
}

// Two pointers approach (O(1) extra space after sorting)
function intersectionTwoPointers(nums1, nums2) {
  nums1.sort((a, b) => a - b);
  nums2.sort((a, b) => a - b);
  const result = [];
  let i = 0, j = 0;

  while (i < nums1.length && j < nums2.length) {
    if (nums1[i] === nums2[j]) {
      if (!result.length || result[result.length - 1] !== nums1[i]) {
        result.push(nums1[i]);
      }
      i++; j++;
    } else if (nums1[i] < nums2[j]) {
      i++;
    } else {
      j++;
    }
  }

  return result;
}
```

**Complexity:** O(n + m) hash / O(n log n + m log m) two pointers
**Space:** O(n) hash (O(min(n, m)) if built from the smaller array) / O(1) two pointers

`#hash-table` `#two-pointers` `#binary-search` `#arrays`

---

## 31. Pair of Gloves 🟡

**Link:** https://www.codewars.com/kata/58235a167a8cb37e1a0000db

**Problem:** Given a list of gloves (by color), count how many pairs can be formed.

**Key insight:**

> [!tip]
> Build a frequency map, then for each color, `Math.floor(count / 2)` gives the number of pairs.

**JavaScript solution:**
```js
function numberOfPairs(gloves) {
  const freq = {};
  for (const g of gloves) freq[g] = (freq[g] ?? 0) + 1;
  return Object.values(freq).reduce((pairs, count) => pairs + Math.floor(count / 2), 0);
}
```

**Complexity:** O(n)
**Space:** O(k) where k = number of distinct colors

`#hash-table` `#arrays`

---

## 32. Longest Harmonious Subsequence 🟡

**Link:** https://leetcode.com/problems/longest-harmonious-subsequence/description/

**Problem:** Find the longest subsequence where the difference between max and min is exactly 1.

**Key insight:**

> [!tip]
> Build a frequency map. For each number `n`, the harmonious subsequence length is `freq[n] + freq[n+1]` (if `n+1` exists).

**JavaScript solution:**
```js
function findLHS(nums) {
  const freq = new Map();
  for (const n of nums) freq.set(n, (freq.get(n) ?? 0) + 1);

  let maxLen = 0;
  for (const [n, count] of freq) {
    if (freq.has(n + 1)) {
      maxLen = Math.max(maxLen, count + freq.get(n + 1));
    }
  }

  return maxLen;
}
```

**Complexity:** O(n)
**Space:** O(n)

`#hash-table` `#arrays`

---

## 33. Find the Difference 🟢

**Link:** https://leetcode.com/problems/find-the-difference/description/

**Problem:** String `t` is `s` with one extra random character shuffled in. Find the extra character.

**Key insight:**

> [!tip]
> XOR all characters in both strings together. Identical characters cancel; the extra one remains.

**JavaScript solution:**
```js
function findTheDifference(s, t) {
  let xor = 0;
  for (const ch of s + t) xor ^= ch.charCodeAt(0);
  return String.fromCharCode(xor);
}

// Hash table alternative:
function findTheDifferenceHash(s, t) {
  const freq = {};
  for (const ch of s) freq[ch] = (freq[ch] ?? 0) + 1;
  for (const ch of t) {
    if (!freq[ch]) return ch;
    freq[ch]--;
  }
}
```

**Complexity:** O(n)
**Space:** O(1) XOR / O(n) hash

`#xor` `#hash-table` `#strings`

---

## 34. Sort the Odd 🟡

**Link:** https://www.codewars.com/kata/578aa45ee9fd15ff4600090d

**Problem:** Sort the odd numbers in the array (in ascending order) while leaving the even numbers in their original positions.

**Key insight:**

> [!tip]
> Extract the odd numbers, sort them, then re-insert them back at the original odd positions.

**Approach:**
1. Extract all odd numbers and sort them.
2. Walk the original array: whenever an odd number is encountered, replace it with the next sorted odd number.

**JavaScript solution:**
```js
function sortArray(array) {
  const sortedOdds = array.filter(n => n % 2 !== 0).sort((a, b) => a - b);
  let oddIdx = 0;
  return array.map(n => n % 2 !== 0 ? sortedOdds[oddIdx++] : n);
}
```

**Complexity:** O(n log n)
**Space:** O(n)

`#sorting` `#arrays`

---

## 35. Moving Zeros to the End 🟢

**Link:** https://www.codewars.com/kata/52597aa56021e91c93000cb0

**Problem:** Move all zeros to the end of the array while keeping the relative order of non-zero elements.

**Key insight:**

> [!tip]
> Filter non-zeros, then fill the remainder with zeros. Or use two-pointer in-place.

**JavaScript solution:**
```js
function moveZeros(arr) {
  const nonZeros = arr.filter(n => n !== 0);
  const zeros = arr.filter(n => n === 0);
  return [...nonZeros, ...zeros];
}

// In-place two-pointer version:
function moveZerosInPlace(arr) {
  let slow = 0;
  for (let fast = 0; fast < arr.length; fast++) {
    if (arr[fast] !== 0) {
      arr[slow++] = arr[fast];
    }
  }
  while (slow < arr.length) arr[slow++] = 0;
  return arr;
}
```

**Complexity:** O(n)
**Space:** O(n) filter / O(1) in-place

`#two-pointers` `#arrays`

---

## 36. Filter Elements from Array 🟡

**Link:** https://leetcode.com/problems/filter-elements-from-array/description/

**Problem:** Given an array and a function `fn`, return a new array containing elements for which `fn(arr[i], i)` is truthy.

**Key insight:**

> [!tip]
> This is essentially implementing `Array.prototype.filter`. Walk and conditionally collect.

**JavaScript solution:**
```js
function filter(arr, fn) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    if (fn(arr[i], i)) result.push(arr[i]);
  }
  return result;
}
```

**Complexity:** O(n)
**Space:** O(n)

`#arrays` `#functional`

---

## 37. Flatten and Sort an Array 🟢

**Link:** https://www.codewars.com/kata/57ee99a16c8df7b02d00045f

**Problem:** Given a nested array of integers, flatten it and sort in ascending order.

**JavaScript solution:**
```js
function flattenAndSort(array) {
  return array.flat(Infinity).sort((a, b) => a - b);
}
```

> [!note] `flat(Infinity)` recursively flattens regardless of nesting depth.

**Complexity:** O(n log n)
**Space:** O(n)

`#arrays` `#sorting`

---

## 38. Flatten 🟢

**Link:** https://www.codewars.com/kata/5250a89b1625e5decd000413

**Problem:** Flatten a nested array (arbitrarily deep) into a flat array.

**Key insight:**

> [!tip]
> Recursion: if an element is an array, recurse. Otherwise, collect it.

**JavaScript solution:**
```js
function flatten(arr) {
  return arr.reduce((flat, item) =>
    flat.concat(Array.isArray(item) ? flatten(item) : item), []);
}

// Modern one-liner:
const flattenModern = arr => arr.flat(Infinity);
```

**Complexity:** O(n) where n = total elements
**Space:** O(d + n) where d = max depth (recursion stack)

`#arrays` `#recursion`

---

## 39. Count IP Addresses 🔴

**Link:** https://www.codewars.com/kata/526989a41034285187000de4/javascript

**Problem:** Given two IP addresses, count the number of IPs in the range (inclusive).

**Key insight:**

> [!tip]
> Convert each IP to a 32-bit integer, subtract, add 1.

**Approach:**
1. Split each IP by `.`, convert each octet to a number.
2. Convert to a 32-bit integer: `parts.reduce((acc, n) => acc * 256 + n, 0)`.
3. Return `end - start + 1`.

**JavaScript solution:**
```js
function ipsBetween(start, end) {
  const toInt = ip =>
    ip.split('.').reduce((acc, n) => acc * 256 + Number(n), 0);
  return toInt(end) - toInt(start) + 1;
}
```

> [!warning] Use BigInt or check range
> Standard JS numbers can handle 32-bit IP integers safely (max ~4.3 billion < 2^53), but be aware in other languages.

**Complexity:** O(1)
**Space:** O(1)

`#math` `#reduce` `#strings`

---

## 40. List Filtering 🟢

**Link:** https://www.codewars.com/kata/53dbd5315a3c69eed20002dd

**Problem:** Given a mixed list, return only the integers (remove strings).

**JavaScript solution:**
```js
function filterList(l) {
  return l.filter(item => typeof item === 'number');
}
```

> [!note] `typeof` returns `'number'` for both integers and floats. If the problem specifies integers only, add `Number.isInteger(item)`.

**Complexity:** O(n)
**Space:** O(n)

`#arrays` `#filter`

---

## 41. Unique in Order 🟡

**Link:** https://www.codewars.com/kata/54e6533c92449cc251001667

**Problem:** Return a list with consecutive duplicate elements removed (like Unix `uniq`).

**Key insight:**

> [!tip]
> Keep an element only if it differs from the previous one.

**JavaScript solution:**
```js
function uniqueInOrder(iterable) {
  return [...iterable].filter((item, i, arr) => item !== arr[i - 1]);
}

// Reduce version:
function uniqueInOrderReduce(iterable) {
  return [...iterable].reduce((acc, item) => {
    if (!acc.length || acc[acc.length - 1] !== item) acc.push(item);
    return acc;
  }, []);
}
```

**Complexity:** O(n)
**Space:** O(n)

`#arrays` `#filter`

---

## 42. Binary Search 🟢

**Link:** https://leetcode.com/problems/binary-search/description/

**Problem:** Given a sorted array of distinct integers, find the index of target. Return -1 if not present.

**JavaScript solution:**
```js
function search(nums, target) {
  let lo = 0, hi = nums.length - 1;

  while (lo <= hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (nums[mid] === target) return mid;
    else if (nums[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }

  return -1;
}
```

**Complexity:** O(log n)
**Space:** O(1)

`#binary-search` `#arrays`

---

## 43. Directions Reduction 🟡

**Link:** https://www.codewars.com/kata/550f22f4d758534c1100025a

**Problem:** Reduce a list of directions by cancelling opposite consecutive directions (N/S, E/W) until no more cancellations are possible.

**Key insight:**

> [!tip] Stack with cancellation
> Push each direction. If the top of the stack is the opposite of the new direction, pop (they cancel). One pass is sufficient.

**Approach:**
1. Define opposite pairs.
2. For each direction, check if it cancels the stack's top. If yes, pop. Otherwise push.
3. Return the stack.

**JavaScript solution:**
```js
function dirReduc(arr) {
  const opposite = { NORTH: 'SOUTH', SOUTH: 'NORTH', EAST: 'WEST', WEST: 'EAST' };
  const stack = [];

  for (const dir of arr) {
    if (stack.length && stack[stack.length - 1] === opposite[dir]) {
      stack.pop();
    } else {
      stack.push(dir);
    }
  }

  return stack;
}
```

**Complexity:** O(n)
**Space:** O(n)

`#stack` `#reduce` `#arrays`

---

## 44. Best Travel 🟡

**Link:** https://www.codewars.com/kata/55e7280b40e1c4a06d0000aa

**Problem:** Given a list of town distances and a target `t`, find three towns whose distances sum to the largest value not exceeding `t`. Return that sum or `null`.

**Key insight:**

> [!tip]
> Generate all combinations of 3 elements, filter those with sum ≤ t, return the maximum. Brute force is acceptable for typical input sizes.

**JavaScript solution:**
```js
function chooseBestSum(t, k, ls) {
  // Generate all k-combinations and find max sum <= t
  function combine(arr, k) {
    if (k === 0) return [[]];
    return arr.flatMap((item, i) =>
      combine(arr.slice(i + 1), k - 1).map(combo => [item, ...combo])
    );
  }

  const combos = combine(ls, k);
  const validSums = combos
    .map(combo => combo.reduce((a, b) => a + b, 0))
    .filter(sum => sum <= t);

  return validSums.length ? Math.max(...validSums) : null;
}
```

> [!note] k is given as a parameter (typically 3). The solution generalises to any k.

**Complexity:** O(n^k) — O(n³) for k=3
**Space:** O(n^k)

`#arrays` `#combinations`

---

## 45. Wave Sorting 🟡

**Link:** https://www.codewars.com/kata/596f28fd9be8ebe6ec0000c1

**Problem:** Sort an array in "wave" order: `a[0] >= a[1] <= a[2] >= a[3] <= a[4]...`

**Key insight:**

> [!tip]
> Sort the array, then swap adjacent pairs: swap elements at (0,1), (2,3), (4,5), etc.

**JavaScript solution:**
```js
function waveSort(arr) {
  arr.sort((a, b) => a - b);
  for (let i = 0; i < arr.length - 1; i += 2) {
    [arr[i], arr[i + 1]] = [arr[i + 1], arr[i]];
  }
  return arr;
}
```

**Complexity:** O(n log n)
**Space:** O(1)

`#sorting` `#arrays`

---

## 46. Maximum Subarray Sum (Kadane's) 🔴

**Link:** https://www.codewars.com/kata/54521e9ec8e60bc4de000d6c

**Problem:** Find the maximum sum of any contiguous subarray. If all numbers are negative, return `0` (or the problem variant may return the max negative — check the kata).

**Key insight:**

> [!tip] Kadane's algorithm
> At each position, decide: extend the existing subarray, or start fresh. `currentMax = max(num, currentMax + num)`.

**Approach:**
1. Track `currentMax` (best sum ending here) and `globalMax` (best seen so far).
2. For each number: `currentMax = max(num, currentMax + num)`.
3. Update `globalMax = max(globalMax, currentMax)`.

**JavaScript solution:**
```js
function maxSequence(arr) {
  if (!arr.length) return 0;

  let currentMax = 0;
  let globalMax = 0;

  for (const num of arr) {
    currentMax = Math.max(num, currentMax + num);
    globalMax = Math.max(globalMax, currentMax);
  }

  return globalMax;
}
```

> [!warning] All-negative arrays
> If the problem wants the maximum even among all-negative arrays, initialise `globalMax = -Infinity` and `currentMax = arr[0]`, then start loop from index 1.

**Complexity:** O(n)
**Space:** O(1)

`#dynamic-programming` `#arrays` `#kadane`

---

## 47. Merge Two Sorted Lists 🟡

**Link:** https://leetcode.com/problems/merge-two-sorted-lists/description/

**Problem:** Merge two sorted linked lists into one sorted list and return it.

**Key insight:**

> [!tip]
> Use a dummy head node and a pointer. At each step, take the smaller head from either list.

**Approach:**
1. Create a dummy node as the result list head.
2. While both lists have nodes: append the smaller head node, advance that list's pointer.
3. Append the remaining non-null list.

**JavaScript solution:**
```js
function ListNode(val, next = null) {
  this.val = val;
  this.next = next;
}

function mergeTwoLists(l1, l2) {
  const dummy = new ListNode(0);
  let current = dummy;

  while (l1 && l2) {
    if (l1.val <= l2.val) {
      current.next = l1;
      l1 = l1.next;
    } else {
      current.next = l2;
      l2 = l2.next;
    }
    current = current.next;
  }

  current.next = l1 ?? l2; // attach remaining list
  return dummy.next;
}

// Recursive version:
function mergeTwoListsRecursive(l1, l2) {
  if (!l1) return l2;
  if (!l2) return l1;
  if (l1.val <= l2.val) {
    l1.next = mergeTwoListsRecursive(l1.next, l2);
    return l1;
  } else {
    l2.next = mergeTwoListsRecursive(l1, l2.next);
    return l2;
  }
}
```

**Complexity:** O(n + m)
**Space:** O(1) iterative / O(n + m) recursive (call stack)

`#two-pointers` `#recursion` `#linked-list`

---

## 48. Build Tower 🟡

**Link:** https://www.codewars.com/kata/576757b1df89ecf5bd00073b

**Problem:** Build a tower of `nFloors` floors using `*` characters. Floor `i` (1-indexed) has `2*i - 1` stars, centered in a field of width `2*nFloors - 1`.

**Key insight:**

> [!tip]
> The number of stars on floor `i` is `2*i - 1`. The total width is `2*nFloors - 1`. Use `padStart` / `padEnd` or `.repeat()` for padding.

**JavaScript solution:**
```js
function towerBuilder(nFloors) {
  const width = 2 * nFloors - 1;
  const result = [];

  for (let i = 1; i <= nFloors; i++) {
    const stars = 2 * i - 1;
    const spaces = (width - stars) / 2;
    result.push(' '.repeat(spaces) + '*'.repeat(stars) + ' '.repeat(spaces));
  }

  return result;
}
```

**Complexity:** O(n²) — each floor string takes O(width) = O(n) to build
**Space:** O(n²)

`#math` `#arrays` `#strings`

---

## 49. Build Tower Advanced 🔴

**Link:** https://www.codewars.com/kata/57675f3dedc6f728ee000256

**Problem:** Same as Build Tower but the tower can be built and dismantled — given a direction, return the current state of the tower.

**Key insight:**

> [!tip]
> This extends the previous problem. Build the full tower array first. Then either return it as-is (building up) or reversed (dismantling). Track the current height.

**JavaScript solution:**
```js
function towerBuilder(nFloors) {
  const width = 2 * nFloors - 1;
  return Array.from({ length: nFloors }, (_, i) => {
    const stars = 2 * (i + 1) - 1;
    const spaces = (width - stars) / 2;
    return ' '.repeat(spaces) + '*'.repeat(stars) + ' '.repeat(spaces);
  });
}

// For the "advanced" variant supporting bidirectional building:
class Tower {
  constructor(nFloors) {
    this.floors = towerBuilder(nFloors);
    this.currentHeight = 0;
    this.building = true;
  }

  nextStep() {
    if (this.building) {
      this.currentHeight++;
      if (this.currentHeight === this.floors.length) this.building = false;
    } else {
      this.currentHeight--;
    }
    return this.floors.slice(0, this.currentHeight).reverse();
  }
}
```

**Complexity:** O(n²) build / O(n) per step
**Space:** O(n²)

`#math` `#arrays` `#strings`

---

## 50. Run-Length Encoding 🟡

**Link:** Classic interview problem (variant of [LeetCode 443 — String Compression](https://leetcode.com/problems/string-compression/description/))

**Problem:** Compress a string made of consecutive runs of the same character into `char + count` pairs: `"AAAB"` → `"A3B"`, `"AAABBBCCCC"` → `"A3B3C4"`.

> [!note] Which variant — "A1" or "A"?
> Two conventions exist for a run of length 1. The **"count always shown"** variant encodes every run, so a lone character becomes `char + "1"` — `"AAAB"` compresses to `"A3B1"`. The **"omit count of 1"** variant keeps a single character as-is (`"A3B"`), which is what the examples above show. The solution below implements the *count-always-shown* variant (simpler, and fully reversible); to get the shorter `"A3B"` style, append just `char` when `count === 1`.

**Key insight:**

> [!tip] Consecutive runs, single pass
> Track the current character and how many times it has repeated **in a row**. When the next character differs — or you reach the end of the string — flush the finished run (`char + count`) and reset the counter.

**Approach:**
1. Handle the empty string up front (`"" → ""`).
2. Walk from index `1` to `str.length` **inclusive** — the extra final step (`i === str.length`) forces the last run to flush.
3. If the current char equals the previous one, increment `count`. Otherwise, append `str[i - 1] + count` and reset `count = 1`.

**JavaScript solution:**
```js
function encode(str) {
  if (str.length === 0) return '';
  let result = '';
  let count = 1;
  for (let i = 1; i <= str.length; i++) {
    if (i < str.length && str[i] === str[i - 1]) {
      count++;
    } else {
      result += str[i - 1] + count;   // flush the run
      count = 1;
    }
  }
  return result;
}
```

> [!warning] Edge cases interviewers probe
> - **Empty string:** `"" → ""` — guarded before the loop.
> - **Single character:** `"A" → "A1"` — the loop runs once at `i === 1 === str.length` and flushes immediately.
> - **The last run:** you must flush *after* the final character; the `i <= str.length` boundary (looping one past the end) handles this so the trailing run is never dropped.

> [!warning] Wrong tool: frequency map
> A common mistake is reaching for a `Map` / frequency count first. RLE is about **consecutive runs** (a sequence property), not total frequency — `"ABA"` must encode as `"A1B1A1"`, not `"A2B1"`. A hash map collapses non-adjacent occurrences and destroys the ordering RLE depends on.

**Complexity:** O(n)
**Space:** O(n) — the output string

`#strings` `#two-pointers` `#counting`

---

## 51. FizzBuzz — Data-Driven / Extensible Refactor 🟢

**Link:** https://leetcode.com/problems/fizz-buzz/description/

**Problem:** Classic FizzBuzz — for each `n`, produce `"Fizz"` when divisible by 3, `"Buzz"` when divisible by 5, `"FizzBuzz"` when divisible by both (15), otherwise the number itself. The interview twist: **refactor so adding a new rule (e.g. `7 → "Bar"`) is a one-line edit** and the code stays linear — no exploding nest of `if`/`else` combinations.

**Key insight:**

> [!tip] Data over branches
> Store the rules as data (a list of `{ divisor, label }`), then iterate and accumulate matched labels. Fall back to the number only when nothing matched. The `"FizzBuzz"` case never needs its own branch — it emerges automatically because both the 3-rule and the 5-rule append.

**Approach:**
1. Define a `rules` array of `{ divisor, label }` pairs.
2. For each rule, if `n % divisor === 0`, concatenate its label onto the output.
3. Return the accumulated string, or `String(n)` if it stayed empty.

**JavaScript solution:**
```js
const rules = [
  { divisor: 3, label: 'Fizz' },
  { divisor: 5, label: 'Buzz' },
  { divisor: 7, label: 'Bar' },   // adding a rule = one line
];

function fizzbuzz(n) {
  let out = '';
  for (const { divisor, label } of rules) {
    if (n % divisor === 0) out += label;
  }
  return out || String(n);
}
```

> [!warning] Why not nested ifs?
> The naive `if (n%3===0 && n%5===0) … else if (n%3===0) … else if (n%5===0) …` grows **combinatorially**: each new divisor forces you to hand-write every combination it participates in (3, 5, 7, 15, 21, 35, 105 …). The data-driven version scales **linearly** — one array entry per divisor, zero combination cases — which is exactly why this refactor is a common live-coding ask.

**Complexity:** O(k) per number (k = number of rules) — O(n · k) to run the full `1..n` range
**Space:** O(1) beyond the output

`#arrays` `#data-driven` `#strings`

---

## 52. Remove Duplicates from an Array 🟢

**Link:** Classic interview one-liner

**Problem:** Given an array, return a new array with duplicate values removed.

**Key insight:**

> [!tip] Let `Set` do the work
> A `Set` stores only distinct values, so round-tripping the array through one dedupes it in O(n). It **preserves insertion order** and works for primitives (numbers, strings, booleans).

**JavaScript solution:**
```js
const dedupe = arr => [...new Set(arr)];
// equivalently: Array.from(new Set(arr))
```

> [!note] Objects dedupe by key, not by reference
> `new Set` compares objects by identity, so two objects with the same *contents* are both kept. To dedupe records, key them explicitly — build a `Map` by `id` and take its values:
> ```js
> const byId = arr => [...new Map(arr.map(o => [o.id, o])).values()];
> ```

> [!warning] Avoid the O(n²) trap
> `arr.filter((x, i) => arr.indexOf(x) === i)` also dedupes and preserves order, but every `indexOf` is a linear scan — O(n²) overall. Prefer the `Set` approach, which is O(n).

**Complexity:** O(n)
**Space:** O(n)

`#hash-table` `#arrays`

---

*End of Strings & Arrays — 52 problems covered.*
