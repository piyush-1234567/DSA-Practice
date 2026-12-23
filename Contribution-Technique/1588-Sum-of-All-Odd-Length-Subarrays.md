# 1588. Sum of All Odd Length Subarrays

- **Platform:** LeetCode
- **Difficulty:** Easy
- **Pattern:** Contribution Technique
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

## 1. Problem Statement

Given an array `arr`, return the sum of all possible
odd-length subarrays.

### Example

Input: `arr = [1, 4, 2, 5, 3]`

Output: `58`

## 2. Intuition — Contribution Technique

Instead of generating every subarray, calculate how many
times each element contributes to the final answer.

```cpp
ans += arr[i] * count;
```

Here, `count` is the number of odd-length subarrays
containing `arr[i]`.

## 3. Understanding the Subarray Length

Fix the current element `arr[i]`.

Every subarray containing this element consists of
three parts:

```text
[ Left elements | arr[i] | Right elements ]
```

Therefore:

```text
length = leftLength + 1 + rightLength
```

- `leftLength`: Number of selected elements before arr[i].
- `1`: The current element itself.
- `rightLength`: Number of selected elements after arr[i].

For the total length to be odd:

- Even + 1 + Even = Odd
- Odd + 1 + Odd = Odd

Therefore, both lengths must have the same parity.

## 4. Calculate Left and Right Choices

For an array of size `n` and index `i`:

```text
L = i + 1
R = n - i
```

These represent the number of possible choices,
including selecting zero elements.

### Example

For `i = 2` and `n = 5`:

```text
arr = [1, 4, 2, 5, 3]
             ^
           arr[i]

Left lengths  = [0, 1, 2]
Right lengths = [0, 1, 2]
```

Both sides have three possible choices.

### Calculate Even and Odd Choices

Since lengths start from zero:

```text
evenLeft  = ceil(L / 2)
oddLeft   = floor(L / 2)

evenRight = ceil(R / 2)
oddRight  = floor(R / 2)
```

## 5. Calculate Valid Combinations

Only two combinations produce an odd-length subarray:

- Even left + Even right
- Odd left + Odd right

Therefore:

```text
count = evenLeft * evenRight
      + oddLeft * oddRight
```

Substituting the formulas:

```text
count = ceil(L/2) * ceil(R/2)
      + floor(L/2) * floor(R/2)
```

## 6. Detailed Mathematical Derivation

### Case 1: Both L and R are odd

When L and R are odd:

```text
evenLeft  = (L + 1) / 2
oddLeft   = (L - 1) / 2

evenRight = (R + 1) / 2
oddRight  = (R - 1) / 2
```

Substitute into the count formula:

```text
count = evenLeft * evenRight
      + oddLeft * oddRight

count = (L+1)/2 * (R+1)/2
      + (L-1)/2 * (R-1)/2
```

Taking the common denominator:

```text
count = [(L+1)(R+1) + (L-1)(R-1)] / 4
```

Expanding:

```text
count = [LR + L + R + 1
       + LR - L - R + 1] / 4
```

Cancelling L and R:

```text
count = (2LR + 2) / 4
```

Simplifying:

```text
count = (LR + 1) / 2
```

### Case 2: At least one is even

Assume L is even.

```text
evenLeft = L / 2
oddLeft  = L / 2
```

Substitute:

```text
count = L/2 * ceil(R/2)
      + L/2 * floor(R/2)
```

Taking L/2 common:

```text
count = L/2 * [ceil(R/2) + floor(R/2)]
```

Since the number of even and odd choices adds up
to R:

```text
ceil(R/2) + floor(R/2) = R
```

Therefore:

```text
count = L/2 * R
count = LR/2
```

The same reasoning applies when R is even.

## 7. Combining Both Cases

| L | R | Actual Count | (LR+1)/2 |
|---|---|---|---|
| 3 | 3 | 5 | 5 |
| 4 | 5 | 10 | 10 |
| 3 | 4 | 6 | 6 |
| 4 | 4 | 8 | 8 |

Integer division allows us to combine both cases.

- If LR is odd, adding 1 rounds the result upward.
- If LR is even, adding 1 does not change the
  integer division result.

### Final Formula

```text
count = (LR + 1) / 2
```

Substitute `L = i + 1` and `R = n - i`:

```cpp
int count = ((i + 1) * (n - i) + 1) / 2;
```

## 8. C++ Implementation

```cpp
class Solution {
public:
    int sumOddLengthSubarrays(vector<int>& arr) {
        int n = arr.size();
        int ans = 0;

        for (int i = 0; i < n; i++) {
            int count = ((i + 1) * (n - i) + 1) / 2;
            ans += arr[i] * count;
        }

        return ans;
    }
};
```

## 9. Dry Run

Input: `arr = [1, 4, 2, 5, 3]`

| i | arr[i] | L | R | Count | Contribution |
|---|--------|---|---|-------|--------------|
| 0 | 1 | 1 | 5 | 3 | 3 |
| 1 | 4 | 2 | 4 | 4 | 16 |
| 2 | 2 | 3 | 3 | 5 | 10 |
| 3 | 5 | 4 | 2 | 4 | 20 |
| 4 | 3 | 5 | 1 | 3 | 9 |

```text
ans = 3 + 16 + 10 + 20 + 9
ans = 58
```

## 10. Complexity Analysis

- **Time:** O(n) — Traverse the array once.
- **Space:** O(1) — Use constant extra variables.

## 11. Key Takeaway

When a problem asks for the sum of all subarrays,
consider calculating each element's contribution
instead of generating every subarray.

This is the Contribution Technique.
