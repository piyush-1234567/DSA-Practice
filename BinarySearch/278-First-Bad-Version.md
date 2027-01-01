# 278. First Bad Version

- **Difficulty:** Easy
- **Topic:** Binary Search
- **Pattern:** Binary Search on Monotonic Condition
- **Platform:** LeetCode
- **Problem Link:** [First Bad Version](https://leetcode.com/problems/first-bad-version/)

## Problem Statement

Given `n` versions of a product, find the first bad version.

Once a version becomes bad, all subsequent versions are also bad.

We are provided with an API:

```cpp
bool isBadVersion(int version);
```

The goal is to minimize the number of API calls.

## Example

**Input:**
```text
n = 5
bad = 4
```

**Output:**
```text
4
```

## 1. Understanding the Problem

Consider the following versions:

| Version | Status |
|---------|--------|
| 1 | Good |
| 2 | Good |
| 3 | Good |
| 4 | Bad |
| 5 | Bad |

Notice that all good versions appear before bad versions.

```text
1   2   3   4   5
G   G   G   B   B
            ^
        First Bad
```

This monotonic property allows us to use Binary Search.

## 2. Approach – Binary Search

Initialize three variables:

- `low = 1` — Starting version.
- `high = n` — Last version.
- `ans = 0` — Stores the first bad version found so far.

Calculate the middle version:

```cpp
int mid = low + (high - low) / 2;
```

### Case 1: Middle version is bad

If `isBadVersion(mid)` returns true:

- Store `mid` in `ans`.
- Search the left half for an earlier bad version.

```cpp
ans = mid;
high = mid - 1;
```

### Case 2: Middle version is good

If `isBadVersion(mid)` returns false:

- The first bad version must be to the right.

```cpp
low = mid + 1;
```

## 3. Dry Run

**Input:** `n = 5, bad = 4`

| Iteration | low | high | mid | Status | ans |
|-----------|-----|------|-----|--------|-----|
| 1 | 1 | 5 | 3 | Good | 0 |
| 2 | 4 | 5 | 4 | Bad | 4 |

### Iteration 1

```text
1   2   3   4   5
L       M       H

isBadVersion(3) = false

low = 4
```

### Iteration 2

```text
1   2   3   4   5
            L   H
            M

isBadVersion(4) = true

ans = 4
high = 3
```

Now `low > high`, so the loop terminates.

**Final Answer:** `4`

## 4. C++ Solution

```cpp
class Solution {
public:
    int firstBadVersion(int n) {
        int low = 1, high = n, ans = 0;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (isBadVersion(mid)) {
                ans = mid;
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }

        return ans;
    }
};
```

## 5. Complexity Analysis

### Time Complexity: O(log n)

Every iteration reduces the search space by half.

### Space Complexity: O(1)

Only a constant number of variables are used.

## 6. Alternative Optimized Approach

We can eliminate the `ans` variable by keeping `mid` inside the search space whenever it is bad.

```cpp
class Solution {
public:
    int firstBadVersion(int n) {
        int low = 1, high = n;

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (isBadVersion(mid)) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }

        return low;
    }
};
```

## 7. Key Takeaways

- Use Binary Search when the condition is monotonic.
- When searching for the first occurrence, continue searching left after finding a valid candidate.
- Use `low + (high - low) / 2` to prevent integer overflow.
- Always consider whether the middle element could be the answer.

## 8. Common Mistakes

- Returning immediately when a bad version is found.
- Searching the right half after finding a bad version.
- Using `(low + high) / 2`, which may cause integer overflow.

## 9. Revision Summary

| Property | Value |
|----------|-------|
| Algorithm | Binary Search |
| Time Complexity | O(log n) |
| Space Complexity | O(1) |
| Search Target | First Bad Version |
| Pattern | First True Condition |
