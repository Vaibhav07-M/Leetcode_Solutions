# 2301. Match Substring After Replacement

**Difficulty:** `Hard`  
**Tags:** `Array`, `Hash Table`, `String`, `String Matching`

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

[LeetCode — 2301. Match Substring After Replacement](https://leetcode.com/problems/match-substring-after-replacement/)

---

## Problem Summary

The problem involves determining if a substring `sub` can be made to match a portion of a string `s` by performing character replacements. A list of valid character mappings is provided, and the goal is to check if `sub` can be transformed into a substring of `s` using these mappings.

---

## Examples

### Example 1
**Input:** `s = "fool3e7bar", sub = "leet", mappings = [["e","3"],["t","7"],["t","8"]]`  
**Output:** `true`  
**Explanation:**
- Replace the first 'e' in sub with '3' and 't' in sub with '7'.
- Now sub = "l3e7" is a substring of s, so we return true.

### Example 2
**Input:** `s = "fooleetbar", sub = "f00l", mappings = [["o","0"]]`  
**Output:** `false`  
**Explanation:**
- The string "f00l" is not a substring of s and no replacements can be made.
- Note that we cannot replace '0' with 'o'.

### Example 3
**Input:** `s = "Fool33tbaR", sub = "leetd", mappings = [["e","3"],["t","7"],["t","8"],["d","b"],["p","b"]]`  
**Output:** `true`  
**Explanation:**
- Replace the first and second 'e' in sub with '3' and 'd' in sub with 'b'.
- Now sub = "l33tb" is a substring of s, so we return true.

---

## Intuition

The solution uses a sliding window approach to check for potential matches. It iterates over the string `s` and compares segments of length `n` (the length of `sub`) with the target substring. For each character in the window, it checks if the characters match or if a valid replacement exists in the mapping table. If a valid match or replacement is found for every character in the window, the substring is considered a match.

---

## Approach

1. Create a hash map `mp` to store the valid character mappings from the input `mappings`. The key is the original character, and the value is a set of characters it can be replaced with.
2. Iterate over the string `s` using a sliding window of size `n` (the length of `sub`).
3. For each window, compare the characters of `sub` with the corresponding characters in the window.
4. If a character in `sub` does not match the character in `s`, check if there is a valid replacement in the `mp` hash map. If a valid replacement exists, continue; otherwise, mark the window as a failed match and break the loop.
5. If a valid match is found for the entire window, return `true`. If no valid match is found after iterating through all windows, return `false`.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(m * n)` — The algorithm uses a nested loop: an outer loop iterates over the string `s` (length `m`), and an inner loop iterates over the substring `sub` (length `n`). In the worst case, every character in `s` is compared against every character in `sub`, resulting in a time complexity of O(m * n). |
| **Space** | `O(1)` — The space complexity is constant because the hash map `mp` stores a fixed number of mappings (up to 26 characters for the alphabet), and the sliding window only requires a constant amount of extra space for comparison. The size of the data structures does not scale with the input size `m` or `n`. |

---

## Code (C++)

```cpp
class Solution {
public:
    bool matchReplacement(string s, string sub, vector<vector<char>>& mappings) {
        int m = s.length();
        int n = sub.length();

        unordered_map<char, unordered_set<char>> mp; //You can also use bool mp[128][128] = {}; where mp[from][to] =  true means mapping exists
        for(auto &mapping : mappings) {
            char from = mapping[0];
            char to   = mapping[1];

            mp[from].insert(to);
        }

        for(int i = 0; i <= m-n; i++) {
            bool found = true;

            for(int j = 0; j < n; j++) {
                char c1 = sub[j];
                char c2 = s[i+j];

                if(c1 != c2 && !mp[c1].count(c2)) {
                    found = false;
                    break;
                }
            }

            if(found)
                return true;
        }

        return false;


    }
};
```

---

## Key Takeaways

- The solution effectively combines a sliding window technique with a hash table lookup to perform efficient string matching with character replacements.
- The use of an unordered_map allows for fast O(1) lookup of valid character mappings, which is crucial for the efficiency of the algorithm.
- The approach demonstrates how to handle partial matches and replacements in a systematic way, ensuring that all possible valid configurations are checked.
