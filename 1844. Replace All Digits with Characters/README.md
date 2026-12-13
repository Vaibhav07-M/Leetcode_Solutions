# 1844. Replace All Digits with Characters

**Difficulty:** `Easy`  
**Tags:** `String`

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

[LeetCode — 1844. Replace All Digits with Characters](https://leetcode.com/problems/replace-all-digits-with-characters/)

---

## Problem Summary

The problem requires transforming a string where odd indices are digits and even indices are letters. The goal is to replace each digit at an odd index with a new character, which is determined by shifting the character at the previous even index by the value of the digit. The resulting string should have all digits replaced by these shifted characters.

---

## Examples

### Example 1
**Input:** `s = "a1c1e1"`  
**Output:** `"abcdef"`  
**Explanation:**
- The digits are replaced as follows:
- s[1] -> shift('a',1) = 'b'
- s[3] -> shift('c',1) = 'd'
- s[5] -> shift('e',1) = 'f'

### Example 2
**Input:** `s = "a1b2c3d4e"`  
**Output:** `"abbdcfdhe"`  
**Explanation:**
- The digits are replaced as follows:
- s[1] -> shift('a',1) = 'b'
- s[3] -> shift('b',2) = 'd'
- s[5] -> shift('c',3) = 'f'
- s[7] -> shift('d',4) = 'h'

---

## Intuition

The core insight is that the 'shift' operation described in the problem is mathematically equivalent to a simple addition in the ASCII character set. Since the digits are in the range 0-9, adding a digit value to a character (e.g., 'a' + 5) moves the character forward in the alphabet by that amount. The code exploits this by directly adding the integer value of the digit (s[i] - '0') to the character at the previous index (s[i-1]), effectively performing the shift operation in a single step.

---

## Approach

1. Iterate through the string starting from index 1, skipping every other element (i += 2) to focus only on the odd-indexed digits.
2. For each digit at index i, calculate its integer value by subtracting the ASCII value of '0' (s[i] - '0').
3. Add this integer value to the character at the previous index (s[i-1]). This performs the shift operation.
4. Assign the result of this addition back to the current index (s[i]), replacing the original digit with the shifted character.
5. Continue this process until all odd indices have been updated.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — The algorithm consists of a single loop that iterates through approximately half of the characters in the string (specifically, the odd indices). Each iteration performs a constant-time arithmetic operation, resulting in a linear time complexity relative to the length of the input string. |
| **Space** | `O(1)` — The solution modifies the input string in-place without creating any significant additional data structures or arrays. The only extra memory used is for a few integer variables during the loop, which constitutes constant space. |

---

## Code (C++)

```cpp
class Solution {
 public:
  string replaceDigits(string s) {
    for (int i = 1; i < s.length(); i += 2)
      s[i] += s[i - 1] - '0';
    return s;
  }
};
```

---

## Key Takeaways

- The problem demonstrates a practical application of ASCII character arithmetic, where adding an integer to a character shifts it along the character set.
- In-place modification of strings can be an efficient way to solve problems that require transforming character sequences without needing extra storage.
- The solution highlights the importance of understanding the underlying data representation (ASCII) to simplify complex-sounding operations into basic arithmetic.
