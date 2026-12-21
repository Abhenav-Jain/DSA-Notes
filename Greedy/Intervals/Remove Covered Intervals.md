# LeetCode 1288 — Remove Covered Intervals

**Pattern:** Sorting + Greedy  
**Difficulty:** Medium

---

## 1. Problem Understanding

Given an array of intervals, remove all intervals that are completely covered by another interval.

An interval `[a, b]` is covered by `[c, d]` when:

**c <= a AND b <= d**

In simple words, the covering interval must start before (or at) the current interval and end after (or at) it.

**Goal:** Return the number of intervals remaining after removing all covered intervals.

### Example

```text
Input:
[[1,4], [3,6], [2,8]]

Output:
2
```

`[3,6]` is covered by `[2,8]`, so we remove it.

The remaining intervals are `[1,4]` and `[2,8]`.

---

## 2. Core Greedy Intuition

The brute-force approach would compare every interval with every other interval, taking O(n²) time.

We can optimize this using **Sorting + Greedy**.

### Step 1: Sort the intervals

Use two sorting conditions:

1. Start point in ascending order.
2. If start points are equal, end point in descending order.

Example:

```text
Before sorting:
[[1,4], [2,8], [1,3], [3,6]]

After sorting:
[[1,4], [1,3], [2,8], [3,6]]
```

**Why descending order for equal starting points?**

Consider:

```text
[1,5]
[1,3]
```

`[1,5]` completely covers `[1,3]`.

By placing the larger interval first, we can identify the smaller interval as covered immediately.

This tie-breaking rule is the most important part of the sorting strategy.

### Step 2: Maintain the maximum ending point

After sorting, starting points are already in ascending order.

Maintain one variable:

`max_end` = Maximum ending point encountered so far.

For every new interval:

- If `curr_end <= max_end`, the current interval is covered.
- If `curr_end > max_end`, it is not covered. Count it and update `max_end`.

**Why is checking only the ending point sufficient?**

Because sorting guarantees:

`curr_start >= previous_start`

Therefore, the starting-point condition for coverage is automatically satisfied.

We only need to check the ending point!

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
| [2,8] | 4 | Keep — update max_end to 8 |
| [2,5] | 8 | Remove — 5 <= 8 |
| [3,6] | 8 | Remove — 6 <= 8 |

**Final Result:**

```text
Remaining intervals = 2
Removed intervals = 2
```

Notice that `[2,8]` covers both `[2,5]` and `[3,6]`.

---

## 4. C++ Implementation

### Your Implementation

```cpp
class Solution {
public:
    int removeCoveredIntervals(vector<vector<int>>& intervals) {
        int n = intervals.size();

        if(n == 0) return 0;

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
                cnt++;
            }
            else {
                start = intervals[i][0];
                end = intervals[i][1];
            }
        }

        return n - cnt;
    }
};
```

### Optimized and Cleaner C++ Implementation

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

**Optimization:** We don't need to maintain `start`. Sorting already guarantees that current starting points are greater than or equal to previous starting points.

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

### Optimized and Cleaner Python Implementation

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

For every interval `[start, end]`, the sorting key is:

`(start, -end)`

Example:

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

The negative sign ensures that larger ending points appear first when starting points are equal.

---

## 6. Correctness Proof — Why Does Greedy Work?

We need to establish why checking only `max_end` is sufficient.

**Observation 1: Starting points are sorted.**

For every current interval, its starting point is greater than or equal to the starting point of every previously processed interval.

**Observation 2: max_end stores the largest ending point encountered so far.**

If:

`curr_end <= max_end`

Then an earlier interval exists whose:

- Starting point is less than or equal to the current starting point.
- Ending point is greater than or equal to the current ending point.

Therefore, the current interval is completely covered.

**Observation 3: If curr_end > max_end, the current interval cannot be covered by any earlier interval.**

Because `max_end` is already the largest ending point among all previously processed intervals, no earlier interval can contain the current interval.

Hence, we must count it and update `max_end`.

The sorting order also handles equal starting points correctly because the larger interval appears first.

Therefore, the greedy algorithm correctly counts all intervals that are not covered.

---

## 7. Important Edge Cases

| Input | Output | Explanation |
|---|---:|---|
| `[[1,4], [2,3]]` | 1 | Second interval is covered |
| `[[1,3], [1,5]]` | 1 | Same start, larger end covers smaller |
| `[[1,5], [2,5]]` | 1 | First interval covers second |
| `[[1,2], [3,4]]` | 2 | No coverage |
| `[[1,10], [2,3], [4,5]]` | 1 | First interval covers both |
| `[[1,4], [2,8]]` | 2 | Neither interval covers the other |
| `[]` | 0 | Empty input |

**Important:** Overlapping intervals are NOT necessarily covered intervals.

Example:

```text
[1,5] and [3,8]
```

They overlap, but neither completely contains the other.

Both intervals must remain.

---

## 8. Common Mistakes

1. **Sorting both start and end in ascending order.**

   This can place a smaller interval before its covering interval when starts are equal.

2. **Confusing overlap with coverage.**

   Two intervals can overlap without one completely containing the other.

3. **Ignoring equal endpoints.**

   Coverage includes equal boundaries. If `curr_end == max_end`, the current interval is covered.

4. **Maintaining unnecessary variables.**

   After sorting, tracking `start` is redundant. `max_end` alone is sufficient.

5. **Using O(n²) nested comparisons.**

   Sorting followed by one greedy traversal achieves O(n log n).

---

## 9. Complexity Analysis

Let `n` be the number of intervals.

| Operation | Complexity |
|---|---|
| Sorting | O(n log n) |
| Greedy traversal | O(n) |
| Greedy auxiliary space | O(1) |

**Overall Time Complexity: O(n log n)**

**Auxiliary Space Complexity: O(1) for the scan**, excluding sorting's implementation-dependent internal memory.

---

## 10. Pattern Recognition

Whenever an interval problem asks you to:

- Find completely covered intervals.
- Remove redundant intervals.
- Count intervals that are not contained in others.
- Identify intervals that extend the current boundary.

Think:

**SORT + GREEDY + MAXIMUM ENDING POINT**

The key question is:

Can sorting make one dimension automatically satisfied, leaving only the other dimension to track?

In LC 1288, sorting handles starting points, and greedy tracking handles ending points.

---

## 11. Connection With Other Interval Problems

| Problem | Greedy Strategy |
|---|---|
| LC 435 — Non-overlapping Intervals | Maintain the smallest possible ending boundary |
| LC 452 — Minimum Number of Arrows | Maintain the intersection of overlapping intervals |
| LC 1288 — Remove Covered Intervals | Track the maximum ending point |

All three belong to the Interval Greedy family, but their objectives and boundary conditions are different.

---

## Final Revision Cheat Sheet

```text
LC 1288 — Remove Covered Intervals

1. Sort:
   Start ascending
   End descending (when starts are equal)

2. Initialize:
   max_end = first interval's end
   remaining = 1

3. Traverse:

   if curr_end <= max_end:
       Interval is covered.
       Skip it.

   else:
       remaining += 1
       max_end = curr_end

4. Return remaining.

Time Complexity: O(n log n)
Greedy Scan: O(n)
Greedy Space: O(1)
```

**ONE-LINE INTUITION:**

After sorting by start ascending and end descending, every interval whose ending point does not exceed the maximum ending point seen so far is covered by an earlier interval.
