# 2104. Sum of Subarray Ranges

**Difficulty:** Medium  
**Topic:** Monotonic Stack  
**Time Complexity:** O(n)  
**Space Complexity:** O(n)

## 1. Problem Statement

Find the sum of the ranges of all non-empty subarrays.

Range = Maximum element - Minimum element

### Example

Input: nums = [1, 2, 3]

Output: 4

| Subarray | Maximum | Minimum | Range |
|----------|---------|---------|-------|
| [1] | 1 | 1 | 0 |
| [2] | 2 | 2 | 0 |
| [3] | 3 | 3 | 0 |
| [1,2] | 2 | 1 | 1 |
| [2,3] | 3 | 2 | 1 |
| [1,2,3] | 3 | 1 | 2 |

Answer = 0 + 0 + 0 + 1 + 1 + 2 = 4

---

## 2. Brute Force Approach

Generate every subarray and calculate its maximum and minimum.

```cpp
class Solution {
public:
    long long subArrayRanges(vector<int>& nums) {
        long long sum = 0;

        for(int i = 0; i < nums.size(); i++) {
            vector<int> ans;

            for(int j = i; j < nums.size(); j++) {
                ans.push_back(nums[j]);

                long long mx = *max_element(ans.begin(), ans.end());
                long long mn = *min_element(ans.begin(), ans.end());

                sum += mx - mn;
            }
        }

        return sum;
    }
};
```

### Complexity

- Time: O(n³)
- Space: O(n)

---

## 3. Optimized Approach — O(n²)

Instead of repeatedly calculating maximum and minimum, maintain them while expanding the subarray.

```cpp
class Solution {
public:
    long long subArrayRanges(vector<int>& nums) {
        long long sum = 0;
        int n = nums.size();

        for(int i = 0; i < n; i++) {
            long long mx = nums[i];
            long long mn = nums[i];

            for(int j = i; j < n; j++) {
                mx = max(mx, (long long)nums[j]);
                mn = min(mn, (long long)nums[j]);

                sum += mx - mn;
            }
        }

        return sum;
    }
};
```

### Complexity

- Time: O(n²)
- Space: O(1)

---

## 4. Optimal Approach — Monotonic Stack

### Main Observation

Instead of calculating the range of every subarray, calculate:

**Answer = Sum of all subarray maximums - Sum of all subarray minimums**

For nums = [1, 2, 3]:

Maximums = 1 + 2 + 3 + 2 + 3 + 3 = 14

Minimums = 1 + 2 + 3 + 1 + 2 + 1 = 10

Answer = 14 - 10 = 4

---

## 5. Understanding the Contribution Formula

Instead of generating every subarray, calculate how many times each element becomes the maximum or minimum.

### Example

nums = [1, 2, 3]

Focus on element 3 as maximum.

Valid subarrays:

- [3]
- [2,3]
- [1,2,3]

There are 3 subarrays, and each contributes 3.

Contribution = 3 + 3 + 3 = 9

Therefore:

Contribution = 3 × 3 = 9

### Another Example

nums = [1, 3, 2]

Focus on element 3 as maximum.

| Start index | End index | Subarray |
|-------------|-----------|----------|
| 0 | 1 | [1,3] |
| 0 | 2 | [1,3,2] |
| 1 | 1 | [3] |
| 1 | 2 | [3,2] |

Left choices = 2

Right choices = 2

Total subarrays = 2 × 2 = 4

Contribution = 3 × 2 × 2 = 12

### General Formula

Contribution = nums[mid] × (mid - left) × (right - mid)

Where:

- mid: index of the current element.
- left: previous boundary index.
- right: next boundary index.
- mid - left: number of valid starting positions.
- right - mid: number of valid ending positions.

---

## 6. Why Monotonic Stack?

The stack efficiently finds the boundaries beyond which an element cannot remain the maximum or minimum.

### Maximum Contribution

Maintain a decreasing stack.

Pop when:

nums[st.top()] <= nums[i]

### Minimum Contribution

Maintain an increasing stack.

Pop when:

nums[st.top()] >= nums[i]

Using different strict and non-strict boundaries ensures duplicate elements are not counted twice.

---

## 7. Detailed Dry Run

Input: nums = [1, 2, 3]

### Maximum Contribution

Initial:

- n = 3
- maxi = 0
- stack = []

#### Iteration 1: i = 0

Stack is empty.

Push index 0.

Stack = [0]

#### Iteration 2: i = 1

nums[0] <= nums[1]

1 <= 2 → True

Pop index 0.

- mid = 0
- left = -1
- right = 1

Contribution:

1 × (0 - (-1)) × (1 - 0) = 1

maxi = 1

Push index 1.

Stack = [1]

#### Iteration 3: i = 2

2 <= 3 → True

Pop index 1.

- mid = 1
- left = -1
- right = 2

Contribution:

2 × (1 - (-1)) × (2 - 1) = 4

maxi = 1 + 4 = 5

Push index 2.

Stack = [2]

#### Iteration 4: i = 3

i == n → True

Pop remaining element.

- mid = 2
- left = -1
- right = 3

Contribution:

3 × (2 - (-1)) × (3 - 2) = 9

maxi = 5 + 9 = 14

---

### Minimum Contribution

Clear the stack.

| i | Operation | Contribution | mini |
|---|-----------|--------------|------|
| 0 | Push 0 | 0 | 0 |
| 1 | Push 1 | 0 | 0 |
| 2 | Push 2 | 0 | 0 |
| 3 | Pop 2 | 3 × 1 × 1 | 3 |
| 3 | Pop 1 | 2 × 1 × 2 | 7 |
| 3 | Pop 0 | 1 × 1 × 3 | 10 |

### Final Answer

maxi = 14

mini = 10

Answer = 14 - 10 = 4

---

## 8. Optimal C++ Code

```cpp
class Solution {
public:
    long long subArrayRanges(vector<int>& nums) {
        int n = nums.size();
        long long maxi = 0, mini = 0;
        stack<int> st;

        // Maximum contribution
        for(int i = 0; i <= n; i++) {
            while(!st.empty() &&
                  (i == n || nums[st.top()] <= nums[i])) {

                int mid = st.top();
                st.pop();

                int left = st.empty() ? -1 : st.top();

                maxi += 1LL * nums[mid] *
                        (mid - left) * (i - mid);
            }

            st.push(i);
        }

        // Clear stack
        while(!st.empty()) st.pop();

        // Minimum contribution
        for(int i = 0; i <= n; i++) {
            while(!st.empty() &&
                  (i == n || nums[st.top()] >= nums[i])) {

                int mid = st.top();
                st.pop();

                int left = st.empty() ? -1 : st.top();

                mini += 1LL * nums[mid] *
                        (mid - left) * (i - mid);
            }

            st.push(i);
        }

        return maxi - mini;
    }
};
```

---

## 9. Important Code Explanation

### Why left = -1?

When no previous boundary exists, the element can extend to index 0.

### Why i == n?

It forces all remaining elements to be popped and their contributions calculated.

### Why 1LL?

It ensures multiplication uses 64-bit integers, preventing integer overflow.

### Why O(n)?

Each element is pushed and popped at most once per pass.

---

## 10. Complexity Comparison

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(n³) | O(n) |
| Optimized Brute Force | O(n²) | O(1) |
| Monotonic Stack | O(n) | O(n) |

## 11. Key Takeaway

Don't always generate every subarray.

Instead, count how many subarrays an element contributes to and multiply its value by that count.
