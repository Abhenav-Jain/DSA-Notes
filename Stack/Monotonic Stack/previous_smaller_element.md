# Previous Smaller Element (PSE) — Monotonic Stack

**Problem:** Given an array, find the first element smaller than the current element on its LEFT for every index. If no such element exists, return `-1`.

## 1. Example

```text
Input:  [4, 8, 5, 2, 25]
Output: [-1, 4, 4, -1, 2]
```

| Element | Previous Smaller Element |
|---|---|
| 4 | -1 |
| 8 | 4 |
| 5 | 4 |
| 2 | -1 |
| 25 | 2 |

**Remember:** We need the nearest smaller element on the LEFT, not the smallest element on the left.

## 2. Approach — Monotonic Stack

We use a stack to efficiently find the previous smaller element.

**Core intuition:**
- Traverse the array from LEFT to RIGHT.
- Maintain a stack of indices.
- Stack contains potential previous smaller elements.
- Remove elements that cannot be the answer.
- The top of the stack becomes the answer.

## 3. Why Traverse Left to Right?

For every element `arr[i]`, we need to find a smaller element on its left.

By traversing from left to right, all elements on the left have already been processed and are available in the stack.

## 4. Why Store Indices?

We store indices instead of actual values.

```cpp
arr[st.top()]
```

This allows us to access the corresponding array element and makes the technique reusable for distance-based problems.

## 5. Most Important Part — The While Condition

```cpp
while(!st.empty() && arr[i] <= arr[st.top()]) {
    st.pop();
}
```

**Why pop?**

We need an element strictly smaller than `arr[i]`.

- If stack top is greater than current element → pop.
- If stack top is equal to current element → pop.
- If stack top is smaller → valid answer.

**Remember:** Strictly smaller means equal elements must also be removed. Hence, `<=`.

## 6. Algorithm

1. Initialize an empty stack and an answer array filled with `-1`.
2. Traverse from `0` to `n-1`.
3. Pop all elements greater than or equal to the current element.
4. If the stack is not empty, its top gives the PSE.
5. Push the current index.
6. Return the answer array.

## 7. Dry Run

```text
arr = [4, 8, 5, 2, 25]

Traverse from left to right:

i = 0, arr[i] = 4
Stack empty
PSE = -1
Stack: [4]

i = 1, arr[i] = 8
Top = 4 (4 < 8)
PSE = 4
Stack: [4, 8]

i = 2, arr[i] = 5
Pop 8 (8 >= 5)
Top = 4 (4 < 5)
PSE = 4
Stack: [4, 5]

i = 3, arr[i] = 2
Pop 5 (5 >= 2)
Pop 4 (4 >= 2)
Stack empty
PSE = -1
Stack: [2]

i = 4, arr[i] = 25
Top = 2 (2 < 25)
PSE = 2
Stack: [2, 25]

Final Answer: [-1, 4, 4, -1, 2]
```

## 8. C++ Implementation

```cpp
class Solution {
public:
    vector<int> prevSmaller(vector<int>& arr) {
        int n = arr.size();

        stack<int> st;
        vector<int> pse(n, -1);

        for(int i = 0; i < n; i++) {

            while(!st.empty() && arr[i] <= arr[st.top()]) {
                st.pop();
            }

            if(!st.empty()) {
                pse[i] = arr[st.top()];
            }

            st.push(i);
        }

        return pse;
    }
};
```

## 9. Python Implementation

```python
class Solution:
    def prevSmaller(self, arr):
        n = len(arr)

        st = []
        pse = [-1] * n

        for i in range(n):

            while st and arr[i] <= arr[st[-1]]:
                st.pop()

            if st:
                pse[i] = arr[st[-1]]

            st.append(i)

        return pse
```

### C++ vs Python Quick Mapping

| C++ | Python |
|---|---|
| `stack<int> st` | `st = []` |
| `st.empty()` | `not st` |
| `st.top()` | `st[-1]` |
| `st.pop()` | `st.pop()` |
| `st.push(i)` | `st.append(i)` |
| `vector<int>(n, -1)` | `[-1] * n` |

## 10. Complexity Analysis

| Complexity | Reason |
|---|---|
| Time: O(n) | Each index is pushed once and popped at most once. |
| Auxiliary Space: O(n) | Stack can store up to n indices. |
| Output Space: O(n) | Answer array stores n elements. |

Even though we have a nested `while` loop, overall time complexity is O(n) due to amortized analysis.

## 11. Important Edge Cases

**Duplicate elements:**

```text
Input:  [5, 5, 3]
Output: [-1, -1, -1]
```

Equal elements are not smaller.

**Strictly increasing:**

```text
Input:  [1, 2, 3, 4]
Output: [-1, 1, 2, 3]
```

**Strictly decreasing:**

```text
Input:  [4, 3, 2, 1]
Output: [-1, -1, -1, -1]
```

**Single element:**

```text
Input:  [10]
Output: [-1]
```

## 12. Revision Cheat Sheet

| Question | Remember |
|---|---|
| What are we finding? | Previous strictly smaller element |
| Direction? | Left |
| Traversal? | Left to Right |
| Data structure? | Monotonic Stack |
| Stack stores? | Indices |
| Pop condition? | `arr[i] <= arr[st.top()]` |
| Answer? | `arr[st.top()]` |
| Empty stack? | `-1` |
| Time Complexity? | O(n) |
| Auxiliary Space? | O(n) |

## 13. NSE vs PSE — Important Comparison

| Property | NSE | PSE |
|---|---|---|
| Full Form | Next Smaller Element | Previous Smaller Element |
| Direction | Right | Left |
| Traversal | Right to Left | Left to Right |
| Stack | Monotonic | Monotonic |
| Pop Condition | `arr[i] <= arr[st.top()]` | `arr[i] <= arr[st.top()]` |
| Answer | Stack top | Stack top |
| Complexity | O(n) | O(n) |

**Golden Rule:** For both Next Smaller and Previous Smaller, pop elements greater than or equal to the current element. Only the traversal direction changes.

### Related Problems

1. Next Greater Element
2. Previous Greater Element
3. Stock Span Problem
4. Largest Rectangle in Histogram
5. Maximal Rectangle
6. Sum of Subarray Minimums

