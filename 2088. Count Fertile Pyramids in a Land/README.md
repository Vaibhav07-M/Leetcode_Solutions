# 2088. Count Fertile Pyramids in a Land

**Difficulty:** `Hard`  
**Tags:** `Array`, `Dynamic Programming`, `Matrix`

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

[LeetCode — 2088. Count Fertile Pyramids in a Land](https://leetcode.com/problems/count-fertile-pyramids-in-a-land/)

---

## Problem Summary

A farmer has a rectangular grid of land with m rows and n columns that can be divided into unit cells. Each cell is either fertile (represented by a 1) or barren (represented by a 0). All cells outside the grid are considered barren.  
A pyramidal plot of land can be defined as a set of cells with the following criteria:

---

## Examples

### Example 1
**Input:** `grid = [[0,1,1,0],[1,1,1,1]]`  
**Output:** `2`  
**Explanation:**
- The 2 possible pyramidal plots are shown in blue and red respectively.
- There are no inverse pyramidal plots in this grid.
- Hence total number of pyramidal and inverse pyramidal plots is 2 + 0 = 2.

### Example 2
**Input:** `grid = [[1,1,1],[1,1,1]]`  
**Output:** `2`  
**Explanation:**
- The pyramidal plot is shown in blue, and the inverse pyramidal plot is shown in red.
- Hence the total number of plots is 1 + 1 = 2.

### Example 3
**Input:** `grid = [[1,1,1,1,0],[1,1,1,1,1],[1,1,1,1,1],[0,1,0,0,1]]`  
**Output:** `13`  
**Explanation:**
- There are 7 pyramidal plots, 3 of which are shown in the 2nd and 3rd figures.
- There are 6 inverse pyramidal plots, 2 of which are shown in the last figure.
- The total number of plots is 7 + 6 = 13.

---

## Intuition

The problem revolves around array, dynamic programming, matrix. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

---

## Approach

1. Translate the problem rules into the exact operations shown in the accepted code below.
2. Handle the edge cases implied by the constraints.
3. Return the result required by the problem statement.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n^2)` — nested iteration |
| **Space** | `O(n)` — extra storage proportional to input |

---

## Code (C++)

```cpp
class Solution {
public:
    int countInvertedPyramids(vector<vector<int>> grid) {
        int rows = grid.size();
        int cols = grid[0].size();

        int result = 0;

        for(int i = 1; i < rows; i++){
            for(int j = 1; j < cols - 1; j++){
                if(grid[i][j] && grid[i - 1][j]) { //Can grid[i][j] be apex of inverted pyramid

                    grid[i][j] = min(grid[i - 1][j - 1], grid[i - 1][j + 1]) + 1;
                    result += grid[i][j] - 1;
                }
            }
        }

        return result;
    }

    int countPyramids(vector<vector<int>>& grid) {
        int result = countInvertedPyramids(grid);
        
        reverse(begin(grid), end(grid));  
        
        result += countInvertedPyramids(grid);

        return result;
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Array, Dynamic Programming, Matrix patterns often reduce an apparently complex problem to a few simple rules.
