# 3884. First Matching Character From Both Ends

**Difficulty:** `Easy`  
**Tags:** `Two Pointers`, `String`

---

## Table of Contents
- [Problem Link](#problem-link)
- [Problem Summary](#problem-summary)
- [Examples](#examples)
- [Intuition](#intuition)
- [Approach](#approach)
- [Complexity](#complexity)
- [Code (C++)](#code-c)
- [Key Takeaways](#key-takeaways)

---

## Problem Link

[LeetCode — 3884. First Matching Character From Both Ends](https://leetcode.com/problems/first-matching-character-from-both-ends/)

---

## Problem Summary

The problem requires finding the smallest index 'i' where the character at that position matches the character at the corresponding position from the end of the string (i.e., s[i] == s[n - i - 1]). If no such match exists within the first half of the string, the result is -1.

---

## Examples

_No examples provided._

---

## Intuition

The solution uses a linear scan to compare characters at symmetric positions. Since the string is finite, we only need to check up to the midpoint (n/2) because any match beyond that would be a duplicate of a previous match. The loop iterates through the first half of the string, checking for equality at each index 'i' and its symmetric counterpart 'n - i - 1'.

---

## Approach

1. Initialize a variable 'n' to store the length of the input string 's'.
2. Start a for-loop iterating from index 0 to n/2 (inclusive).
3. Inside the loop, check if the character at index 'i' is equal to the character at index 'n - i - 1'.
4. If a match is found, return the current index 'i' as the first matching index.
5. If the loop completes without finding a match, return -1.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — The algorithm performs a single pass through the first half of the string (approximately n/2 iterations), with constant-time character comparisons in each step. Thus, the time complexity is linear relative to the string length. |
| **Space** | `O(1)` — The solution uses only a few integer variables (n and i) and does not require any additional data structures or arrays that scale with the input size. Therefore, the space complexity is constant. |

---

## Code (C++)

```cpp
class Solution {
public:
    int firstMatchingIndex(string s) {
        int n = s.size();
        for (int i = 0; i < n / 2 + 1; ++i) {
            if (s[i] == s[n - i - 1]) {
                return i;
            }
        }
        return -1;
    }
};
```

---

## Key Takeaways

- This problem demonstrates a simple application of the 'Two Pointers' or 'Linear Scan' technique to find a specific condition in a string.
- The key optimization is recognizing that we only need to scan the first half of the string, as the second half would yield the same matches but at a higher index.
- The solution is efficient for strings of any length, with a clear and concise implementation.
