# 1202. Smallest String With Swaps

**Difficulty:** `Medium`  
**Tags:** `Array`, `Hash Table`, `String`, `Depth-First Search`, `Breadth-First Search`, `Union-Find`, `Sorting`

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

[LeetCode — 1202. Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/)

---

## Problem Summary

The problem involves finding the lexicographically smallest string that can be obtained from a given string 's' by performing swaps between pairs of indices specified in an array 'pairs'. The swaps can be performed any number of times, and the goal is to rearrange the characters to achieve the minimum possible lexicographical order.

---

## Examples

### Example 1
**Input:** `s = "dcab", pairs = [[0,3],[1,2]]`  
**Output:** `"bacd" Explaination: Swap s[0] and s[3], s = "bcad" Swap s[1] and s[2], s = "bacd"`  

### Example 2
**Input:** `s = "dcab", pairs = [[0,3],[1,2],[0,2]]`  
**Output:** `"abcd" Explaination: Swap s[0] and s[3], s = "bcad" Swap s[0] and s[2], s = "acbd" Swap s[1] and s[2], s = "abcd"`  

### Example 3
**Input:** `s = "cba", pairs = [[0,1],[1,2]]`  
**Output:** `"abc" Explaination: Swap s[0] and s[1], s = "bca" Swap s[1] and s[2], s = "bac" Swap s[0] and s[1], s = "abc"`  

---

## Intuition

The core insight is to treat the indices as nodes in a graph where an edge exists between two indices if they are part of a swap pair. By performing a Union-Find (or similar connectivity analysis), we can identify 'connected components' or groups of indices that are indirectly connected via swaps. Within each such group, the characters can be freely swapped to any position. Therefore, the optimal strategy is to sort the characters of each group and place them back into the string in sorted order, ensuring the smallest possible lexicographical value for that segment.

---

## Approach

1. Initialize a Union-Find data structure with 'parent' and 'rank' arrays to track the connectivity of the indices.
2. Iterate through the 'pairs' array, performing a 'Union' operation for each pair to merge the connected components.
3. Create a hash map 'mp' to group indices by their root node (the representative of their connected component).
4. For each group of indices found in the hash map, extract the corresponding characters from the string 's', sort them, and then assign the sorted characters back to the original indices in the string.
5. Return the modified string 's', which now represents the smallest possible lexicographical order achievable with the given swaps.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n + m * α(n) + n * log(n))` — The time complexity is dominated by the Union-Find operations (O(m * α(n))) and the sorting of character groups (O(n * log(n))), where 'm' is the number of pairs and 'n' is the length of the string. The α(n) term represents the inverse Ackermann function, which is effectively a very slow-growing constant for practical purposes. |
| **Space** | `O(n)` — The space complexity is linear with respect to the input size 'n'. It accounts for the storage of the 'parent' and 'rank' arrays, the hash map 'mp', and the temporary string used for sorting characters. |

---

## Code (C++)

```cpp
class Solution {
public:
    vector<int> parent;
    vector<int> rank;

    int find(int x) {
        if (x == parent[x])
            return x;

        return parent[x] = find(parent[x]);
    }

    void Union(int x, int y) {
        int x_parent = find(x);
        int y_parent = find(y);

        if (x_parent == y_parent)
            return;

        if (rank[x_parent] > rank[y_parent]) {
            parent[y_parent] = x_parent;
        } else if (rank[x_parent] < rank[y_parent]) {
            parent[x_parent] = y_parent;
        } else {
            parent[x_parent] = y_parent;
            rank[y_parent]++;
        }
    }

    string smallestStringWithSwaps(string s, vector<vector<int>>& pairs) {
        int n = s.size();

        parent.resize(n);
        rank.assign(n, 0);
        for (int i = 0; i < n; i++)
            parent[i] = i;

        // Union for all pairs
        for (auto& p : pairs)
            Union(p[0], p[1]);

        // root -> indices in a group
        unordered_map<int, vector<int>> mp;
        for (int i = 0; i < n; i++)
            mp[find(i)].push_back(i);

        //sort characters of each group
        for (auto& [root, indices] : mp) {
            string chars;
            for (int idx : indices)
                chars += s[idx];

            sort(chars.begin(), chars.end());

            for (int k = 0; k < indices.size(); k++)
                s[indices[k]] = chars[k];
        }

        return s;
    }
};
```

---

## Key Takeaways

- The problem demonstrates the application of the Union-Find algorithm to solve a string manipulation problem by identifying equivalence classes of indices.
- The key strategy is to localize the optimization: sort the characters within each connected component independently to minimize the lexicographical order.
- The solution effectively reduces the problem of finding the minimum string over a complex set of constraints into a series of simpler, local sorting tasks.
