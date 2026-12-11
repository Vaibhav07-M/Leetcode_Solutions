# 3983. Subsequence After One Replacement

**Difficulty:** `Medium`  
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

[LeetCode — 3983. Subsequence After One Replacement](https://leetcode.com/problems/subsequence-after-one-replacement/)

---

## Problem Summary

The problem involves determining if a string 's' can be transformed into a subsequence of another string 't' by replacing at most one character. The solution uses a two-pointer approach to identify potential replacement indices where the surrounding characters can still form a valid subsequence.

---

## Examples

_No examples provided._

---

## Intuition

The core insight is to find 'free' regions in the target string 't' where a character from 's' can be inserted without disrupting the order. By scanning from left and right to find the first available index for each character, we can identify gaps where a replacement would allow the remaining characters to align correctly.

---

## Approach

1. Initialize two arrays, 'leftFirstFreeIdx' and 'rightFirstFreeIdx', to store the first available index for each character in 't' from the left and right, respectively.
2. Scan 't' from left to right, updating 'leftFirstFreeIdx' with the index of the first occurrence of each character in 's'.
3. Scan 't' from right to left, updating 'rightFirstFreeIdx' with the index of the first occurrence of each character in 's'.
4. Iterate through the indices of 's'. For each index 'i', check if there is a valid window in 't' (defined by the free indices) where the character can be placed. If such a window exists, the replacement is possible.
5. Return true if any valid replacement window is found; otherwise, return false.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n + m)` — The solution requires two linear scans of the target string 't' to populate the free index arrays, and a single linear scan of the source string 's' to check for valid replacements. This results in a total time complexity of O(n + m), where n is the length of 's' and m is the length of 't'. |
| **Space** | `O(n)` — The space complexity is dominated by the two integer arrays, 'leftFirstFreeIdx' and 'rightFirstFreeIdx', which store indices for the characters in 's'. Since 's' has length n, these arrays require O(n) space. |

---

## Code (C++)

```cpp
class Solution {
public:
    bool canMakeSubsequence(string s, string t) {
        int n = s.size();
        int m = t.size();

        vector<int> leftFirstFreeIdx(n, 100001);
        int j = 0;
        for (int i = 0; i < n; i++) {
            while (j < m && t[j] != s[i])
                j++;

            if (j == m)
                break;

            leftFirstFreeIdx[i] = j + 1;
            j++;
        }

        vector<int> rightFirstFreeIdx(n, -1);
        j = m - 1;
        for (int i = n - 1; i >= 0; i--) {
            while (j >= 0 && t[j] != s[i])
                j--;

            if (j < 0)
                break;

            rightFirstFreeIdx[i] = j - 1;
            j--;
        }


        for(int i = 0; i < n; i++) {
            int leftFree  = (i - 1 >= 0) ? leftFirstFreeIdx[i-1] : 0;
            int rightFree = (i + 1  < n) ? rightFirstFreeIdx[i+1] : m-1;

            if(leftFree <= rightFree)
                return true;
        }

        return false;
    }
};
```

---

## Key Takeaways

- The problem can be solved efficiently using a two-pointer technique to map character positions in the target string.
- Identifying 'free' indices allows for a systematic check of where a single character replacement can successfully create a subsequence.
- The solution demonstrates the importance of considering both the left and right context of a character to determine valid replacement opportunities.
