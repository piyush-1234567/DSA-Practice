# 319. Bulb Switcher

- **Difficulty:** Medium
- **Topic:** Mathematics, Number Theory, Perfect Squares
- **LeetCode:** https://leetcode.com/problems/bulb-switcher/

## Problem Statement

There are `n` bulbs initially switched OFF.

- Round 1: Toggle every bulb.
- Round 2: Toggle every second bulb.
- Round 3: Toggle every third bulb.
- ...
- Round n: Toggle the nth bulb.

Return the number of bulbs that remain ON.

## 1. Brute Force Approach

Simulate every round and toggle the corresponding bulbs.

```cpp
class Solution {
public:
    int bulbSwitch(int n) {
        vector<bool> bulbs(n + 1, false);

        for (int i = 1; i <= n; i++) {
            for (int j = i; j <= n; j += i) {
                bulbs[j] = !bulbs[j];
            }
        }

        int count = 0;

        for (int i = 1; i <= n; i++) {
            if (bulbs[i]) count++;
        }

        return count;
    }
};
```

- **Time Complexity:** O(n log n)
- **Space Complexity:** O(n)

## 2. Mathematical Observation

Instead of simulating every round, determine how many times each bulb is toggled.

A bulb at position `i` is toggled whenever the round number divides `i`.

Therefore:

**Number of toggles = Number of divisors of i**

Since every bulb starts OFF:

- Even number of toggles → OFF
- Odd number of toggles → ON

## 3. Understanding Divisors

Consider bulb 12.

Divisors of 12:

1, 2, 3, 4, 6, 12

Total divisors = 6 (even)

Therefore, bulb 12 remains OFF.

Consider bulb 9.

Divisors of 9:

1, 3, 9

Total divisors = 3 (odd)

Therefore, bulb 9 remains ON.

## 4. Why Perfect Squares Have Odd Divisors

Divisors normally occur in pairs.

### Example: 12

- 1 × 12
- 2 × 6
- 3 × 4

Every divisor has a distinct partner.

Total divisors = 6 (even).

### Example: 16

- 1 × 16
- 2 × 8
- 4 × 4

Here, 4 is paired with itself.

Unique divisors:

1, 2, 4, 8, 16

Total divisors = 5 (odd).

**Mathematical derivation:**

For every divisor `d` of `n`, there exists a paired divisor:

\[
\frac{n}{d}
\]

Both divisors are identical when:

\[
d=\frac{n}{d}
\]

\[
d^2=n
\]

\[
d=\sqrt{n}
\]

This happens only when `n` is a perfect square.

Therefore, only perfect squares have an odd number of divisors.

## 5. Mathematical Pattern

| Bulb | Divisor Count | Final State |
|------|---------------|-------------|
| 1 | 1 | ON |
| 2 | 2 | OFF |
| 3 | 2 | OFF |
| 4 | 3 | ON |
| 5 | 2 | OFF |
| 6 | 4 | OFF |
| 7 | 2 | OFF |
| 8 | 4 | OFF |
| 9 | 3 | ON |
| 10 | 4 | OFF |

Only bulbs at perfect square positions remain ON.

## 6. Deriving the Formula

Perfect squares follow the pattern:

\[
1^2,2^2,3^2,4^2,\ldots,k^2
\]

The largest perfect square must satisfy:

\[
k^2\leq n
\]

Taking the square root:

\[
k\leq\sqrt{n}
\]

Since `k` must be an integer:

\[
\boxed{k=\lfloor\sqrt{n}\rfloor}
\]

Therefore, the total number of bulbs remaining ON is:

**Answer = floor(sqrt(n))**

## 7. Dry Run

Input:

```text
n = 10
```

Perfect squares less than or equal to 10:

```text
1, 4, 9
```

\[
\sqrt{10}=3.162...
\]

\[
\lfloor3.162...\rfloor=3
\]

Output:

```text
3
```

## 8. Optimal C++ Solution

```cpp
class Solution {
public:
    int bulbSwitch(int n) {
        return floor(sqrt(n));
    }
};
```

### Why does this work?

- `sqrt(n)` calculates the square root.
- `floor()` removes the fractional part.
- The result equals the number of perfect squares up to `n`.

## 9. Complexity Analysis

- **Time Complexity:** O(1)
- **Space Complexity:** O(1)

## 10. Key Takeaways

- Avoid simulation when a mathematical pattern exists.
- Divisors generally occur in pairs.
- Perfect squares have an odd number of divisors.
- Only perfect square bulbs remain ON.
- The number of perfect squares up to n is floor(sqrt(n)).

## 11. Revision Notes

Whenever a problem involves:

- Divisor counting
- Repeated toggling
- Odd and even operations
- Perfect squares

Think about mathematical optimization before brute force.
