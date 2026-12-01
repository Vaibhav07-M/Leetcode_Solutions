# 1201. Ugly Number III

**Difficulty:** `Medium`  
**Tags:** `Math`, `Binary Search`, `Combinatorics`, `Number Theory`, `Least Common Multiple`, `Euclidean Algorithm`, `Greatest Common Divisor`, `Inclusion-Exclusion Principle`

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

[LeetCode — 1201. Ugly Number III](https://leetcode.com/problems/ugly-number-iii/)

---

## Problem Summary

The problem requires finding the nth positive integer that is divisible by at least one of the given integers a, b, or c. The solution employs a binary search over the range of possible numbers to locate the specific value where the count of 'ugly' numbers equals the target n.

---

## Examples

### Example 1
**Input:** `n = 3, a = 2, b = 3, c = 5`  
**Output:** `4`  
**Explanation:**
- The ugly numbers are 2, 3, 4, 5, 6, 8, 9, 10... The 3rd is 4.

### Example 2
**Input:** `n = 4, a = 2, b = 3, c = 4`  
**Output:** `6`  
**Explanation:**
- The ugly numbers are 2, 3, 4, 6, 8, 9, 10, 12... The 4th is 6.

### Example 3
**Input:** `n = 5, a = 2, b = 11, c = 13`  
**Output:** `10`  
**Explanation:**
- The ugly numbers are 2, 4, 6, 8, 10, 11, 12, 13... The 5th is 10.

---

## Intuition

The core insight is to use the Inclusion-Exclusion Principle to accurately count the number of ugly numbers up to a given limit. By summing the counts for each divisor and subtracting the over-counted intersections (where numbers are divisible by multiple divisors), we can determine if a specific number is the nth ugly number.

---

## Approach

1. Calculate the Least Common Multiples (LCM) for pairs and triplets of the divisors (a, b, c) to identify the intersection points where numbers are divisible by multiple divisors.
2. Implement a function to count the number of ugly numbers up to a specific value using the Inclusion-Exclusion formula: count = n/a + n/b + n/c - n/ab - n/bc - n/ac + n/abc.
3. Perform a binary search on the range [1, 2e9] to find the smallest number x such that the count of ugly numbers up to x is greater than or equal to n.
4. Update the search range based on the comparison result until the target nth ugly number is isolated.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(log(max(a, b, c) * n))` — The time complexity is dominated by the binary search, which requires O(log(r - l)) steps. The countUglyNumbers function runs in constant time relative to the input size, making the overall complexity dependent on the logarithm of the search range. |
| **Space** | `O(1)` — The solution uses a fixed number of variables to store the LCM values and the search bounds, resulting in constant space complexity. There are no dynamic data structures or recursion stacks that grow with the input size. |

---

## Code (C++)

```cpp
class Solution {
public:
    typedef long long ll;

    ll ab, bc, ac, abc;

    ll countUglyNumbers(ll n, ll a, ll b, ll c) {
        ll count = n/a + n/b + n/c;

        count -= n/ab;
        count -= n/bc;
        count -= n/ac;

        count += n/abc;

        return count;
    }

    int nthUglyNumber(int n, int a, int b, int c) {
        ab = lcm(1LL * a, 1LL * b);
        bc = lcm(1LL * b, 1LL * c);
        ac = lcm(1LL * a, 1LL * c);
        abc = lcm(1LL * ab, 1LL * c);

        ll l = 1;
        ll r = 2e9;

        ll result = 2e9;

        while(l <= r) {
            ll mid = l + (r-l)/2;

            if(countUglyNumbers(mid, a, b, c) >= n) {
                result = mid;
                r = mid-1;
            } else {
                l = mid+1;
            }
        }

        return result;

    }
};
```

---

## Key Takeaways

- The Inclusion-Exclusion Principle is a powerful tool for counting elements that satisfy multiple overlapping conditions.
- Binary search is an efficient method for finding the root of a monotonic function, such as the count of a specific type of number.
- Pre-computing the LCM of divisors helps simplify the counting process and avoid redundant calculations during the search.
