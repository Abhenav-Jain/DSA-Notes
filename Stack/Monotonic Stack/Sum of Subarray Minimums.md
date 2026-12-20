# Sum of Subarray Minimums — Monotonic Stack + Contribution Technique

**LeetCode:** 907 — Sum of Subarray Minimums

**Pattern:** Monotonic Stack + Contribution Technique

**Difficulty:** Medium

**Core Idea:** Instead of calculating the minimum of every subarray, calculate how many subarrays consider each element as their minimum.

---

## 1. Problem Statement

Given an integer array `arr`, find the sum of minimum elements of every possible contiguous subarray.

Return the answer modulo `10^9 + 7`.

### Example

```text
Input:  arr = [3, 1, 2, 4]

All subarrays and their minimums:

[3]          → 3
[1]          → 1
[2]          → 2
[4]          → 4
[3, 1]       → 1
[1, 2]       → 1
[2, 4]       → 2
[3, 1, 2]    → 1
[1, 2, 4]    → 1
[3, 1, 2, 4] → 1

Output = 17
```

---

## 2. Brute Force vs Optimized Approach

### Brute Force

Generate every possible contiguous subarray and calculate its minimum.

Using a running minimum, we can solve it in O(n²).

However, for large arrays, this is inefficient.

### Optimized Approach

Use the **Contribution Technique**.

Instead of asking:

"What is the minimum of every subarray?"

Ask:

"In how many subarrays does each element act as the minimum?"

This changes the perspective of the problem completely.

We calculate each element's contribution independently and sum all contributions.

**Target Complexity: O(n) Time and O(n) Space.**

---

## 3. Core Intuition — Contribution Technique

Consider:

```text
arr = [3, 1, 2, 4]
```

Let's focus on the element `2` at index `2`.

```text
Index:  0  1  2  3
Array: [3, 1, 2, 4]
             ↑
         Current Element
```

We need to find two boundaries:

1. Previous Smaller Element (PSE)
2. Next Smaller Element (NSE)

These boundaries determine how far we can extend a subarray while keeping the current element as its minimum.

For element `2`:

```text
Previous Smaller Element = 1
Next Smaller Element     = No element
```

Therefore:

```text
PSE index = 1
NSE index = 4  (virtual boundary)
```

The current element can be the minimum in these subarrays:

```text
[2]
[2, 4]
```

Total = 2 subarrays.

Its contribution:

```text
2 × 2 = 4
```

---

## 4. Mathematical Derivation

For every index `i`, define:

- `PSE[i]` = Index of previous strictly smaller element.
- `NSE[i]` = Index of next smaller or equal element.

If no previous smaller element exists:

```text
PSE[i] = -1
```

If no next smaller or equal element exists:

```text
NSE[i] = n
```

### Step 1: Calculate Left Choices

The subarray can start anywhere between `PSE[i] + 1` and `i`.

Therefore:

```text
Left = i - PSE[i]
```

### Step 2: Calculate Right Choices

The subarray can end anywhere between `i` and `NSE[i] - 1`.

Therefore:

```text
Right = NSE[i] - i
```

### Step 3: Calculate Number of Valid Subarrays

Every valid starting position can combine with every valid ending position.

By the multiplication principle:

```text
Count = Left × Right
```

### Step 4: Calculate Contribution

Every such subarray has `arr[i]` as its minimum.

Therefore:

```text
Contribution = arr[i] × Left × Right
```

### Final Formula

\[
\boxed{
Answer = \sum_{i=0}^{n-1} arr[i]\times
(i-PSE[i])\times(NSE[i]-i)
}
\]

Take modulo `10^9 + 7`.

**Most Important Insight:** We are counting the number of subarrays owned by each element, not explicitly generating those subarrays.

---

## 5. Why Do We Need PSE and NSE?

Let's understand the role of both boundaries.

Suppose:

```text
arr = [3, 1, 2, 4]
```

For `arr[2] = 2`:

```text
PSE index = 1
NSE index = 4
```

The previous smaller element at index `1` prevents us from extending the starting boundary further left.

Similarly, the next smaller-or-equal element at index `4` (virtual boundary) prevents us from extending the ending boundary further right.

Visual representation:

```text
[3, 1, 2, 4]
     ↑  ↑
    PSE Current
```

Left choices:

```text
2 - 1 = 1
```

Right choices:

```text
4 - 2 = 2
```

Total valid subarrays:

```text
1 × 2 = 2
```

Contribution:

```text
2 × 1 × 2 = 4
```

---

## 6. PSE — Previous Smaller Element

We need the index of the previous strictly smaller element.

### Traversal

Left to Right.

### Stack

Monotonic Increasing Stack.

### Pop Condition

```cpp
arr[i] <= arr[st.top()]
```

Why?

We need a strictly smaller element.

Therefore, greater and equal elements must be removed.

### C++ Implementation

```cpp
vector<int> PSE(vector<int>& arr) {
    int n = arr.size();

    stack<int> st;
    vector<int> pse(n, -1);

    for(int i = 0; i < n; i++) {

        while(!st.empty() && arr[i] <= arr[st.top()]) {
            st.pop();
        }

        if(!st.empty()) {
            pse[i] = st.top();
        }

        st.push(i);
    }

    return pse;
}
```

**Important:** We store indices, not values, because the contribution formula requires boundary positions.

---

## 7. NSE — Next Smaller or Equal Element

We need the index of the next smaller OR equal element.

Notice that this is slightly different from the ordinary Next Smaller Element problem.

### Traversal

Right to Left.

### Pop Condition

```cpp
arr[i] < arr[st.top()]
```

Why only `<`?

We want the next smaller OR equal element to remain a boundary.

If an equal element is encountered, it must NOT be popped.

### C++ Implementation

```cpp
vector<int> NSE(vector<int>& arr) {
    int n = arr.size();

    stack<int> st;
    vector<int> nse(n, n);

    for(int i = n-1; i >= 0; i--) {

        while(!st.empty() && arr[i] < arr[st.top()]) {
            st.pop();
        }

        if(!st.empty()) {
            nse[i] = st.top();
        }

        st.push(i);
    }

    return nse;
}
```

---

## 8. CRITICAL CONCEPT — Duplicate Elements & Tie-Breaking

This is the most important conceptual detail of the problem.

Consider:

```text
arr = [2, 2]
```

Possible subarrays:

```text
[2]       → 2
[2]       → 2
[2, 2]    → 2

Answer = 6
```

The problem:

If both occurrences of `2` claim `[2, 2]` as their contribution, we count the same subarray twice.

We need a consistent ownership rule.

### Our Rule: Rightmost Occurrence Wins Ties

To achieve this:

| Boundary | Requirement | Pop Condition |
|---|---|---|
| PSE | Previous strictly smaller | `arr[i] <= arr[st.top()]` |
| NSE | Next smaller or equal | `arr[i] < arr[st.top()]` |

### Why Does This Work?

For the left occurrence of `2`:

```text
PSE = -1
NSE = 1
Left = 1
Right = 1
Contribution = 2
```

For the right occurrence of `2`:

```text
PSE = -1
NSE = 2
Left = 2
Right = 1
Contribution = 4
```

Total:

```text
2 + 4 = 6
```

The subarray `[2, 2]` is assigned only to the rightmost occurrence.

**Golden Rule:**

For Sum of Subarray Minimums:

- PSE = Previous Strictly Smaller.
- NSE = Next Smaller or Equal.

This asymmetric boundary selection prevents double-counting.

---

## 9. Complete Dry Run

```text
arr = [3, 1, 2, 4]

PSE = [-1, -1, 1, 2]

NSE = [ 1,  4, 4, 4]
```

Contribution calculation:

| Index | Element | PSE | NSE | Left | Right | Contribution |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 3 | -1 | 1 | 1 | 1 | 3 |
| 1 | 1 | -1 | 4 | 2 | 3 | 6 |
| 2 | 2 | 1 | 4 | 1 | 2 | 4 |
| 3 | 4 | 2 | 4 | 1 | 1 | 4 |

Final calculation:

```text
Answer = 3 + 6 + 4 + 4

Answer = 17
```

---

## 10. Complete C++ Implementation

```cpp
class Solution {
    int mod = 1e9 + 7;

public:
    vector<int> PSE(vector<int>& arr) {
        int n = arr.size();

        stack<int> st;
        vector<int> pse(n, -1);

        for(int i = 0; i < n; i++) {

            while(!st.empty() && arr[i] <= arr[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                pse[i] = st.top();
            }

            st.push(i);
        }

        return pse;
    }

    vector<int> NSE(vector<int>& arr) {
        int n = arr.size();

        stack<int> st;
        vector<int> nse(n, n);

        for(int i = n-1; i >= 0; i--) {

            while(!st.empty() && arr[i] < arr[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                nse[i] = st.top();
            }

            st.push(i);
        }

        return nse;
    }

    int sumSubarrayMins(vector<int>& arr) {
        int n = arr.size();

        vector<int> pse = PSE(arr);
        vector<int> nse = NSE(arr);

        long long sum = 0;

        for(int i = 0; i < n; i++) {

            long long left = i - pse[i];
            long long right = nse[i] - i;

            long long contrib = (left * right) % mod;

            contrib = (contrib * arr[i]) % mod;

            sum = (sum + contrib) % mod;
        }

        return (int)sum;
    }
};
```

---

## 11. Python Implementation

```python
class Solution:
    def sumSubarrayMins(self, arr):
        MOD = 10**9 + 7
        n = len(arr)

        # Previous Strictly Smaller Element
        pse = [-1] * n
        st = []

        for i in range(n):

            while st and arr[i] <= arr[st[-1]]:
                st.pop()

            if st:
                pse[i] = st[-1]

            st.append(i)

        # Next Smaller or Equal Element
        nse = [n] * n
        st = []

        for i in range(n - 1, -1, -1):

            while st and arr[i] < arr[st[-1]]:
                st.pop()

            if st:
                nse[i] = st[-1]

            st.append(i)

        # Contribution Technique
        total = 0

        for i in range(n):

            left = i - pse[i]
            right = nse[i] - i

            contrib = (arr[i] * left * right) % MOD

            total = (total + contrib) % MOD

        return total
```

---

## 12. Complexity Analysis

| Operation | Time Complexity |
|---|---|
| PSE calculation | O(n) |
| NSE calculation | O(n) |
| Contribution calculation | O(n) |
| **Overall** | **O(n)** |

### Space Complexity

- PSE array: O(n)
- NSE array: O(n)
- Monotonic Stack: O(n)

**Total Auxiliary Space: O(n)**

Although nested while loops are used, each element is pushed and popped at most once per traversal.

Therefore, the overall time complexity remains O(n).

---

## 13. Important Edge Cases

### Case 1: Duplicate Elements

```text
Input:  [2, 2]
Output: 6
```

Tests asymmetric boundary handling.

### Case 2: Increasing Array

```text
Input:  [1, 2, 3, 4]
Output: 20
```

### Case 3: Decreasing Array

```text
Input:  [4, 3, 2, 1]
Output: 20
```

### Case 4: Single Element

```text
Input:  [10]
Output: 10
```

### Case 5: All Equal Elements

```text
Input:  [3, 3, 3]
Output: 18
```

---

## 14. Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Problem | Sum of minimums of all subarrays |
| Technique | Contribution Technique |
| Data Structure | Monotonic Stack |
| PSE | Previous strictly smaller index |
| NSE | Next smaller or equal index |
| PSE Traversal | Left to Right |
| NSE Traversal | Right to Left |
| PSE Pop | `arr[i] <= arr[st.top()]` |
| NSE Pop | `arr[i] < arr[st.top()]` |
| Left Choices | `i - pse[i]` |
| Right Choices | `nse[i] - i` |
| Contribution | `arr[i] * left * right` |
| Modulo | `10^9 + 7` |
| Time | O(n) |
| Space | O(n) |

### Most Important Formula

```cpp
left = i - pse[i];
right = nse[i] - i;

contribution = arr[i] * left * right;
```

---

## 15. Pattern Recognition — Related Problems

Once this problem is mastered, explore:

| Problem | LeetCode |
|---|---|
| Sum of Subarray Minimums | 907 |
| Sum of Subarray Ranges | 2104 |
| Largest Rectangle in Histogram | 84 |
| Maximal Rectangle | 85 |
| Online Stock Span | 901 |
| Trapping Rain Water | 42 |

### How to Recognize Contribution-Based Problems?

Whenever a problem asks for the sum of minimums or maximums of all subarrays, consider:

1. Can each element be assigned ownership of certain subarrays?
2. Can I find its boundaries using monotonic stacks?
3. Can I count valid starting and ending positions?
4. Can I calculate its contribution using multiplication?

If yes, the Contribution Technique may be the right approach.

---

## Final Takeaway

**The entire problem revolves around three ideas:**

1. Find the boundaries using PSE and NSE.
2. Count valid subarrays using `Left × Right`.
3. Calculate each element's contribution and sum them.

The biggest learning from this problem is not just Monotonic Stack.

It is learning how to transform a problem involving all subarrays into an element-wise contribution problem.

**Master this pattern — it unlocks several advanced stack problems.**
