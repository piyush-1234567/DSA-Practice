# LeetCode 3500 - Minimum Cost to Divide Array Into Subarrays

**Difficulty:** Hard  
**Topics:** Dynamic Programming, Prefix Sum, Mathematical Transformation

---

## 1. Problem Understanding

Given two arrays `nums` and `cost`, and an integer `k`, divide the arrays into contiguous, non-empty subarrays such that the total cost is minimized.

The cost of the `i-th` subarray `[l, r)` is:

```text
(P[r] + k * i) * (C[r] - C[l])
```

Where:

- `P[r]` is the prefix sum of `nums` up to index `r - 1`.
- `C[r] - C[l]` is the sum of `cost` in the current subarray.
- `i` is the 1-based index of the subarray.

### Example

```text
nums = [3, 1, 4]
cost = [4, 6, 6]
k = 1
```

The objective is to find the partition that produces the minimum total cost.

---

## 2. Building Prefix Sums

Repeatedly calculating subarray sums would be inefficient.

We can use two prefix sum arrays:

- `P[]` - prefix sum of `nums`.
- `C[]` - prefix sum of `cost`.

For the example:

| Index | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| P (nums) | 0 | 3 | 4 | 8 |
| C (cost) | 0 | 4 | 10 | 16 |

For any subarray `[l, r)`:

**Sum of cost:**

```text
C[r] - C[l]
```

**Prefix sum of nums:**

```text
P[r]
```

Therefore, the cost of the current subarray becomes:

```text
(P[r] + k * i) * (C[r] - C[l])
```

Here, `r` is exclusive and `i` is the 1-based subarray number.

---

## 3. Mathematical Transformation

Expand the multiplication:

```text
(P[r] + k * i) * (C[r] - C[l])

= P[r] * (C[r] - C[l])
  + k * i * (C[r] - C[l])
```

The first contribution is straightforward. The challenge is the second contribution because it depends on the subarray number `i`.

### Understanding the index-dependent contribution

Suppose we divide the array into three subarrays whose respective `cost` sums are `A`, `B`, and `C`.

The original index-dependent contribution is:

```text
k * A + 2 * k * B + 3 * k * C
```

Expand the coefficients:

```text
= k * A + k * B + k * B
  + k * C + k * C + k * C
```

Rearrange the terms:

```text
= k * (A + B + C)
  + k * (B + C)
  + k * C
```

Both expressions are mathematically equivalent.

### Why is this useful?

Consider:

```text
A = 10
B = 6
C = 4
k = 1
```

Original calculation:

```text
10 + 2 * 6 + 3 * 4 = 34
```

Rearranged calculation:

```text
(10 + 6 + 4) + (6 + 4) + 4 = 34
```

Notice that:

- The first partition contributes the sum of all remaining subarray costs.
- The second partition contributes the sum of the remaining subarray costs.
- The third partition contributes only its own cost.

Therefore, whenever a new subarray starts at index `l`, its index-dependent contribution can be represented as:

```text
k * (C[n] - C[l])
```

This is the key transformation.

**Important:** This expression calculates one contribution for the current partition. The DP accumulates contributions from previous partitions through `dp[l]`.

This removes the need to explicitly track the subarray number in another DP dimension.

---

## 4. Dynamic Programming

Define:

```text
dp[r] = minimum transformed cost to cover the first r elements
```

Suppose the current subarray starts at `l` and ends at `r` (exclusive).

There are two contributions.

**1. Contribution from the current subarray:**

```text
P[r] * (C[r] - C[l])
```

**2. Index-dependent contribution:**

```text
k * (C[n] - C[l])
```

Add these to the previous DP state:

```text
dp[l]
```

Therefore, the transition becomes:

```text
dp[r] = min(
    dp[r],
    dp[l]
    + P[r] * (C[r] - C[l])
    + k * (C[n] - C[l])
)
```

### Base Case

Initially, no elements have been processed:

```text
dp[0] = 0
```

All other DP states are initialized to infinity.

### Why does this work?

Every possible starting index `l` is considered.

For each starting index, we try every valid ending index `r`.

The previous state `dp[l]` already contains the contributions from earlier partitions. We add the current partition's contributions and update `dp[r]` if we find a cheaper solution.

At the end, `dp[n]` contains the minimum total cost.

---

## 5. Dry Run

Given:

```text
nums = [3, 1, 4]
cost = [4, 6, 6]
k = 1

P = [0, 3, 4, 8]
C = [0, 4, 10, 16]
```

Initialize:

```text
dp = [0, INF, INF, INF]
```

### Iteration 1: l = 0

Calculate the index-dependent contribution:

```text
k * (C[n] - C[l])
= 1 * (16 - 0)
= 16
```

For `r = 1`:

```text
dp[1] = 0 + 3 * (4 - 0) + 16
      = 28
```

For `r = 2`:

```text
dp[2] = 0 + 4 * (10 - 0) + 16
      = 56
```

For `r = 3`:

```text
dp[3] = 0 + 8 * (16 - 0) + 16
      = 144
```

Current DP:

```text
dp = [0, 28, 56, 144]
```

### Iteration 2: l = 1

Calculate the index-dependent contribution:

```text
k * (C[n] - C[l])
= 1 * (16 - 4)
= 12
```

For `r = 2`:

```text
dp[2] = min(56, 28 + 4 * (10 - 4) + 12)
      = min(56, 64)
      = 56
```

For `r = 3`:

```text
dp[3] = min(144, 28 + 8 * (16 - 4) + 12)
      = min(144, 136)
      = 136
```

Current DP:

```text
dp = [0, 28, 56, 136]
```

### Iteration 3: l = 2

Calculate the index-dependent contribution:

```text
k * (C[n] - C[l])
= 1 * (16 - 10)
= 6
```

For `r = 3`:

```text
dp[3] = min(136, 56 + 8 * (16 - 10) + 6)
      = min(136, 110)
      = 110
```

Final DP:

```text
dp = [0, 28, 56, 110]
```

Therefore, the minimum cost is:

```text
Minimum Cost = 110
```

The optimal partition is:

```text
[3, 1] | [4]
```

Its original cost is:

```text
(4 + 1) * (4 + 6) + (8 + 2) * 6

= 5 * 10 + 10 * 6

= 110
```

---

## 6. C++ Solution

```cpp
class Solution {
public:
    long long minimumCost(vector<int>& nums,
                          vector<int>& cost, int k) {
        int n = nums.size();

        vector<long long> P(n + 1, 0);
        vector<long long> C(n + 1, 0);

        // Build prefix sums
        for (int i = 0; i < n; i++) {
            P[i + 1] = P[i] + nums[i];
            C[i + 1] = C[i] + cost[i];
        }

        // Initialize DP
        vector<long long> dp(n + 1, LLONG_MAX);
        dp[0] = 0;

        // Try every possible starting index
        for (int l = 0; l < n; l++) {
            long long penalty = k * (C[n] - C[l]);

            // Try every possible ending index (exclusive)
            for (int r = l + 1; r <= n; r++) {
                long long current =
                    P[r] * (C[r] - C[l]);

                dp[r] = min(
                    dp[r],
                    dp[l] + current + penalty
                );
            }
        }

        return dp[n];
    }
};
```

---

## 7. Complexity Analysis

| Operation | Complexity |
|---|---|
| Building prefix sums | O(n) |
| DP transitions | O(n^2) |
| Total time | **O(n^2)** |
| Auxiliary space | **O(n)** |

We use `long long` because prefix sums and multiplication can exceed the range of a 32-bit integer.

---

## 8. Important Takeaways

1. Prefix sums allow us to calculate subarray sums in O(1).
2. The partition number introduces an additional dependency.
3. Expanding and rearranging the mathematical expression converts that dependency into suffix contributions.
4. DP accumulates these contributions one partition at a time.
5. This eliminates the need for an additional DP dimension.

### Core Formula to Remember

```text
dp[r] = min(
    dp[r],
    dp[l]
    + P[r] * (C[r] - C[l])
    + k * (C[n] - C[l])
)
```

**Main learning:** A mathematical transformation can sometimes eliminate an entire DP dimension and make a seemingly more complicated problem solvable with simpler state transitions.
