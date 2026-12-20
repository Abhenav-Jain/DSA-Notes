# 435. Non-overlapping Intervals — Greedy

## 1. Problem Understanding

We are given an array of intervals:

`intervals[i] = [start, end]`

We need to find the **minimum number of intervals to remove** so that the remaining intervals do not overlap.

**Important:** Two intervals like `[1,2]` and `[2,3]` do not overlap because the second interval starts exactly when the first one ends.

---

## 2. Core Intuition — Greedy Approach

Imagine we have two overlapping intervals:

- A = `[1, 5]`
- B = `[2, 3]`

We must remove one of them.

Which one should we remove?

Clearly, we should remove A because it ends later.

Why?

Because B finishes earlier, leaving more available space for upcoming intervals.

**Greedy Rule:**

Whenever two intervals overlap, remove the interval with the larger ending point.

This helps us retain as many intervals as possible, which automatically minimizes removals.

### The Key Observation

We don't need to explicitly remove intervals.

Instead, we maintain the ending point of the last retained interval.

- If the next interval does not overlap, retain it.
- If it overlaps, increment the removal count and retain whichever interval ends earlier.

---

## 3. Algorithm

1. Sort intervals lexicographically using their starting and ending points.
2. Initialize `end` with the ending point of the first interval.
3. Traverse the remaining intervals.
4. For every current interval:
   - If `curr_start < end`:
     - An overlap exists.
     - Increment `total`.
     - Update `end = min(end, curr_end)`.
   - Otherwise:
     - No overlap exists.
     - Retain the current interval.
     - Update `end = curr_end`.
5. Return `total`.

### Why does `min(end, curr_end)` matter?

Suppose:

- Previous retained interval = `[1, 6]`
- Current interval = `[2, 4]`

Both overlap.

We remove `[1, 6]` and retain `[2, 4]` because it ends earlier.

Therefore:

`end = min(6, 4) = 4`

This preserves maximum room for future intervals.

---

## 4. C++ Implementation

```cpp
class Solution {
public:
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        int n = intervals.size();

        if(n == 0) return 0;

        int total = 0;

        sort(intervals.begin(), intervals.end());

        int end = intervals[0][1];

        for(int i = 1; i < n; i++) {
            int curr_start = intervals[i][0];
            int curr_end = intervals[i][1];

            if(curr_start < end) {
                // Overlap: remove the interval ending later
                total++;

                // Retain the interval with the smaller ending point
                end = min(end, curr_end);
            }
            else {
                // No overlap: retain current interval
                end = curr_end;
            }
        }

        return total;
    }
};
```

---

## 5. Python Implementation

```python
class Solution:
    def eraseOverlapIntervals(self, intervals: list[list[int]]) -> int:

        n = len(intervals)

        if n == 0:
            return 0

        total = 0

        intervals.sort()

        end = intervals[0][1]

        for i in range(1, n):

            curr_start = intervals[i][0]
            curr_end = intervals[i][1]

            if curr_start < end:
                # Overlap: remove one interval
                total += 1

                # Keep the interval ending earlier
                end = min(end, curr_end)

            else:
                # No overlap: retain current interval
                end = curr_end

        return total
```

---

## 6. Dry Run

**Input:**

```python
intervals = [[1,2], [2,3], [3,4], [1,3]]
```

After sorting:

```python
[[1,2], [1,3], [2,3], [3,4]]
```

Initially:

`end = 2`, `total = 0`

| Current Interval | Condition | Decision | end | total |
|---|---|---|---:|---:|
| `[1,3]` | `1 < 2` | Overlap; retain `[1,2]` | 2 | 1 |
| `[2,3]` | `2 < 2` is false | Retain current | 3 | 1 |
| `[3,4]` | `3 < 3` is false | Retain current | 4 | 1 |

**Final Answer = 1**

We remove only one interval.

---

## 7. Important Edge Cases

| Input | Expected Output | Reason |
|---|---:|---|
| `[[1,2],[2,3]]` | 0 | Touching boundaries are allowed |
| `[[1,2],[1,2],[1,2]]` | 2 | Only one identical interval can remain |
| `[[1,100],[11,22],[1,11],[2,12]]` | 2 | Retain intervals with earlier ending points |
| `[[1,5],[2,4],[3,6]]` | 1 | Retain `[2,4]` and `[3,6]` |
| `[[1,2],[3,4],[5,6]]` | 0 | No overlaps |
| `[]` | 0 | No intervals to remove |

---

## 8. Why Is This Greedy Strategy Optimal?

Consider two overlapping intervals:

`A = [a_start, a_end]`

`B = [b_start, b_end]`

Suppose:

`a_end > b_end`

If we retain A instead of B, we occupy the timeline for longer.

Retaining B cannot reduce the number of future intervals we can accommodate because B finishes earlier.

Therefore, whenever there is an overlap, choosing the interval with the smaller ending point is always at least as good as choosing the one with the larger ending point.

Repeatedly applying this choice produces an optimal solution.

**This is the classic interval scheduling greedy principle.**

---

## 9. Complexity Analysis

Let `n` be the number of intervals.

| Operation | Complexity |
|---|---|
| Sorting | `O(n log n)` |
| Traversal | `O(n)` |
| Total Time | **`O(n log n)`** |
| Auxiliary Space | `O(log n)` typically for sorting in C++ |

Python's sorting is in-place at the list level, with additional implementation-dependent temporary memory.

---

## 10. Interview Takeaways

- Recognize interval overlap using `curr_start < end`.
- Equal boundaries are allowed: `[1,2]` and `[2,3]` do not overlap.
- When intervals overlap, keep the one with the smaller ending point.
- Sorting by starting point + maintaining the minimum ending point is a valid greedy implementation.
- We minimize removals by maximizing the number of retained non-overlapping intervals.

### Pattern Recognition

Whenever a problem asks you to:
- Remove minimum intervals to eliminate overlaps.
- Retain maximum non-overlapping intervals.
- Schedule as many activities as possible.

Think:

**Greedy + Sorting + Earliest Finishing Time**

### One-Line Revision

**On overlap, discard the interval that ends later; always preserve the earliest possible ending point to maximize future choices.**
