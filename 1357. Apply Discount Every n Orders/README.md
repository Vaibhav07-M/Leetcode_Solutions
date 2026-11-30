# 1357. Apply Discount Every n Orders

**Difficulty:** `Medium`  
**Tags:** `Array`, `Hash Table`, `Design`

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

[LeetCode — 1357. Apply Discount Every n Orders](https://leetcode.com/problems/apply-discount-every-n-orders/)

---

## Problem Summary

The problem involves a supermarket offering a discount to every nth customer. The Cashier class is designed to track customer visits and calculate the total bill, applying a percentage discount when the customer number reaches the specified interval (n). The class stores product prices in a hash map for efficient lookup during bill calculation.

---

## Examples

_No examples provided._

---

## Intuition

The core insight is to maintain a counter for the number of customers served. By checking if this counter is equal to the discount interval (n) before calculating the final bill, the system can conditionally apply the discount percentage to the subtotal. This allows for a simple yet effective implementation of the promotional offer.

---

## Approach

1. Initialize the Cashier object with the discount interval (n), the discount percentage, and the product/price data.
2. Store the product prices in an unordered map for fast access during the billing process.
3. In the getBill method, increment the customer counter and calculate the subtotal by summing the price of each product multiplied by its quantity.
4. Check if the customer counter has reached the discount interval. If so, apply the discount percentage to the subtotal and reset the counter.
5. Return the final bill amount, which is the discounted subtotal if applicable, or the full subtotal otherwise.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(m)` — The time complexity is linear relative to the number of items in the customer's cart (m). The loop iterates over each product to calculate the subtotal, and the hash map lookup for prices is an average constant-time operation. |
| **Space** | `O(p)` — The space complexity is determined by the number of products (p) in the store. The unordered map requires space proportional to the number of products to store their prices, while the customer counter is a single integer. |

---

## Code (C++)

```cpp
class Cashier {
public:
    int n;
    int discount;
    unordered_map<int, int> mp;
    int customer_number = 0;

    Cashier(int n, int discount, vector<int>& products, vector<int>& prices) {
        this->n = n;
        this->discount = discount;
        for(int i = 0; i < products.size(); i++) {
            int id    = products[i];
            int price = prices[i];

            mp[id] = price;
        }
    }
    
    double getBill(vector<int> product, vector<int> amount) {
        customer_number += 1;
        double bill = 0;

        for(int i = 0; i < product.size(); i++) {
            int id    = product[i];
            int count = amount[i];
            bill += mp[id] * count;
        }

        if(customer_number == n) {
            customer_number = 0;
            bill = bill * ((100 - discount) / 100.0); //As per problem. used 100.0 for double
        }

        return bill;
    }
};
```

---

## Key Takeaways

- The solution effectively uses a hash map to optimize the lookup of product prices, ensuring the billing process is efficient even with a large number of products.
- The conditional application of the discount based on a simple counter demonstrates a clear and concise way to implement periodic promotional offers in a transactional system.
