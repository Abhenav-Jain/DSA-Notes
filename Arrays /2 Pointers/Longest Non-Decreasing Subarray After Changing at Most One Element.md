# Longest Non-Decreasing Subarray After Changing at Most One Element

## Pattern: Array Traversal + Segment Processing + One Modification

---

# 1. Problem Understanding

We are given an array `nums`.

We can change **at most one element** to any value.

Our task is to find the maximum possible length of a contiguous non-decreasing subarray.

A subarray is non-decreasing if:

\[
nums[i] \leq nums[i+1]
\]

for every adjacent pair inside that subarray.

### Example

```text
nums = [1, 2, 5, 3, 4, 6]
```

Initially, the array contains two non-decreasing segments:

```text
[1, 2, 5] | [3, 4, 6]
```

We can change `5` to `3`.

```text
[1, 2, 3, 3, 4, 6]
```

Now the entire array is non-decreasing.

**Answer = 6**

The key question is:

How can we find the longest possible segment without trying every possible modification?

---

# 2. Core Intuition — Divide the Array into Natural Segments

Instead of checking every possible subarray, identify the maximal non-decreasing segments.

A maximal non-decreasing segment is a continuous portion of the array that cannot be extended further without violating the non-decreasing property.

Example:

```text
nums = [1, 3, 5, 2, 4, 6, 1, 2]
```

Segments:

```text
Segment 1: [1, 3, 5]
Segment 2: [2, 4, 6]
Segment 3: [1, 2]
```

Their lengths:

```text
prevLen = 3
len     = 3
nextLen = 2
```

We process one segment at a time.

For every segment, we explore two important possibilities:

1. Extend the current segment by modifying one element.
2. Merge the previous and current segments by modifying their boundary element.

These two observations form the entire solution.

---

# 3. Possibility 1 — Extend the Current Segment by One

Suppose we have:

```text
[1, 2, 3, 0, 0]
```

The current non-decreasing segment is:

```text
[1, 2, 3]
```

Its length is 3.

We can modify the next element from `0` to `3`:

```text
[1, 2, 3, 3, 0]
```

Now the non-decreasing subarray has length 4.

Therefore:

\[
answer = \max(answer, len+1)
\]

But the maximum subarray length cannot exceed the array length.

Hence:

\[
candidate = \min(len+1,n)
\]

### Code

```cpp
result = max(result, min(len + 1, n));
```

### Important Insight

We can always extend a non-decreasing segment by at least one adjacent element when one modification is available.

- If the segment is followed by an element, modify that next element.
- Otherwise, if a previous element exists, modify that previous element.

For a single-element segment, the same principle applies.

This gives us a baseline candidate for every segment.

---

# 4. Possibility 2 — Merge Two Adjacent Segments

This is the most important and intellectually interesting part of the solution.

Consider:

```text
nums = [1, 2, 5, 3, 4, 6]
```

Natural segmentation:

```text
Previous Segment       Current Segment

[1, 2, 5] | [3, 4, 6]
```

The problem is at the boundary:

```text
5 > 3
```

Therefore, the two segments cannot currently merge.

But we are allowed to modify one element!

Can we repair the boundary?

Yes. There are two possibilities.

## Case A — Modify the Last Element of the Previous Segment

Original:

```text
[1, 2, 5] | [3, 4, 6]
       ↑     ↑
```

We can change `5` to `3`:

```text
[1, 2, 3, 3, 4, 6]
```

Now both segments merge.

But when is this modification possible?

The modified element must satisfy:

\[
nums[i-2] \leq x \leq nums[i]
\]

Here:

- `nums[i-2]` is the element before the modified element.
- `nums[i]` is the first element of the current segment.
- `x` is the replacement value.

A valid replacement exists if and only if:

\[
nums[i-2] \leq nums[i]
\]

Therefore:

```cpp
bool changeLeft = nums[i] >= nums[i-2];
```

**Interpretation:** We can modify the previous segment's last element to bridge the two segments if the element before it does not exceed the current segment's first element.

## Case B — Modify the First Element of the Current Segment

Consider:

```text
[1, 2, 5] | [3, 4, 6]
             ↑
```

Instead of modifying `5`, we can modify `3` to `5`:

```text
[1, 2, 5, 5, 4, 6]
```

However, notice that this example would still break at `5 > 4`. So choosing a replacement of 5 is not valid for the entire current segment.

For the current segment to remain non-decreasing, the modified first element must not exceed its second element.

We need a value satisfying:

\[
nums[i-1] \leq x \leq nums[i+1]
\]

A valid replacement exists if and only if:

\[
nums[i-1] \leq nums[i+1]
\]

Therefore:

```cpp
bool changeCurr = i + 1 < n && nums[i+1] >= nums[i-1];
```

For example:

```text
[1, 2, 5] | [3, 6, 7]
```

Modify `3` to `5`:

```text
[1, 2, 5, 5, 6, 7]
```

Now both segments merge.

---

# 5. The Final Merging Condition

We can merge the previous and current segments if either modification is possible.

```cpp
bool changeLeft = nums[i] >= nums[i-2];

bool changeCurr = i+1 < n && nums[i+1] >= nums[i-1];

if(changeLeft || changeCurr) {
    result = max(result, prevLenSubarr + len);
}
```

### Why `prevLenSubarr + len`?

Suppose:

```text
Previous segment: [1, 2, 5]  -> Length 3
Current segment:  [3, 6, 7]  -> Length 3
```

The two segments are adjacent.

We modify one boundary element and merge them.

Therefore:

\[
mergedLength = prevLenSubarr + len
\]

We don't add one separately because the modified boundary element already belongs to one of the two segments.

**This is a very important detail.**

---

# 6. Understanding the Variables

| Variable | Meaning |
|---|---|
| `n` | Total array size |
| `i` | Starting index of the current segment |
| `j` | Ending index of the current segment |
| `len` | Length of the current non-decreasing segment |
| `prevLenSubarr` | Length of the immediately preceding maximal segment |
| `result` | Maximum valid length found so far |

### Why Do We Need Only `prevLenSubarr`?

Because merging is possible only between two adjacent segments.

We do not need to store every segment.

Once we finish processing a segment:

```cpp
prevLenSubarr = len;
```

We preserve its length for the next segment.

This is how the algorithm achieves constant auxiliary space.

---

# 7. Complete C++ Implementation

```cpp
class Solution {
public:
    int longestSubarray(vector<int>& nums) {

        int n = nums.size();

        int prevLenSubarr = 0;
        int i = 0;
        int result = 0;

        while(i < n) {

            int j = i;

            // Explore current non-decreasing segment
            while(j + 1 < n && nums[j+1] >= nums[j]) {
                j++;
            }

            // Length of current segment
            int len = j - i + 1;

            // Possibility 1: Extend current segment by one
            result = max(result, min(len + 1, n));

            // Possibility 2: Merge previous and current segments
            if(i >= 2) {

                // Modify the last element of previous segment
                bool changeLeft = nums[i] >= nums[i-2];

                // Modify the first element of current segment
                bool changeCurr = i + 1 < n &&
                                  nums[i+1] >= nums[i-1];

                if(changeLeft || changeCurr) {
                    result = max(result, prevLenSubarr + len);
                }
            }

            // Store current segment length for next iteration
            prevLenSubarr = len;

            // Move to the next segment
            i = j + 1;
        }

        return result;
    }
};
```

---

# 8. Complete Python Implementation

```python
class Solution:
    def longestSubarray(self, nums: list[int]) -> int:

        n = len(nums)

        prevLenSubarr = 0
        i = 0
        result = 0

        while i < n:

            j = i

            # Explore current non-decreasing segment
            while j + 1 < n and nums[j+1] >= nums[j]:
                j += 1

            # Length of current segment
            length = j - i + 1

            # Possibility 1: Extend current segment by one
            result = max(result, min(length + 1, n))

            # Possibility 2: Merge previous and current segments
            if i >= 2:

                # Modify the last element of previous segment
                changeLeft = nums[i] >= nums[i-2]

                # Modify the first element of current segment
                changeCurr = (
                    i + 1 < n and nums[i+1] >= nums[i-1]
                )

                if changeLeft or changeCurr:
                    result = max(
                        result,
                        prevLenSubarr + length
                    )

            # Store current segment length
            prevLenSubarr = length

            # Move to the next segment
            i = j + 1

        return result


# Example
sol = Solution()

nums = [1, 2, 5, 3, 6, 7]

print(sol.longestSubarray(nums))
```

---

# 9. Complete Dry Run

Consider:

```text
nums = [1, 2, 5, 3, 6, 7]
```

Natural segments:

```text
Segment 1 = [1, 2, 5]
Segment 2 = [3, 6, 7]
```

Initially:

```text
i = 0
prevLenSubarr = 0
result = 0
```

## First Segment

```text
i = 0
j = 2

Segment = [1, 2, 5]
len = 3
```

Possibility 1:

```text
result = max(0, 3+1)
result = 4
```

Merging is skipped because `i < 2`.

Update:

```text
prevLenSubarr = 3
i = 3
```

## Second Segment

```text
i = 3
j = 5

Segment = [3, 6, 7]
len = 3
```

Possibility 1:

```text
result = max(4, 3+1)
result = 4
```

Possibility 2:

Check `changeLeft`:

```text
nums[i] >= nums[i-2]

3 >= 2

true
```

We can modify `nums[i-1]`, which is 5, to 3.

Check `changeCurr`:

```text
nums[i+1] >= nums[i-1]

No next element exists.
```

Therefore:

```text
changeCurr = false
```

Since `changeLeft` is true:

```text
result = max(4, 3+3)
result = 6
```

Final Answer:

```text
6
```

Modified array:

```text
[1, 2, 3, 3, 6, 7]
```

The entire array is now non-decreasing.

---

# 10. Important Edge Cases

| Input | Answer | Explanation |
|---|---:|---|
| `[1]` | 1 | Single element |
| `[1,2,3,4]` | 4 | Already non-decreasing |
| `[4,3,2,1]` | 2 | One modification can extend a segment by one |
| `[1,2,5,3,6,7]` | 6 | Merge two segments |
| `[1,2,5,3,4,6]` | 6 | Modify the previous segment's last element |
| `[1,5,3,4,6]` | 5 | Modify the first element of the current segment |
| `[1,2,3,0,0]` | 4 | Extend current segment by one |
| `[5,1,2,3]` | 4 | Modify the first element |
| `[3,2,1]` | 2 | Best possible after one modification |

---

# 11. Why Is the Algorithm Correct?

Every optimal subarray after at most one modification falls into one of two categories.

### Category A: It uses only one original maximal segment

The modification can extend that segment by at most one adjacent element.

Our algorithm checks:

\[
\min(len+1,n)
\]

### Category B: It contains elements from two adjacent original segments

Because we can modify only one element, we can repair at most one decreasing boundary.

For two adjacent segments, the modification must happen at one of the two boundary elements:

1. Last element of the previous segment.
2. First element of the current segment.

Our two conditions check whether either replacement is feasible.

If feasible, the resulting length is:

\[
prevLenSubarr + len
\]

### Why Don't We Need to Merge Three Segments?

Three distinct maximal non-decreasing segments contain at least two decreasing boundaries.

Changing one element can repair at most one of those boundaries.

Therefore, one modification cannot merge three original maximal segments into a single non-decreasing subarray.

Hence, checking individual segments and pairs of adjacent segments covers all possibilities.

---

# 12. Complexity Analysis

Let `n` be the array size.

### Time Complexity

The outer loop processes each maximal segment once.

The inner loop advances `j` across the array.

Although there is a nested `while` loop, `j` does not restart from zero. Across all iterations, each element is visited only a constant number of times.

\[
\boxed{O(n)}
\]

### Auxiliary Space

We maintain only:

- `i`
- `j`
- `len`
- `prevLenSubarr`
- `result`
- Two Boolean conditions

No additional array, stack, or map is required.

\[
\boxed{O(1)}
\]

**Final Complexity: O(n) Time and O(1) Auxiliary Space.**

---

# 13. Common Mistakes to Avoid

### Mistake 1: Confusing Subarray with Subsequence

A subarray must be contiguous.

We cannot skip elements while merging segments.

### Mistake 2: Forgetting the Boundary Conditions

For changing the previous segment's last element:

```cpp
nums[i] >= nums[i-2]
```

For changing the current segment's first element:

```cpp
i+1 < n && nums[i+1] >= nums[i-1]
```

Both conditions represent different possible modifications.

### Mistake 3: Adding One to the Merged Length

Incorrect:

```cpp
prevLenSubarr + len + 1
```

Correct:

```cpp
prevLenSubarr + len
```

The modified boundary element is already counted.

### Mistake 4: Assuming Nested While Means O(n²)

The inner loop advances through the array, and the outer loop resumes immediately after the previous segment.

Total traversal is linear.

### Mistake 5: Forgetting the First Segment Special Case

The merging condition uses `i >= 2` because it accesses `nums[i-2]`.

When `i == 1`, the previous segment has length 1. Merging cannot improve upon the `len + 1` candidate, so skipping the merge check is safe.

---

# 14. Pattern Recognition

This problem teaches a useful technique:

**Process maximal valid segments instead of processing every possible subarray.**

Look for this approach when:

- An array naturally breaks into valid contiguous segments.
- You can perform at most one modification.
- A modification may repair a boundary between two segments.
- You need the longest possible valid contiguous region.

Related concepts:

- Two-pointer traversal
- Greedy segment processing
- Boundary modification
- Local feasibility conditions
- Linear-time array optimization

---

# 15. Mastery Questions

Try answering these without looking at the solution.

1. Why do we divide the array into maximal non-decreasing segments?
2. Why can one modification merge at most two original segments?
3. What does `prevLenSubarr` represent?
4. Why is `nums[i] >= nums[i-2]` sufficient for changing the previous segment's last element?
5. Why is `nums[i+1] >= nums[i-1]` sufficient for changing the current segment's first element?
6. Why do we calculate `prevLenSubarr + len` instead of adding one?
7. Why is the `i >= 2` check safe?
8. Why is the overall time complexity O(n), despite nested while loops?
9. What happens if the entire array is already non-decreasing?
10. Why can we not simply add the lengths of three consecutive segments?

---

# Final Revision Cheat Sheet

```text
STEP 1:
Identify maximal non-decreasing segments.

STEP 2:
For every segment:
    len = j - i + 1

STEP 3:
Try extending the current segment:
    result = max(result, min(len + 1, n))

STEP 4:
Try merging previous + current segments:

    changeLeft = nums[i] >= nums[i-2]

    changeCurr = (i+1 < n &&
                  nums[i+1] >= nums[i-1])

    If either is true:
        result = max(result, prevLenSubarr + len)

STEP 5:
Store:
    prevLenSubarr = len

STEP 6:
Move:
    i = j + 1
```

## The One-Line Concept

**Find maximal non-decreasing segments, try extending each by one, and check whether one boundary modification can merge two adjacent segments.**

**Time: O(n) | Auxiliary Space: O(1)**

