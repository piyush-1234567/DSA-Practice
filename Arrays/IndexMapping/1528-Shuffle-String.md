# 1528. Shuffle String

- **Difficulty:** Easy
- **Language:** C++
- **Topic:** Array, String, Simulation
- **Approach:** Index Mapping
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Problem Statement

You are given a string `s` and an integer array `indices` of the same length.

The character at the `i-th` position in `s` must be moved to the position `indices[i]` in the shuffled string.

Return the shuffled string.

## Example

**Input:**
```cpp
s = "codeleet"
indices = [4,5,6,7,0,2,1,3]
```

**Output:**
```cpp
"leetcode"
```

## Approach: Index Mapping

### Intuition

Instead of rearranging the original string, we create a new string of the same size.

We use the `indices` array to determine the correct destination of each character.

The key observation is:

```cpp
p[indices[i]] = s[i];
```

Where:
- `s[i]` is the current character.
- `indices[i]` is its destination position.
- `p` is the resulting shuffled string.

### Algorithm

1. Create a string `p` of the same length as `s`.
2. Iterate through every character of `s`.
3. Place `s[i]` at position `indices[i]` in `p`.
4. Return the resulting string.

## Dry Run

**Input:**
```cpp
s = "codeleet"
indices = [4,5,6,7,0,2,1,3]
```

Initially:

```text
p = [_, _, _, _, _, _, _, _]
```

| i | s[i] | indices[i] | Assignment |
|---|------|------------|------------|
| 0 | c | 4 | p[4] = 'c' |
| 1 | o | 5 | p[5] = 'o' |
| 2 | d | 6 | p[6] = 'd' |
| 3 | e | 7 | p[7] = 'e' |
| 4 | l | 0 | p[0] = 'l' |
| 5 | e | 2 | p[2] = 'e' |
| 6 | e | 1 | p[1] = 'e' |
| 7 | t | 3 | p[3] = 't' |

Final string:

```text
Index:  0 1 2 3 4 5 6 7
p:      l e e t c o d e
```

**Output:** `"leetcode"`

## C++ Solution

```cpp
class Solution {
public:
    string restoreString(string s, vector<int>& indices) {
        string p(s.size(), ' ');

        for (int i = 0; i < s.size(); i++) {
            p[indices[i]] = s[i];
        }

        return p;
    }
};
```

## Complexity Analysis

### Time Complexity: O(n)

We traverse the string once, performing a constant-time assignment for each character.

### Space Complexity: O(n)

We create an additional string of length `n` to store the shuffled characters.

## Key Takeaways

- Use direct index mapping for rearrangement problems.
- Avoid unnecessary sorting when destination indices are already provided.
- Each destination index is unique, so every position is filled exactly once.

## Problem Link

[LeetCode 1528 - Shuffle String](https://leetcode.com/problems/shuffle-string/)
