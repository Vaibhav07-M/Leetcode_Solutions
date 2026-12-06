# 2097. Valid Arrangement of Pairs

**Difficulty:** `Hard`  
**Tags:** `Array`, `Depth-First Search`, `Graph Theory`, `Eulerian Circuit`, `Eulerian Path`, `Semi-Eulerian Graph`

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

[LeetCode — 2097. Valid Arrangement of Pairs](https://leetcode.com/problems/valid-arrangement-of-pairs/)

---

## Problem Summary

The problem requires finding a valid arrangement of a set of integer pairs, where the end of one pair must match the start of the next. The input is guaranteed to have a solution, which corresponds to finding an Eulerian path (or circuit) in a directed graph where the pairs represent edges.

---

## Examples

### Example 1
**Input:** `pairs = [[5,1],[4,5],[11,9],[9,4]]`  
**Output:** `[[11,9],[9,4],[4,5],[5,1]]`  
**Explanation:**
- This is a valid arrangement since endi-1 always equals starti.
- end0 = 9 == 9 = start1
- end1 = 4 == 4 = start2
- end2 = 5 == 5 = start3

### Example 2
**Input:** `pairs = [[1,3],[3,2],[2,1]]`  
**Output:** `[[1,3],[3,2],[2,1]]`  
**Explanation:**
- This is a valid arrangement since endi-1 always equals starti.
- end0 = 3 == 3 = start1
- end1 = 2 == 2 = start2
- The arrangements [[2,1],[1,3],[3,2]] and [[3,2],[2,1],[1,3]] are also valid.

### Example 3
**Input:** `pairs = [[1,2],[1,3],[2,1]]`  
**Output:** `[[1,2],[2,1],[1,3]]`  
**Explanation:**
- This is a valid arrangement since endi-1 always equals starti.
- end0 = 2 == 2 = start1
- end1 = 1 == 1 = start2

---

## Intuition

The solution leverages the properties of Eulerian paths in directed graphs. By constructing an adjacency list and calculating in-degree and out-degree for each node, we can identify the starting point of the path (where out-degree exceeds in-degree by 1). A depth-first search (DFS) is then performed to trace the path, ensuring that each edge is visited exactly once, which is characteristic of an Eulerian tour.

---

## Approach

1. Build an adjacency list to represent the directed graph of pairs, along with in-degree and out-degree maps for each node.
2. Identify the starting node for the Eulerian path by finding a node where the out-degree is one greater than the in-degree.
3. Perform a DFS using a stack to traverse the graph, adding nodes to the path as they are visited.
4. Reverse the resulting path to obtain the correct order of pairs, and construct the final output vector.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(V + E)` — The algorithm involves iterating through the pairs to build the graph (O(E)) and then performing a DFS to find the path (O(V + E)), where V is the number of unique nodes and E is the number of edges (pairs). |
| **Space** | `O(V + E)` — Space is required for the adjacency list (O(E)), the in-degree and out-degree maps (O(V)), the stack for DFS (O(V)), and the final result vector (O(E)). |

---

## Code (C++)

```cpp
class Solution {
public:
    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {
        //Step-1 Build adjacency list - Graph
        unordered_map<int, vector<int>> adj;
        
        //build  indegree and outdegree
        unordered_map<int, int> indegree, outdegree;
        //key - node
        //value - indegree/outdegree

        for(auto& edge : pairs) {
            int u = edge[0];
            int v = edge[1];

            adj[u].push_back(v); //u --> v
            outdegree[u]++;
            indegree[v]++;
        }

        //Find the startNode of the Euler Path
        int startNode = pairs[0][0];
        for(auto &it :  adj) {
            int node = it.first;
            if(outdegree[node] - indegree[node] == 1) {
                startNode = node;
                break;
            }
        }

        //Simply do the Khandani DFS
        vector<int> EulerPath; //to store my eulerpath
        stack<int> st; //to perform dfs
        st.push(startNode);

        while(!st.empty()) {
            int curr = st.top();
            if(!adj[curr].empty()) {
                int ngbr = adj[curr].back();
                adj[curr].pop_back();
                st.push(ngbr);
            } else {
                EulerPath.push_back(curr);
                st.pop();
            }
        }


        //Build your result
        reverse(begin(EulerPath), end(EulerPath));
        vector<vector<int>> result;
        for(int i = 0; i < EulerPath.size()-1; i++) {
            result.push_back({EulerPath[i], EulerPath[i+1]});
        }

        return result;
    }
};
```

---

## Key Takeaways

- The problem is a classic application of Eulerian path finding in graph theory.
- The key insight is identifying the start node based on degree imbalance.
- The DFS algorithm efficiently traces the path through the graph, ensuring all edges are used.
