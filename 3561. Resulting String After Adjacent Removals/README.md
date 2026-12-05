# 3561. Resulting String After Adjacent Removals

**Difficulty:** `Medium`  
**Tags:** `String`, `Stack`, `Simulation`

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

[LeetCode — 3561. Resulting String After Adjacent Removals](https://leetcode.com/problems/resulting-string-after-adjacent-removals/)

---

## Problem Summary

The problem requires removing pairs of adjacent characters from a string if they are consecutive in the alphabet (including circular wrapping, e.g., 'a' and 'z'). The process repeats until no such pairs remain, and the final string is returned.

---

## Examples

_No examples provided._

---

## Intuition

The solution uses a stack (or a string acting as a stack) to keep track of the characters that have not been removed. As each character is read, it is compared to the top of the stack. If they form a removable pair (consecutive letters), the stack top is popped. Otherwise, the current character is pushed onto the stack. This ensures that only non-removable characters remain at the end.

---

## Approach

1. Initialize an empty stack (or string) to store the resulting characters.
2. Iterate through each character in the input string.
3. For each character, check if the stack is not empty and if the current character is consecutive to the top character of the stack (using the absolute difference of their ASCII values).
4. If a removable pair is found, pop the top character from the stack and skip to the next input character.
5. If no removable pair is found, push the current character onto the stack.
6. After iterating through all characters, the stack contains the final resulting string.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — Each character in the input string is processed once, and the operations (push, pop, comparison) are constant time, leading to a linear time complexity. |
| **Space** | `O(n)` — The stack (or string) used to store the result can hold up to n characters in the worst case if no pairs are removed, making the space complexity linear. |

---

## Code (C++)

```cpp
class Solution {
public:
    string resultingString(string s) {
        string st; //you can use stack<char> s; as well

        for(char &ch : s) {
            if(!st.empty()) {
                int diff = abs(st.back() - ch);
                if(diff == 1 || diff == 25) {
                    st.pop_back();
                    continue;
                }
            }

            st.push_back(ch);
        }

        return st;
        
    }
};
```

---

## Key Takeaways

- A stack is an efficient data structure for tracking the state of characters that have not yet been removed.
- The solution effectively simulates the removal process by comparing adjacent elements in the stack rather than modifying the original string in place.
- The circular nature of the alphabet is handled by checking for a difference of 25 (or 1) in the ASCII values.
