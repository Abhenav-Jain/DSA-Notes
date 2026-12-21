# LC 1288 — Remove Covered Intervals

## 1. Problem Understanding

Given an array of intervals, remove every interval that is completely covered by another interval.

An interval `[a, b]` is covered by `[c, d]` if:

\[
c \leq a \quad \text{and} \quad b \leq d
\]

In simple words, the covering interval must start before (or at) the current interval and end after (or at) it.

**Goal:** Return the number of intervals remaining after removing all covered intervals.

Example:

```text
Input:
[[1,4], [3,6], [2,8]]

Output:
2
```

`[1,4]` is covered by `[2,8]`? No, because `[2,8]` starts after `1`.

`[3,6]` is covered by `[2,8]`.

Therefore, remove `[3,6]`. Two intervals remain.

---

## 2. Core Greedy Intuition

The main challenge is identifying whether an interval is covered efficiently.

Instead of comparing every interval with every other interval (O(n²)), we can use **sorting + greedy scanning**.

### Step 1: Sort the intervals intelligently

Sort using two conditions:

1. Start point in ascending order.
2. If start points are equal, end point in descending order.

Example:

```text
Before sorting:
[[1,4], [2,8], [1,3], [3,6]]

After sorting:
[[1,4], [1,3], [2,8], [3,6]]
```

Why descending order for equal starts?

Consider:

```text
[1,5]
[1,3]
```

`[1,5]` covers `[1,3]`.

If we sort the ending points in descending order, the larger interval comes first. Therefore, we can identify the covered interval immediately.

**This sorting strategy is the heart of the problem.**

### Step 2: Maintain the maximum ending point

After sorting, start points are already in ascending order.

Maintain:

```text
max_end = ending point of the largest interval encountered so far
```

For every new interval:

- If `curr_end <= max_end`, it is covered by an earlier interval.
- If `curr_end > max_end`, it is not covered. Count it and update `max_end`.

Why is checking only the ending point sufficient?

Because after sorting:

\[
curr\_start \geq previous\_start
\]

So the starting-point condition for coverage is automatically satisfied.

Therefore, only the ending point needs to be checked.

---

## 3. Dry Run — Step by Step

Consider:

```text
intervals = [[1,4], [3,6], [2,8], [2,5]]
```

After sorting:

```text
[[1,4], [2,8], [2,5], [3,6]]
```

| Current interval | max_end | Decision |
|---|---:|---|
| [1,4] | 4 | Keep — first interval |
| [2,8] | 4 | Keep — 8 > 4, update max_end = 8 |
| [2,5] | 8 | Remove — 5 <= 8 |
| [3,6] | 8 | Remove — 6 <= 8 |

Final:

```text
Remaining intervals = 2
Removed intervals = 2
```

Notice that `[2,8]` covers both `[2,5]` and `[3,6]`.

---

## 4. C++ Implementation

```cpp
class Solution {
public:
    int removeCoveredIntervals(vector<vector<int>>& intervals) {
        int n = intervals.size();

        if(n == 0) return 0;

        // Start ascending, end descending
        auto cmp = [](const vector<int>& a, const vector<int>& b) {
            if(a[0] == b[0]) {
                return a[1] > b[1];
            }
            return a[0] < b[0];
        };

        sort(intervals.begin(), intervals.end(), cmp);

        int start = intervals[0][0];
        int end = intervals[0][1];

        int cnt = 0;

        for(int i = 1; i < n; i++) {

            if(intervals[i][0] >= start &&
               intervals[i][1] <= end) {

                // Current interval is covered
                cnt++;
            }
            else {
                // Current interval is not covered
                start = intervals[i][0];
                end = intervals[i][1];
            }
        }

        return n - cnt;
    }
};
```

### Cleaner C++ Implementation

The `start` variable is unnecessary because sorting guarantees that current starts are non-decreasing.

We only need to track the maximum ending point.

```cpp
class Solution {
public:
    int removeCoveredIntervals(vector<vector<int>>& intervals) {
        int n = intervals.size();

        if(n == 0) return 0;

        sort(intervals.begin(), intervals.end(),
            [](const vector<int>& a, const vector<int>& b) {
                if(a[0] == b[0])
                    return a[1] > b[1];

                return a[0] < b[0];
            });

        int max_end = intervals[0][1];
        int remaining = 1;

        for(int i = 1; i < n; i++) {

            if(intervals[i][1] > max_end) {
                remaining++;
                max_end = intervals[i][1];
            }
        }

        return remaining;
    }
};
```

---

## 5. Python Implementation

### Your Implementation

```python
class Solution:
    def removeCoveredIntervals(self, intervals: list[list[int]]) -> int:
        n = len(intervals)

        intervals.sort(key=lambda x: (x[0], -x[1]))

        start = intervals[0][0]
        end = intervals[0][1]

        cnt = 0

        for i in range(1, n):

            if intervals[i][0] >= start and intervals[i][1] <= end:
                cnt += 1

            else:
                start = intervals[i][0]
                end = intervals[i][1]

        return n - cnt
```

### Cleaner Python Implementation

```python
class Solution:
    def removeCoveredIntervals(self, intervals: list[list[int]]) -> int:

        if not intervals:
            return 0

        # Start ascending, end descending
        intervals.sort(key=lambda x: (x[0], -x[1]))

        max_end = intervals[0][1]
        remaining = 1

        for i in range(1, len(intervals)):

            curr_end = intervals[i][1]

            if curr_end > max_end:
                remaining += 1
                max_end = curr_end

        return remaining
```

### Understanding Python Sorting

```python
intervals.sort(key=lambda x: (x[0], -x[1]))
```

Python sorts tuples lexicographically.

For each interval `[start, end]`, the sorting key is:

```python
(start, -end)
```

Example:

```python
[[1,3], [1,5], [2,8], [2,4]]
```

Sorting keys:

```text
[1,3] -> (1,-3)
[1,5] -> (1,-5)
[2,8] -> (2,-8)
[2,4] -> (2,-4)
```

Sorted result:

```text
[[1,5], [1,3], [2,8], [2,4]]
```

The negative sign makes larger ending points appear first when starting points are equal.

---

## 6. Correctness Proof — Why Does Greedy Work?

We need to establish why checking only `max_end` is sufficient.

**Observation 1: Starting points are sorted.**

For every current interval:

\[
curr\_start \geq previous\_start
\]

**Observation 2: Maximum ending point represents the strongest possible covering candidate.**

Suppose the maximum ending point among previously processed intervals is `max_end`.

If:

\[
curr\_end \leq max\_end
\]

Then an earlier interval exists with:

- Starting point less than or equal to the current starting point.
- Ending point greater than or equal to the current ending point.

Therefore, the current interval is covered.

**Observation 3: If current ending point is greater than max_end, it cannot be covered by any previously processed interval.**

\[
curr\_end > max\_end
\]

Since `max_end` is the largest ending point seen so far, no earlier interval can contain the current interval.

Thus, it must be counted.

By induction, the algorithm correctly counts every interval that is not covered by an earlier interval.

The sorting order also handles equal starting points correctly because the larger interval is processed first.

Hence, the greedy algorithm is correct.

---

## 7. Edge Cases

| Input | Expected output | Reason |
|---|---:|---|
| `[[1,4], [2,3]]` | 1 | Second is covered |
| `[[1,3], [1,5]]` | 1 | Same start, larger end covers smaller |
| `[[1,5], [2,5]]` | 1 | Same end, first covers second |
| `[[1,2], [3,4]]` | 2 | No overlap |
| `[[1,10], [2,3], [4,5]]` | 1 | First covers both |
| `[[1,4], [2,8]]` | 2 | Neither covers the other |
| `[]` | 0 | Empty input (defensive handling) |

Important: Overlapping intervals are NOT necessarily covered intervals.

For example:

```text
[1,5] and [3,8]
```

They overlap, but neither completely contains the other.

Both must remain.

---

## 8. Common Mistakes

1. **Sorting both start and end in ascending order.**

   Wrong tie-breaking can cause a smaller interval with the same start to appear before its covering interval.

2. **Using only overlap conditions.**

   Overlap does not imply complete coverage.

3. **Updating max_end even when an interval is covered.**

   A covered interval cannot increase the maximum ending point, so updating it is unnecessary.

4. **Forgetting equal endpoints.**

   Coverage uses inclusive comparisons. If `curr_end == max_end`, the current interval is covered.

5. **Using O(n²) nested comparisons unnecessarily.**

   Sorting reduces the overall complexity to O(n log n).

---

## 9. Complexity Analysis

Let `n` be the number of intervals.

| Operation | Complexity |
|---|---|
| Sorting | O(n log n) |
| Greedy traversal | O(n) |
| Auxiliary variables | O(1) |

**Overall Time Complexity:**

\[
\boxed{O(n\log n)}
\]

**Auxiliary Space Complexity:**

\[
\boxed{O(\log n)\text{ typical for sorting stack}}
\]

The greedy scan itself uses O(1) extra space. Sorting may use implementation-dependent auxiliary memory.

---

## 10. Pattern Recognition — When Should You Think of This Approach?

Whenever an interval problem asks you to:

- Find completely covered intervals.
- Remove redundant intervals.
- Count intervals that are not contained in others.
- Identify intervals that extend the current boundary.

Think:

**Sort + Greedy + Track Maximum Ending Point**

The crucial question is:

> After sorting, can one dimension be automatically satisfied, leaving only the other dimension to track?

In this problem, sorting handles the starting points, and greedy tracking handles the ending points.

---

## 11. Connection With Other Interval Problems

| Problem | Greedy strategy |
|---|---|
| LC 435 — Non-overlapping Intervals | Sort and maintain the smallest possible ending boundary |
| LC 452 — Minimum Number of Arrows | Maintain the intersection of overlapping intervals |
| LC 1288 — Remove Covered Intervals | Sort and maintain maximum ending point |

All three belong to the interval greedy family, but their objectives and boundary conditions are different.

---

## Final Revision Cheat Sheet

```text
LC 1288 — Remove Covered Intervals

1. Sort by:
   start ascending
   end descending (when starts are equal)

2. Initialize:
   max_end = first interval's end
   remaining = 1

3. Traverse remaining intervals:

   if curr_end <= max_end:
       interval is covered
       skip it

   else:
       remaining += 1
       max_end = curr_end

4. Return remaining.

Time: O(n log n)
Scan: O(n)
Greedy Space: O(1)
```

**One-line intuition:**

After sorting by start ascending and end descending, every interval whose ending point does not exceed the maximum ending point seen so far is covered by an earlier interval.
