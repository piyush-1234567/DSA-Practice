# 672. Bulb Switcher II

- **Difficulty:** Medium
- **Topics:** Mathematics, Bit Manipulation, Combinatorics
- **Approach:** Pattern Recognition + Mathematical Counting
- **Platform:** LeetCode
- **Problem Link:** [LeetCode 672](https://leetcode.com/problems/bulb-switcher-ii/)

## Problem Statement

There are `n` bulbs, initially all ON. You must press exactly `m`
times using the following four buttons:

| Button | Operation |
|--------|-----------|
| A | Toggle all bulbs |
| B | Toggle even-indexed bulbs |
| C | Toggle odd-indexed bulbs |
| D | Toggle bulbs at positions 1, 4, 7, 10... |

Return the number of distinct final configurations.

## Approach

### Observation 1: Even and Odd Presses

Pressing the same button twice cancels its effect.

```text
1 → 0 → 1
```

- Even presses → No effect.
- Odd presses → Same effect as pressing once.
- The order of button presses does not matter.

### Observation 2: Periodicity

The buttons operate on repeating patterns of lengths 1, 2 and 3.

LCM(1, 2, 3) = 6

Therefore, bulb patterns repeat every 6 positions.

### Observation 3: First Three Bulbs

The first three bulbs are sufficient to determine the entire
configuration because the toggle patterns are related.

Thus, the maximum number of distinct configurations is:

2³ = 8

## Dry Run

### Case 1: m = 0

```text
Initial state: 111
Answer: 1
```

### Case 2: m = 1

```text
111
 ├── A → 000
 ├── B → 101
 ├── C → 010
 └── D → 011
```

Answer = 4

### Case 3: m = 2

| Button Combination | Final State |
|--------------------|-------------|
| A + A | 111 |
| A + B | 010 |
| A + C | 101 |
| A + D | 100 |
| B + C | 000 |
| B + D | 001 |
| C + D | 110 |

Answer = 7

### Case 4: m >= 3

All eight configurations are achievable.

```text
000  001  010  011
100  101  110  111
```

Additional presses cannot increase the number of configurations.
Any extra pair of presses cancels out.

Answer = 8

## Final Observation Table

| Presses (m) | n = 1 | n = 2 | n >= 3 |
|-------------|-------|-------|--------|
| 0           | 1     | 1     | 1      |
| 1           | 2     | 3     | 4      |
| 2           | 2     | 4     | 7      |
| >= 3        | 2     | 4     | 8      |

## C++ Solution

```cpp
class Solution {
public:
    int flipLights(int n, int m) {
        if (m == 0)
            return 1;

        if (n == 1)
            return 2;

        if (n == 2) {
            if (m == 1)
                return 3;
            return 4;
        }

        if (m == 1)
            return 4;

        if (m == 2)
            return 7;

        return 8;
    }
};
```

## Complexity Analysis

- **Time Complexity:** O(1)
- **Space Complexity:** O(1)

The answer is calculated using mathematical observations
without simulating button presses.

## Key Takeaways

- XOR and toggle properties.
- Even and odd operation counts.
- Pattern recognition and periodicity.
- Counting distinct configurations.
- Mathematical state-space reduction.

## Tags

`Math` `Bit Manipulation` `Combinatorics` `Pattern Recognition`
