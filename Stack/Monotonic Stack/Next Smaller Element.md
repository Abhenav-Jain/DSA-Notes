# Next Smaller Element (NSE) — Monotonic Stack

**Problem:** Given an array, find the first element smaller than the current element on its right for every index. If no such element exists, return `-1`.

## 1. Example

```text
Input:  [4, 8, 5, 2, 25]
Output: [2, 5, 2, -1, -1]
```

| Element | Next Smaller Element |
|---|---|
| 4 | 2 |
| 8 | 5 |
| 5 | 2 |
| 2 | -1 |
| 25 | -1 |

**Remember:** We need the next smaller element on the RIGHT, not the smallest element on the right.

## 2. Approach — Monotonic Stack

A brute-force approach checks every element to the right, resulting in O(n²) time complexity.

We can optimize this using a **Monotonic Stack**.

**Core intuition:**
- Traverse the array from RIGHT to LEFT.
- Maintain a stack of indices.
- Stack contains potential next smaller elements.
- Remove elements that cannot be the answer.
- The top of the stack becomes the answer.

## 3. Why Traverse Right to Left?

For every element `arr[i]`, we need to find a smaller element on its right.

By traversing from right to left, all elements on the right have already been processed and are available in the stack.

This allows us to efficiently find the next smaller element without repeatedly scanning the array.

## 4. Why Store Indices Instead of Values?

We store indices instead of actual values.

```cpp
arr[st.top()]
```

**Advantages:**
- We can access the corresponding array element.
- Useful for calculating distances between elements.
- Easily extendable to problems involving indices and positions.

## 5. Most Important Part — The While Condition

```cpp
while(!st.empty() && arr[i] <= arr[st.top()]) {
    st.pop();
}
```

**Why do we pop?**

We need an element strictly smaller than `arr[i]`.

Therefore:

- If `arr[st.top()] > arr[i]`, pop it.
- If `arr[st.top()] == arr[i]`, pop it too.
- If `arr[st.top()] < arr[i]`, it is a valid answer.

**Remember:** NSE requires STRICTLY smaller, hence `<=` in the popping condition.

## 6. Algorithm

1. Initialize an empty stack and an answer array filled with `-1`.
2. Traverse from `n-1` to `0`.
3. Pop all elements greater than or equal to the current element.
4. If the stack is not empty, its top gives the NSE.
5. Push the current index.
6. Return the answer array.

## 7. Dry Run

```text
arr = [4, 8, 5, 2, 25]

Traverse from right to left:

i = 4, arr[i] = 25
Stack: [25]
NSE = -1

i = 3, arr[i] = 2
Pop 25 (25 >= 2)
Stack empty
Stack: [2]
NSE = -1

i = 2, arr[i] = 5
Top = 2 (2 < 5)
NSE = 2
Stack: [2, 5]

i = 1, arr[i] = 8
Top = 5 (5 < 8)
NSE = 5
Stack: [2, 5, 8]

i = 0, arr[i] = 4
Pop 8 (8 >= 4)
Pop 5 (5 >= 4)
Top = 2 (2 < 4)
NSE = 2

Final Answer: [2, 5, 2, -1, -1]
```

## 8. C++ Implementation

```cpp
class Solution {
public:
    vector<int> nextSmallerEle(vector<int>& arr) {
        int n = arr.size();

        stack<int> st;
        vector<int> nse(n, -1);

        for(int i = n-1; i >= 0; i--) {

            while(!st.empty() && arr[i] <= arr[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                nse[i] = arr[st.top()];
            }

            st.push(i);
        }

        return nse;
    }
};
```

## 9. Python Implementation

```python
class Solution:
    def nextSmallerEle(self, arr):
        n = len(arr)

        st = []
        nse = [-1] * n

        for i in range(n - 1, -1, -1):

            while st and arr[i] <= arr[st[-1]]:
                st.pop()

            if st:
                nse[i] = arr[st[-1]]

            st.append(i)

        return nse
```

### C++ vs Python — Quick Mapping

| C++ | Python |
|---|---|
| `stack<int> st` | `st = []` |
| `st.empty()` | `not st` |
| `st.top()` | `st[-1]` |
| `st.pop()` | `st.pop()` |
| `st.push(i)` | `st.append(i)` |
| `vector<int>(n, -1)` | `[-1] * n` |

**Python-specific points:**
- `range(n-1, -1, -1)` traverses right to left.
- `st[-1]` accesses the top of the stack.
- `append()` pushes an element.
- `pop()` removes the top element.

## 10. Complexity Analysis

| Complexity | Reason |
|---|---|
| Time: O(n) | Every index is pushed once and popped at most once. |
| Auxiliary Space: O(n) | Stack can store up to n indices. |
| Output Space: O(n) | Answer array stores n elements. |

**Important:** Although there is a nested `while` loop, overall time complexity is O(n), NOT O(n²).

This is because every element is pushed and popped at most once.

## 11. Important Edge Cases

**Case 1: Duplicate elements**

```text
Input:  [5, 5, 3]
Output: [3, 3, -1]
```

Equal elements are not considered smaller. Hence, we use `<=` while popping.

**Case 2: Strictly increasing array**

```text
Input:  [1, 2, 3, 4]
Output: [-1, -1, -1, -1]
```

No smaller element exists on the right.

**Case 3: Strictly decreasing array**

```text
Input:  [4, 3, 2, 1]
Output: [3, 2, 1, -1]
```

The immediate next element is always smaller.

**Case 4: Single element**

```text
Input:  [10]
Output: [-1]
```

## 12. Revision Cheat Sheet

| Question | Remember |
|---|---|
| What are we finding? | Next strictly smaller element on right |
| Traversal? | Right to Left |
| Data structure? | Monotonic Stack |
| Stack stores? | Indices |
| Pop condition? | `arr[i] <= arr[st.top()]` |
| Answer? | `arr[st.top()]` |
| Empty stack? | `-1` |
| Time Complexity? | O(n) |
| Auxiliary Space? | O(n) |

## 13. Pattern Recognition — Related Problems

Once you understand NSE, you can solve several variations using the same Monotonic Stack pattern:

1. Next Greater Element (NGE)
2. Previous Smaller Element (PSE)
3. Previous Greater Element (PGE)
4. Stock Span Problem
5. Largest Rectangle in Histogram
6. Maximal Rectangle
7. Sum of Subarray Minimums

### Golden Rules

| Problem | Pop Condition |
|---|---|
| Next Smaller (strictly) | `arr[i] <= arr[st.top()]` |
| Next Greater (strictly) | `arr[i] >= arr[st.top()]` |

**Final takeaway:** Monotonic Stack works by eliminating elements that can never be the answer for the current element. Each element enters and leaves the stack at most once, giving us O(n) time complexity.
