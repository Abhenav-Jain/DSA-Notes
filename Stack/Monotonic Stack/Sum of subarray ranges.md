# Sum of Subarray Ranges — Monotonic Stack

**LeetCode:** 2104 — Sum of Subarray Ranges

**Pattern:** Monotonic Stack + Contribution Technique

**Difficulty:** Medium

**Core Idea:** Calculate the sum of maximums and minimums of all subarrays independently using contribution technique, then subtract them.

---

## 1. Problem Understanding

Given an integer array `nums`, calculate the sum of ranges of all possible contiguous subarrays.

**Range of a subarray:**

```text
Range = Maximum Element - Minimum Element
```

We need to return the sum of ranges of every possible subarray.

### Example

```text
Input: nums = [1, 2, 3]

All subarrays:

[1]       → 1 - 1 = 0
[2]       → 2 - 2 = 0
[3]       → 3 - 3 = 0

[1, 2]    → 2 - 1 = 1
[2, 3]    → 3 - 2 = 1

[1, 2, 3] → 3 - 1 = 2

Output = 0 + 0 + 0 + 1 + 1 + 2

Output = 4
```

---

## 2. Core Mathematical Observation

Instead of calculating the range of every subarray independently, break the problem into two independent calculations.

For every subarray:

```text
Range = Maximum - Minimum
```

Therefore:

\[
\sum Range =
\sum Maximum - \sum Minimum
\]

**Final Formula:**

\[
\boxed{
Answer = SumOfSubarrayMaximums -
SumOfSubarrayMinimums
}
\]

Now we have two smaller problems:

1. Find the sum of minimums of all subarrays.
2. Find the sum of maximums of all subarrays.

We already know how to solve both using Monotonic Stack and Contribution Technique.

---

## 3. Contribution Technique — Recap

The central idea is to calculate how many subarrays consider a particular element as their minimum or maximum.

For every element `nums[i]`, identify:

- Previous boundary.
- Next boundary.

Then calculate:

```text
Left  = i - Previous Boundary
Right = Next Boundary - i

Number of subarrays = Left × Right

Contribution = nums[i] × Left × Right
```

The same mathematical technique works for both minimums and maximums.

Only the boundary conditions change.

---

# PART A — Sum of Subarray Minimums

## 4. Finding Minimum Contributions

To calculate how many subarrays consider `nums[i]` as their minimum, we need two boundaries.

### A. PSE — Previous Smaller Element

Find the previous strictly smaller element.

- Traversal: Left to Right.
- Stack: Monotonic Increasing.
- Store: Indices.

**Pop Condition:**

```cpp
nums[i] <= nums[st.top()]
```

Why?

We need a strictly smaller element, so greater and equal elements must be removed.

If no previous smaller element exists:

```text
PSE[i] = -1
```

### B. NSE — Next Smaller or Equal Element

Find the next smaller OR equal element.

- Traversal: Right to Left.
- Stack: Monotonic Increasing.
- Store: Indices.

**Pop Condition:**

```cpp
nums[i] < nums[st.top()]
```

Why?

We retain equal elements because they act as boundaries for tie-breaking.

If no next smaller or equal element exists:

```text
NSE[i] = n
```

### Minimum Contribution Formula

```cpp
left = i - pse[i];
right = nse[i] - i;

contribution = nums[i] * left * right;
```

Therefore:

\[
SumMin = \sum nums[i]\times
(i-PSE[i])\times(NSE[i]-i)
\]

---

# PART B — Sum of Subarray Maximums

## 5. Finding Maximum Contributions

Now we reverse the logic.

To calculate how many subarrays consider `nums[i]` as their maximum, we need:

1. Previous Greater Element (PGE).
2. Next Greater Element (NGE).

### A. PGE — Previous Greater Element

Find the previous greater OR equal element.

- Traversal: Left to Right.
- Stack: Monotonic Decreasing.
- Store: Indices.

**Pop Condition:**

```cpp
nums[i] > nums[st.top()]
```

Why?

We want the previous greater-or-equal element.

Therefore, we remove only elements strictly smaller than the current element.

Equal elements remain as boundaries.

If no previous greater-or-equal element exists:

```text
PGE[i] = -1
```

### B. NGE — Next Greater Element

Find the next strictly greater element.

- Traversal: Right to Left.
- Stack: Monotonic Decreasing.
- Store: Indices.

**Pop Condition:**

```cpp
nums[i] >= nums[st.top()]
```

Why?

We need a strictly greater element.

Therefore, smaller and equal elements must be removed.

If no next greater element exists:

```text
NGE[i] = n
```

### Maximum Contribution Formula

```cpp
left = i - pge[i];
right = nge[i] - i;

contribution = nums[i] * left * right;
```

Therefore:

\[
SumMax = \sum nums[i]\times
(i-PGE[i])\times(NGE[i]-i)
\]

---

## 6. CRITICAL CONCEPT — Duplicate Handling

This is one of the most important parts of this problem.

When duplicate elements exist, we must prevent the same subarray from being counted multiple times.

We use asymmetric boundary conditions to assign ownership of subarrays containing equal minimums or maximums.

### For Minimum Contributions

| Boundary | Requirement | Pop Condition |
|---|---|---|
| PSE | Previous strictly smaller | `nums[i] <= nums[st.top()]` |
| NSE | Next smaller or equal | `nums[i] < nums[st.top()]` |

**Ownership:** Rightmost occurrence wins ties.

### For Maximum Contributions

| Boundary | Requirement | Pop Condition |
|---|---|---|
| PGE | Previous greater or equal | `nums[i] > nums[st.top()]` |
| NGE | Next strictly greater | `nums[i] >= nums[st.top()]` |

**Ownership:** Leftmost occurrence wins ties.

### Why Asymmetric Conditions?

Consider:

```text
nums = [2, 2]
```

For minimum contributions:

- The rightmost `2` owns `[2,2]`.

For maximum contributions:

- The leftmost `2` owns `[2,2]`.

Both approaches count the subarray exactly once.

**Golden Rule:** When calculating contributions in the presence of duplicates, carefully decide which occurrence owns tied subarrays.

---

## 7. Complete C++ Implementation

```cpp
class Solution {
public:

    // Previous Smaller Element
    vector<int> PSE(vector<int>& nums) {
        int n = nums.size();

        stack<int> st;
        vector<int> pse(n, -1);

        for(int i = 0; i < n; i++) {

            while(!st.empty() && nums[i] <= nums[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                pse[i] = st.top();
            }

            st.push(i);
        }

        return pse;
    }

    // Next Smaller or Equal Element
    vector<int> NSE(vector<int>& nums) {
        int n = nums.size();

        stack<int> st;
        vector<int> nse(n, n);

        for(int i = n-1; i >= 0; i--) {

            while(!st.empty() && nums[i] < nums[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                nse[i] = st.top();
            }

            st.push(i);
        }

        return nse;
    }

    // Next Greater Element
    vector<int> NGE(vector<int>& nums) {
        int n = nums.size();

        stack<int> st;
        vector<int> nge(n, n);

        for(int i = n-1; i >= 0; i--) {

            while(!st.empty() && nums[i] >= nums[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                nge[i] = st.top();
            }

            st.push(i);
        }

        return nge;
    }

    // Previous Greater or Equal Element
    vector<int> PGE(vector<int>& nums) {
        int n = nums.size();

        stack<int> st;
        vector<int> pge(n, -1);

        for(int i = 0; i < n; i++) {

            while(!st.empty() && nums[i] > nums[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                pge[i] = st.top();
            }

            st.push(i);
        }

        return pge;
    }

    // Sum of Subarray Minimums
    long long SumsubArrayMin(vector<int>& nums) {
        int n = nums.size();

        vector<int> pse = PSE(nums);
        vector<int> nse = NSE(nums);

        long long total = 0;

        for(int i = 0; i < n; i++) {

            long long left = i - pse[i];
            long long right = nse[i] - i;

            total += left * right * nums[i];
        }

        return total;
    }

    // Sum of Subarray Maximums
    long long SumsubArrayMax(vector<int>& nums) {
        int n = nums.size();

        vector<int> pge = PGE(nums);
        vector<int> nge = NGE(nums);

        long long total = 0;

        for(int i = 0; i < n; i++) {

            long long left = i - pge[i];
            long long right = nge[i] - i;

            total += left * right * nums[i];
        }

        return total;
    }

    // Final Answer
    long long subArrayRanges(vector<int>& nums) {

        return SumsubArrayMax(nums) -
               SumsubArrayMin(nums);
    }
};
```

---

## 8. Python Implementation

```python
class Solution:
    def subArrayRanges(self, nums):
        n = len(nums)

        # Previous Smaller Element
        pse = [-1] * n
        st = []

        for i in range(n):
            while st and nums[i] <= nums[st[-1]]:
                st.pop()

            if st:
                pse[i] = st[-1]

            st.append(i)

        # Next Smaller or Equal Element
        nse = [n] * n
        st = []

        for i in range(n - 1, -1, -1):
            while st and nums[i] < nums[st[-1]]:
                st.pop()

            if st:
                nse[i] = st[-1]

            st.append(i)

        # Previous Greater or Equal Element
        pge = [-1] * n
        st = []

        for i in range(n):
            while st and nums[i] > nums[st[-1]]:
                st.pop()

            if st:
                pge[i] = st[-1]

            st.append(i)

        # Next Greater Element
        nge = [n] * n
        st = []

        for i in range(n - 1, -1, -1):
            while st and nums[i] >= nums[st[-1]]:
                st.pop()

            if st:
                nge[i] = st[-1]

            st.append(i)

        # Sum of Subarray Minimums
        min_sum = 0

        for i in range(n):
            left = i - pse[i]
            right = nse[i] - i

            min_sum += nums[i] * left * right

        # Sum of Subarray Maximums
        max_sum = 0

        for i in range(n):
            left = i - pge[i]
            right = nge[i] - i

            max_sum += nums[i] * left * right

        return max_sum - min_sum
```

**Python Note:** Python integers automatically support arbitrary precision, so explicit `long long` or modulo handling is unnecessary here.

---

## 9. Complete Dry Run

Consider:

```text
nums = [1, 2, 3]
```

### Step 1: Calculate PSE and NSE

```text
PSE = [-1, 0, 1]
NSE = [ 3, 3, 3]
```

Minimum contributions:

| i | Element | Left | Right | Contribution |
|---|---:|---:|---:|---:|
| 0 | 1 | 1 | 3 | 3 |
| 1 | 2 | 1 | 2 | 4 |
| 2 | 3 | 1 | 1 | 3 |

```text
Sum of Minimums = 3 + 4 + 3 = 10
```

### Step 2: Calculate PGE and NGE

```text
PGE = [-1, -1, -1]
NGE = [ 1,  2,  3]
```

Maximum contributions:

| i | Element | Left | Right | Contribution |
|---|---:|---:|---:|---:|
| 0 | 1 | 1 | 1 | 1 |
| 1 | 2 | 2 | 1 | 4 |
| 2 | 3 | 3 | 1 | 9 |

```text
Sum of Maximums = 1 + 4 + 9 = 14
```

### Step 3: Calculate Final Answer

```text
Answer = Sum of Maximums - Sum of Minimums

Answer = 14 - 10

Answer = 4
```

---

## 10. Complexity Analysis

Let `n` be the size of the input array.

| Operation | Time Complexity |
|---|---|
| PSE | O(n) |
| NSE | O(n) |
| PGE | O(n) |
| NGE | O(n) |
| Sum of Minimums | O(n) |
| Sum of Maximums | O(n) |

**Overall Time Complexity: O(n)**

**Auxiliary Space Complexity: O(n)**

Each monotonic stack operation is amortized O(n), because every index is pushed and popped at most once per traversal.

---

## 11. Important Edge Cases

### Case 1: Duplicate Elements

```text
Input:  [2, 2]
Output: 0
```

Both subarrays have range zero.

### Case 2: Increasing Array

```text
Input:  [1, 2, 3]
Output: 4
```

### Case 3: Decreasing Array

```text
Input:  [3, 2, 1]
Output: 4
```

### Case 4: All Equal Elements

```text
Input:  [5, 5, 5]
Output: 0
```

### Case 5: Negative Numbers

```text
Input:  [-3, -1, -2]
Output: 5
```

Remember: The contribution formula works with negative values as well.

---

## 12. Ultimate Monotonic Stack Revision Table

This table is especially important. It combines all four fundamental patterns.

| Pattern | Traversal | Pop Condition | Boundary |
|---|---|---|---|
| PSE | Left → Right | `arr[i] <= arr[top]` | Previous strictly smaller |
| NSE | Right → Left | `arr[i] < arr[top]` | Next smaller or equal |
| PGE | Left → Right | `arr[i] > arr[top]` | Previous greater or equal |
| NGE | Right → Left | `arr[i] >= arr[top]` | Next strictly greater |

### Contribution Formulas

**For Minimums:**

```cpp
left = i - pse[i];
right = nse[i] - i;

minContribution = nums[i] * left * right;
```

**For Maximums:**

```cpp
left = i - pge[i];
right = nge[i] - i;

maxContribution = nums[i] * left * right;
```

**Final Answer:**

```cpp
answer = maxSum - minSum;
```

---

## 13. Pattern Recognition — Where Else Can We Apply This?

| Problem | Concept |
|---|---|
| LC 907 — Sum of Subarray Minimums | Minimum Contribution |
| LC 2104 — Sum of Subarray Ranges | Maximum Contribution - Minimum Contribution |
| LC 84 — Largest Rectangle in Histogram | Nearest Smaller Boundaries |
| LC 85 — Maximal Rectangle | Histogram + Monotonic Stack |
| LC 901 — Online Stock Span | Previous Greater Element |
| LC 42 — Trapping Rain Water | Boundary-Based Reasoning |

---

## 14. Final Revision Checklist

Before considering this problem mastered, make sure you can independently explain:

- [ ] Why `Sum of Ranges = Sum of Maximums - Sum of Minimums`.
- [ ] How Contribution Technique avoids generating every subarray.
- [ ] Why `Left × Right` counts valid subarrays.
- [ ] Difference between PSE, NSE, PGE and NGE.
- [ ] Why duplicate handling requires asymmetric comparisons.
- [ ] Why PGE and NGE have different equality conditions.
- [ ] Why the overall complexity is O(n), despite nested while loops.

### Final Mental Model

**Whenever a problem asks for the sum of ranges of all subarrays:**

1. Split range into maximum minus minimum.
2. Find maximum boundaries using PGE and NGE.
3. Find minimum boundaries using PSE and NSE.
4. Calculate each element's contribution.
5. Subtract total minimum contribution from total maximum contribution.

**One problem, four monotonic stack patterns, one contribution formula.**

Master this and you've built a strong foundation for advanced Monotonic Stack problems.
