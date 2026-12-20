# 452. Minimum Number of Arrows to Burst Balloons
## Greedy + Sorting + Interval Intersection

---

## 1. Problem Understanding

We are given `n` balloons represented by horizontal intervals:

`points[i] = [x_start, x_end]`

An arrow is shot vertically from some x-coordinate.

An arrow bursts every balloon whose interval contains that coordinate.

Our task is to find the **minimum number of arrows required to burst all balloons**.

### Example

```text
points = [[10,16], [2,8], [1,6], [7,12]]
```

One arrow at x = 6 bursts:
- `[2,8]`
- `[1,6]`

Another arrow at x = 12 bursts:
- `[10,16]`
- `[7,12]`

Answer = **2**

### Important Observation

An arrow can burst multiple balloons if their intervals have a common point.

Therefore, instead of thinking about individual balloons, think about **groups of overlapping intervals and their common intersection**.

---

## 2. Core Greedy Intuition

Imagine three balloons:

```text
A = [1,6]
B = [2,8]
C = [4,9]
```

All three overlap at x = 4, 5, or 6.

Therefore, one arrow is sufficient.

Now consider:

```text
A = [1,6]
B = [2,4]
C = [5,9]
```

The common intersection of A and B is `[2,4]`.

C starts at 5, so it cannot be burst by the same arrow.

We need two arrows.

### The Greedy Strategy

1. Sort all intervals.
2. Start with the first interval.
3. Maintain the rightmost coordinate where an arrow can still burst all balloons in the current group.
4. For every next interval:
   - If it starts after the current common intersection ends, we need another arrow.
   - Otherwise, it overlaps the current group, so shrink the common intersection.
5. Return the number of arrows.

**Golden Rule:**

Whenever intervals overlap, update:

`prevEp = min(prevEp, curr_end)`

This preserves the common intersection of all intervals in the current group.

---

## 3. Understanding `prevEp` — The Most Important Concept

Initially:

`prevEp = points[0][1]`

It represents the right boundary of the current feasible intersection.

Suppose:

```text
[1, 10]
[2, 8]
[3, 6]
```

Initially:

`prevEp = 10`

After processing `[2,8]`:

`prevEp = min(10,8) = 8`

After processing `[3,6]`:

`prevEp = min(8,6) = 6`

The common intersection is now:

`[3,6]`

An arrow anywhere in this intersection bursts all three balloons.

We don't need to explicitly store the left boundary because the intervals are processed in sorted starting-point order.

---

## 4. The Critical Condition: Why `points[i][0] > prevEp`?

This is one of the most important details in this problem.

Suppose:

```text
Current intersection = [2,5]
Next interval        = [5,9]
```

Both intervals contain coordinate 5.

Therefore, an arrow at x = 5 bursts both balloons.

They overlap at the boundary!

Hence, we must use:

```cpp
if(points[i][0] > prevEp)
```

NOT:

```cpp
if(points[i][0] >= prevEp)
```

### Remember

| Condition | Meaning |
|---|---|
| `curr_start < prevEp` | Overlap |
| `curr_start == prevEp` | Touching boundary; still overlap |
| `curr_start > prevEp` | No common point; new arrow required |

**This is because balloon intervals are closed intervals.**

---

## 5. C++ Implementation

```cpp
class Solution {
public:
    int findMinArrowShots(vector<vector<int>>& points) {

        int n = points.size();

        if(n == 0) return 0;

        // Sort intervals by starting point
        sort(points.begin(), points.end());

        // Right boundary of the current common intersection
        int prevEp = points[0][1];

        int min_arrows = 1;

        for(int i = 1; i < n; i++) {

            int curr_start = points[i][0];
            int curr_end = points[i][1];

            if(curr_start > prevEp) {

                // No common intersection: need a new arrow
                min_arrows++;

                prevEp = curr_end;
            }
            else {

                // Overlapping intervals: shrink common intersection
                prevEp = min(prevEp, curr_end);
            }
        }

        return min_arrows;
    }
};
```

### Why does this work?

- We shoot one arrow for the first group.
- Every time the common intersection becomes empty, we need one additional arrow.
- Otherwise, the current arrow can burst the new balloon too.

---

## 6. Python Implementation

```python
class Solution:
    def findMinArrowShots(self, points: list[list[int]]) -> int:

        n = len(points)

        if n == 0:
            return 0

        # Sort intervals by starting point
        points.sort()

        # Right boundary of current common intersection
        prevEp = points[0][1]

        arrows = 1

        for i in range(1, n):

            curr_start = points[i][0]
            curr_end = points[i][1]

            if curr_start > prevEp:

                # No common intersection: new arrow required
                arrows += 1

                prevEp = curr_end

            else:

                # Overlapping intervals: shrink intersection
                prevEp = min(prevEp, curr_end)

        return arrows


# Example
sol = Solution()

points = [[10, 16], [2, 8], [1, 6], [7, 12]]

print(sol.findMinArrowShots(points))  # Output: 2
```

---

## 7. Detailed Dry Run

**Input:**

```python
points = [[10,16], [2,8], [1,6], [7,12]]
```

After sorting:

```python
points = [[1,6], [2,8], [7,12], [10,16]]
```

Initially:

```text
prevEp = 6
arrows = 1
```

| Current Interval | Comparison | Decision | prevEp | Arrows |
|---|---|---|---:|---:|
| `[2,8]` | `2 <= 6` | Overlap; shrink intersection | 6 | 1 |
| `[7,12]` | `7 > 6` | New arrow required | 12 | 2 |
| `[10,16]` | `10 <= 12` | Overlap; shrink intersection | 12 | 2 |

Final Answer = **2**

### Visual Understanding

```text
Balloon 1: [1---------6]
Balloon 2:   [2-------------8]
                    ↑
              Arrow at 6

Balloon 3:             [7----------12]
Balloon 4:                [10----------16]
                                  ↑
                            Arrow at 12
```

Two arrows burst all four balloons.

---

## 8. Another Important Dry Run — Boundary Case

Consider:

```python
points = [[1,5], [5,9], [9,12]]
```

Initially:

`prevEp = 5`

| Interval | Condition | Decision | prevEp | Arrows |
|---|---|---|---:|---:|
| `[5,9]` | `5 > 5` is false | Same arrow | 5 | 1 |
| `[9,12]` | `9 > 5` | New arrow | 12 | 2 |

Answer = **2**

Why?

- First and second balloons can both be burst at x = 5.
- Third balloon does not contain x = 5.
- So we need another arrow.

This dry run is particularly useful for remembering why the condition uses `>` instead of `>=`.

---

## 9. Why Is This Greedy Strategy Optimal?

Let's understand the proof.

Suppose we have a group of overlapping balloons whose common intersection is:

`[L, R]`

To burst every balloon in this group with one arrow, the arrow must be placed inside this intersection.

Now consider the next balloon:

`[curr_start, curr_end]`

### Case 1: `curr_start <= R`

The new balloon overlaps the current common intersection.

The new feasible intersection becomes:

`[max(L, curr_start), min(R, curr_end)]`

Since the intervals are sorted by starting point, `curr_start >= L`.

Therefore, we only need to update the right boundary:

`R = min(R, curr_end)`

One arrow is still sufficient.

### Case 2: `curr_start > R`

The new balloon has no common point with the current group.

No single arrow can burst both groups.

Therefore, a new arrow is unavoidable.

By always maintaining the common intersection and starting a new group only when necessary, we use the minimum possible number of arrows.

---

## 10. Connection with LeetCode 435 — Non-overlapping Intervals

These two problems use almost the same greedy mechanism.

| Feature | LC 435: Non-overlapping Intervals | LC 452: Minimum Arrows |
|---|---|---|
| Objective | Minimize removals | Minimize arrows |
| Sorting | Starting point | Starting point |
| State | Last retained ending point | Common intersection's ending point |
| Overlap condition | `curr_start < end` | `curr_start <= prevEp` |
| On overlap | Remove one interval | Continue with same arrow |
| Update | `min(end, curr_end)` | `min(prevEp, curr_end)` |
| On no overlap | Retain current interval | Fire another arrow |

### The Subtle Difference

In LC 435:

`curr_start == end` means NO overlap.

Because `[1,2]` and `[2,3]` can both remain.

In LC 452:

`curr_start == prevEp` means overlap.

Because an arrow at the common endpoint can burst both balloons.

**The problem's interval semantics determine whether equality means overlap.**

---

## 11. Complexity Analysis

Let `n` be the number of balloons.

| Operation | Complexity |
|---|---|
| Sorting | `O(n log n)` |
| Traversal | `O(n)` |
| Total Time | **`O(n log n)`** |
| Auxiliary Space | `O(log n)` typically for C++ sorting |

The traversal uses only a constant number of variables.

Python sorting is in-place at the list level, with implementation-dependent temporary memory.

---

## 12. Important Edge Cases

| Input | Answer | Explanation |
|---|---:|---|
| `[[1,2]]` | 1 | One balloon |
| `[[1,5],[2,6],[3,7]]` | 1 | All share a common point |
| `[[1,2],[3,4],[5,6]]` | 3 | No overlaps |
| `[[1,5],[5,9]]` | 1 | Common endpoint at 5 |
| `[[1,5],[6,9]]` | 2 | No common point |
| `[[1,10],[2,3],[4,5]]` | 2 | One arrow for first two, another for third |
| `[[2,3],[2,3],[2,3]]` | 1 | Identical intervals |
| `[]` | 0 | No balloons |

### Important C++ Overflow Note

LeetCode 452 allows very large coordinate values.

Sorting `vector<vector<int>>` using the default lexicographical comparator is safe.

Using `int` for the endpoints is also safe under the problem constraints. Avoid subtracting endpoints inside a custom comparator because subtraction can overflow.

---

## 13. Pattern Recognition — When Should You Think of This?

Whenever a problem involves:

- Intervals with overlapping regions.
- Finding minimum points that cover all intervals.
- Grouping intervals with a common intersection.
- Choosing the minimum number of resources to cover intervals.

Think:

**Greedy + Sorting + Maintaining Common Intersection**

### Final Revision Cheat Sheet

```text
1. Sort intervals by starting point.

2. Initialize:
   prevEp = first interval's ending point
   arrows = 1

3. Traverse remaining intervals:

   If curr_start > prevEp:
       arrows += 1
       prevEp = curr_end

   Else:
       prevEp = min(prevEp, curr_end)

4. Return arrows.
```

### The One-Line Concept

**Keep shrinking the common intersection of overlapping intervals. Whenever the intersection becomes empty, fire a new arrow.**

---

## 14. Mastery Check — Test Your Understanding

Try answering these without looking at the solution:

1. Why do we use `curr_start > prevEp` instead of `curr_start >= prevEp`?
2. Why do we update `prevEp = min(prevEp, curr_end)`?
3. What exactly does `prevEp` represent?
4. Why is sorting by starting point sufficient?
5. What is the conceptual difference between LC 435 and LC 452?
6. For `[[1,6],[2,4],[4,8],[9,12]]`, what is the answer and why?
7. Can three intervals overlap pairwise but have no common intersection? If yes, can one arrow burst all three?

**If you can answer these seven questions, you have a strong grasp of this greedy pattern.**
