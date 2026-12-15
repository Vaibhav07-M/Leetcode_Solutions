# 1992. Find All Groups of Farmland

**Difficulty:** `Medium`  
**Tags:** `Array`, `Depth-First Search`, `Breadth-First Search`, `Matrix`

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

[LeetCode — 1992. Find All Groups of Farmland](https://leetcode.com/problems/find-all-groups-of-farmland/)

---

## Problem Summary

The problem requires identifying rectangular regions of farmland (represented by 1s) within a binary matrix. Each region is defined by its top-left and bottom-right coordinates. The solution uses a depth-first search (DFS) to traverse each connected component of farmland, updating the maximum row and column indices to determine the region's boundaries.

---

## Examples

### Example 1
**Input:** `land = [[1,0,0],[0,1,1],[0,1,1]]`  
**Output:** `[[0,0,0,0],[1,1,2,2]]`  
**Explanation:**
- The first group has a top left corner at land[0][0] and a bottom right corner at land[0][0].
- The second group has a top left corner at land[1][1] and a bottom right corner at land[2][2].

### Example 2
**Input:** `land = [[1,1],[1,1]]`  
**Output:** `[[0,0,1,1]]`  
**Explanation:**
- The first group has a top left corner at land[0][0] and a bottom right corner at land[1][1].

### Example 3
**Input:** `land = [[0]]`  
**Output:** `[]`  
**Explanation:**
- There are no groups of farmland.

---

## Intuition

The core insight is to perform a connected component search. Starting from the first cell of a farmland region, the algorithm explores all adjacent cells that are also farmland (1s). As it explores, it keeps track of the furthest cell visited in both the row and column directions. Once the search completes, these maximum coordinates define the bottom-right corner of the rectangle, while the starting point defines the top-left corner.

---

## Approach

1. Iterate through the 2D matrix to find the first cell of a farmland region (value == 1).
2. Initialize the top-left coordinates (r1, c1) to the current cell's position.
3. Perform a DFS from this cell, marking visited cells as 0 to prevent re-visiting.
4. During the DFS, update the maximum row (r2) and column (c2) indices encountered.
5. Once the DFS completes, add the coordinates [r1, c1, r2, c2] to the result list.
6. Repeat the process for any remaining unvisited farmland cells.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(m * n)` — The algorithm iterates over every cell in the matrix once. For each cell that starts a new region, a DFS is performed, which effectively visits each cell in that region once. Since no cell is visited more than once, the total time complexity is linear with respect to the number of cells. |
| **Space** | `O(m * n)` — The primary space usage is for the input matrix itself. Additionally, the recursion stack for the DFS could theoretically reach a depth of O(m * n) in the worst case if the entire matrix were a single connected component, though the actual stack size is typically smaller for fragmented regions. The result vector also stores O(k) entries, where k is the number of regions, but the dominant factor is the input/working space. |

---

## Code (C++)

```cpp
class Solution {
public:
    int m;
    int n;
    vector<vector<int>> result;
        
    vector<vector<int>> directions{{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    
    void dfs(vector<vector<int>>& land, int i, int j, int& r2, int& c2) {
        land[i][j] = 0;
        
        r2 = max(r2, i);
        c2 = max(c2, j);
        
        for(auto &dir : directions) {
            int i_ = i + dir[0];
            int j_ = j + dir[1];
            
            if(i_ >= 0 && i_ < m && j_ >= 0 && j_ < n && land[i_][j_] == 1) {
                dfs(land, i_, j_, r2, c2);
            }
        }
    }
    
    vector<vector<int>> findFarmland(vector<vector<int>>& land) {
        m = land.size();
        n = land[0].size();
        
        
        for(int i = 0; i < m; i++) {
            for(int j = 0; j < n; j++) {
                
                if(land[i][j] == 1) {
                    int r1 = i;
                    int c1 = j;
                    int r2 = -1;
                    int c2 = -1;
                    
                    dfs(land, i, j, r2, c2);
                    result.push_back({r1, c1, r2, c2});
                }
                
            }
        }
        
        return result;
    }
};
```

---

## Key Takeaways

- This problem demonstrates a classic application of DFS for identifying connected components in a 2D grid.
- The use of a single DFS call to simultaneously determine the bounds of a rectangle is an efficient strategy for spatial data analysis.
- The solution assumes that farmland regions are distinct and not adjacent, which simplifies the search process.
