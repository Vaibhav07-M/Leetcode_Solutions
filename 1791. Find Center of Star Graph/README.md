# 1791. Find Center of Star Graph

**Difficulty:** `Easy`  
**Tags:** `Graph Theory`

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

[LeetCode — 1791. Find Center of Star Graph](https://leetcode.com/problems/find-center-of-star-graph/)

---

## Problem Summary

Given an undirected star graph with n nodes and a list of edges, the task is to return the node that is connected to all other nodes (the center). The input guarantees at least two edges, forming a star structure.

---

## Examples

### Example 1
**Input:** `edges = [[1,2],[2,3],[4,2]]`  
**Output:** `2`  
**Explanation:**
- As shown in the figure above, node 2 is connected to every other node, so 2 is the center.

### Example 2
**Input:** `edges = [[1,2],[5,1],[1,3],[1,4]]`  
**Output:** `1`  

---

## Intuition

In a star graph every edge shares the same central vertex, so any two edges have exactly one common node which is the center. By examining the first two edges we can locate this common node without processing the whole graph.

---

## Approach

1. Take the two nodes of the first edge; take the two nodes of the second edge; if the first node of the first edge equals either node of the second edge, return it as the center; otherwise return the other node from the first edge.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(1)` — Only constant‑time operations: accessing two edge entries and a few comparisons. |
| **Space** | `O(1)` — Only a handful of integer variables are stored, independent of the number of edges. |

---

## Code (C++)

```cpp
class Solution {
public:
    int findCenter(vector<vector<int>>& edges) {
        vector<int> first  = edges[0]; //{a, b}
        vector<int> second = edges[1]; //{c, a}

        if(first[0] == second[0] || first[0] == second[1]) {
            return first[0];
        }

        return first[1];

    }
};
```

---

## Key Takeaways

- Identify the central node as the common vertex across all edges.
- Constant‑time solution by inspecting just the first two edges.
- No need for graph traversal or extra data structures.
