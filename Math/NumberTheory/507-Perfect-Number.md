# 507. Perfect Number

- **Difficulty:** Easy
- **Topic:** Mathematics, Number Theory
- **Pattern:** Divisor Pair Enumeration
- **LeetCode:** [507. Perfect Number](https://leetcode.com/problems/perfect-number/)

## 1. Problem Statement

A perfect number is a positive integer equal to the sum of all its positive divisors, excluding itself.

Given an integer `num`, return `true` if it is a perfect number, otherwise return `false`.

### Example 1

**Input:** `num = 28`

**Output:** `true`

**Explanation:**

```text
Proper divisors: 1, 2, 4, 7, 14
Sum = 1 + 2 + 4 + 7 + 14 = 28
```

### Example 2

**Input:** `num = 7`

**Output:** `false`

**Explanation:**

```text
Proper divisors: 1
Sum = 1 != 7
```

---

## 2. Brute Force Approach

### Intuition

Iterate through every integer from `1` to `num - 1` and check whether it divides `num` evenly.

### Algorithm

1. Initialize `sum = 0`.
2. Iterate from `1` to `num - 1`.
3. If `num % i == 0`, add `i` to `sum`.
4. Return `sum == num`.

### C++ Code

```cpp
class Solution {
public:
    bool checkPerfectNumber(int num) {
        long long sum = 0;

        for(int i = 1; i < num; i++) {
            if(num % i == 0) {
                sum += i;
            }
        }

        return sum == num;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

### Disadvantage

We are checking every integer, even though divisors occur in pairs.

---

## 3. Optimized Approach — Divisor Pairs

### Intuition

Every divisor has a corresponding paired divisor.

For example, consider `num = 28`:

| Divisor (i) | Paired Divisor (num/i) |
|---|---|
| 1 | 28 |
| 2 | 14 |
| 4 | 7 |
| 7 | 4 (Repeated) |
| 14 | 2 (Repeated) |

Once we cross the square root of the number, divisor pairs start repeating.

Therefore, we only need to iterate up to the square root of `num`.

---

## 4. Mathematical Derivation

Suppose `i` is a divisor of `num`.

Then:

$$
num = i \times j
$$

Rearranging:

$$
j = \frac{num}{i}
$$

Therefore, whenever `num % i == 0`, we have two divisors:

- `i`
- `num / i`

### Why iterate only up to the square root?

For any divisor pair:

$$
i \times j = num
$$

Assuming:

$$
i \leq j
$$

Then:

$$
i^2 \leq num
$$

Taking the square root:

$$
i \leq \sqrt{num}
$$

Therefore, the loop condition becomes:

```cpp
i * i <= num
```

This reduces the time complexity from O(n) to O(√n).

---

## 5. Handling Duplicate Divisors

When `num` is a perfect square, both divisors can be equal.

For example:

$$
36 = 6 \times 6
$$

When `i = 6`:

```text
i = 6
num / i = 6
```

Adding both would count the same divisor twice.

Therefore, we add the paired divisor only when:

```cpp
if(i != num / i) {
    sum += num / i;
}
```

---

## 6. Why Initialize Sum with 1?

Every integer greater than 1 has `1` as a proper divisor.

Since we start iterating from `2`, we initialize:

```cpp
long long sum = 1;
```

### Edge Case: num = 1

The number `1` has no proper divisors.

Therefore, it is not a perfect number.

```cpp
if(num == 1) {
    return false;
}
```

---

## 7. Optimized Algorithm

1. If `num == 1`, return `false`.
2. Initialize `sum = 1`.
3. Iterate from `2` while `i * i <= num`.
4. Check whether `i` divides `num`.
5. If it does:
   - Add `i` to `sum`.
   - If `i != num / i`, add `num / i` to `sum`.
6. Return `sum == num`.

---

## 8. Dry Run

**Input:** `num = 28`

Initially:

```text
sum = 1
```

| i | i * i <= 28 | Divisor? | Paired Divisor | Sum |
|---|---|---|---|---|
| 2 | Yes | Yes | 14 | 17 |
| 3 | Yes | No | — | 17 |
| 4 | Yes | Yes | 7 | 28 |
| 5 | No | — | — | 28 |

### Final Comparison

```text
sum = 28
num = 28

sum == num → true
```

Therefore, 28 is a perfect number.

---

## 9. Optimized C++ Solution

```cpp
class Solution {
public:
    bool checkPerfectNumber(int num) {
        if(num == 1) {
            return false;
        }

        long long sum = 1;

        for(int i = 2; i * i <= num; i++) {
            if(num % i == 0) {
                sum += i;

                if(i != num / i) {
                    sum += num / i;
                }
            }
        }

        return sum == num;
    }
};
```

---

## 10. Complexity Analysis

### Time Complexity: O(√n)

We iterate only up to the square root of `num`.

### Space Complexity: O(1)

We use a constant number of variables.

### Approach Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n) | O(1) |
| Divisor Pairs | O(√n) | O(1) |

---

## 11. Edge Cases

| Input | Output | Reason |
|---|---|---|
| 1 | false | No proper divisors |
| 2 | false | Sum = 1 |
| 6 | true | 1 + 2 + 3 = 6 |
| 7 | false | Sum = 1 |
| 28 | true | Sum = 28 |
| 36 | false | Sum = 55 |
| 496 | true | Sum = 496 |

---

## 12. Key Takeaways

- Divisors occur in pairs.
- The paired divisor can be calculated using `num / i`.
- Iterating up to the square root reduces time complexity.
- Avoid double-counting divisors for perfect squares.
- Always handle edge cases.
- Exclude the number itself when calculating proper divisors.

---

## 13. Related Problems

- [319. Bulb Switcher](https://leetcode.com/problems/bulb-switcher/)
- [367. Valid Perfect Square](https://leetcode.com/problems/valid-perfect-square/)
- [1492. The kth Factor of n](https://leetcode.com/problems/the-kth-factor-of-n/)

---

## 14. DSA Classification

- **Category:** Mathematics
- **Subcategory:** Number Theory
- **Pattern:** Divisor Pair Enumeration
- **Optimization:** Square Root Optimization
- **Difficulty:** Easy
