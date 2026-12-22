# Minimum Deletions to Make Character Frequencies Unique (At Most K Distinct Characters)

> **Pattern:** Frequency Counting + Greedy Selection + Sorting  
> **Languages:** C++ / Python  
> **Core Idea:** Keep the `k` most frequent characters and delete every occurrence of the remaining characters.

---

## 1. Problem Understanding

Given a string `s` and an integer `k`, find the minimum number of character deletions required so that **at most `k` distinct characters remain**.

You may delete individual character occurrences. To minimize deletions, we should preserve as many characters as possible while respecting the distinct-character limit.

### Example

```text
s = "aabbcc"
k = 2

Frequencies:
a -> 2
b -> 2
c -> 2

Keep any two character types and delete all occurrences of the third.

Minimum deletions = 2
```

---

## 2. Core Concept: Frequency Counting

Instead of repeatedly examining individual characters, count how often each character occurs.

For lowercase English letters, there are exactly 26 possible characters. A fixed-size array is sufficient.

### C++

```cpp
vector<int> freq(26, 0);

for (char c : s) {
    freq[c - 'a']++;
}
```

### Python

```python
freq = [0] * 26

for c in s:
    freq[ord(c) - ord('a')] += 1
```

### Why does `c - 'a'` work?

Lowercase English letters have consecutive character codes:

```text
'a' - 'a' = 0
'b' - 'a' = 1
'c' - 'a' = 2
...
'z' - 'a' = 25
```

So each lowercase letter maps to one unique index from `0` to `25`.

**Example:**

```text
s = "aabbccc"

a -> 2
b -> 2
c -> 3

Non-zero frequencies = [2, 2, 3]
```

**Takeaway:** Frequency counting converts a string problem into a problem about an array of counts.

---

## 3. Greedy Intuition — The Most Important Part

Suppose the character frequencies are:

| Character | Frequency |
|---|---:|
| a | 8 |
| b | 5 |
| c | 3 |
| d | 2 |
| e | 1 |

Let `k = 3`. We may keep at most three distinct characters.

The best choice is to keep the three characters with the highest frequencies:

```text
Keep:   8, 5, 3
Delete: 2, 1

Total deletions = 2 + 1 = 3
```

### Why is this optimal?

Every retained character contributes its frequency to the number of characters preserved.

Keeping a frequency of `8` is always at least as beneficial as keeping a frequency of `2`.

Therefore:

**Minimize deletions = Maximize the total frequency retained.**

### Mathematical Formulation

Let the non-zero character frequencies, sorted in descending order, be:

$$
f_1 \geq f_2 \geq \cdots \geq f_m
$$

Where:

- `m` = Number of distinct characters.
- `k` = Maximum number of distinct characters allowed.
- `f_i` = The i-th largest character frequency.

**Objective 1: Maximize Retained Frequency**

We want to retain the most frequent characters to maximize the total number of characters preserved.

$$
\boxed{
\text{Maximum Retained}
=
\sum_{i=1}^{\min(k,m)} f_i
}
$$

**Objective 2: Minimize Deletions**

Since every character must either be retained or deleted, minimizing deletions is equivalent to maximizing retained frequency.

$$
\boxed{
\text{Minimum Deletions}
=
\sum_{i=k+1}^{m} f_i
}
$$

This second formula applies when `k < m`. If `k >= m`, no deletion is needed.

An equivalent expression is:

$$
\boxed{
\text{Minimum Deletions}
=
n - \sum_{i=1}^{\min(k,m)} f_i
}
$$

Where `n` is the length of the original string.

**Greedy Decision:** Keep the `k` largest frequencies and delete all occurrences belonging to the remaining character types.

---

## 4. Sorting the Frequencies

After counting frequencies, sort them in descending order.

### C++

```cpp
sort(freq.rbegin(), freq.rend());
```

`rbegin()` and `rend()` are reverse iterators, so this sorts the array from largest to smallest.

### Python

```python
freq.sort(reverse=True)
```

Example:

```text
Before: [2, 5, 0, 8, 1, 3, ...]
After:  [8, 5, 3, 2, 1, 0, ...]
```

The first `k` positions now contain the frequencies we should retain.

---

## 5. Algorithm

1. Create a frequency array of size 26.
2. Count the occurrences of each character.
3. Sort the frequency array in descending order.
4. Preserve the first `k` frequencies.
5. Sum all frequencies from index `k` onward.
6. Return that sum as the minimum number of deletions.

---

## 6. C++ Implementation

```cpp
class Solution {
public:
    int minDeletion(string s, int k) {
        vector<int> freq(26, 0);

        // Step 1: Count the frequency of each character.
        for (char c : s) {
            freq[c - 'a']++;
        }

        // Step 2: Sort frequencies in descending order.
        sort(freq.rbegin(), freq.rend());

        // Step 3: Delete all occurrences beyond the top k.
        int deletions = 0;

        for (int i = k; i < 26; i++) {
            deletions += freq[i];
        }

        return deletions;
    }
};
```

### C++ Implementation Notes

- `freq[c - 'a']++` increments the count for character `c`.
- `sort(freq.rbegin(), freq.rend())` puts the largest frequencies first.
- Starting the loop at index `k` skips the `k` frequencies we keep.
- Zero-frequency entries contribute nothing, so sorting all 26 positions is safe.

---

## 7. Python Implementation

```python
class Solution:
    def minDeletion(self, s: str, k: int) -> int:
        freq = [0] * 26

        # Step 1: Count the frequency of each character.
        for c in s:
            freq[ord(c) - ord('a')] += 1

        # Step 2: Sort frequencies in descending order.
        freq.sort(reverse=True)

        # Step 3: Sum all frequencies beyond the top k.
        return sum(freq[k:])
```

### Python Implementation Notes

- `ord(c) - ord('a')` maps a lowercase letter to an index from `0` to `25`.
- `freq.sort(reverse=True)` sorts the list in descending order.
- `freq[k:]` creates a list containing all entries from index `k` to the end.
- `sum(freq[k:])` adds the frequencies that must be deleted.

---

## 8. Detailed Dry Run

Consider:

```text
s = "aaabbbccdde"
k = 2
```

### Step 1: Frequency Mapping

| Character | Frequency |
|---|---:|
| a | 3 |
| b | 3 |
| c | 2 |
| d | 2 |
| e | 1 |

### Step 2: Sort in Descending Order

```text
Before: [3, 3, 2, 2, 1, 0, ...]
After:  [3, 3, 2, 2, 1, 0, ...]
```

### Step 3: Keep the Top K = 2 Frequencies

```text
Kept frequencies:    3 + 3 = 6
Deleted frequencies:  2 + 2 + 1 = 5
```

### Final Answer

```text
Minimum deletions = 5
```

One valid resulting string is:

```text
"aaabbb"
```

It contains exactly two distinct characters.

---

## 9. Correctness Proof — Exchange Argument

We want to prove that keeping the `k` largest frequencies minimizes deletions.

Let the non-zero frequencies, sorted in descending order, be:

$$
f_1 \geq f_2 \geq \cdots \geq f_m
$$

Suppose we choose any `k` character types to retain.

If our selection keeps a frequency `f_j` but excludes a larger frequency `f_i`, where:

$$
f_i > f_j
$$

We can replace `f_j` with `f_i`. This increases the number of retained characters and therefore decreases the number of deletions.

Repeating this exchange whenever possible results in a selection containing the `k` largest frequencies.

Thus, the maximum number of retained characters is:

$$
\sum_{i=1}^{\min(k,m)} f_i
$$

Since the total number of characters is fixed, maximizing retained characters minimizes deleted characters.

Therefore, keeping the `k` largest frequencies is optimal.

---

## 10. Complexity Analysis

Let:

- `n` = Length of the input string.
- `A` = Alphabet size, which is 26 for lowercase English letters.

| Operation | Time Complexity |
|---|---|
| Initialize frequency array | `O(A)` |
| Count character frequencies | `O(n)` |
| Sort frequencies | `O(A log A)` |
| Sum deleted frequencies | `O(A)` |

### Total Time Complexity

$$
O(n + A \log A)
$$

Since `A = 26` is constant:

$$
\boxed{O(n)}
$$

### Auxiliary Space Complexity

$$
\boxed{O(A) = O(1)}
$$

The frequency array always has 26 entries, regardless of the input length.

**Important:** The sorting step is constant-time with respect to `n` because the alphabet size is fixed.

---

## 11. Edge Cases

| Case | Input | Expected Output | Reason |
|---|---|---:|---|
| `k` exceeds distinct count | `s = "aabbcc", k = 5` | 0 | Already at most 5 distinct characters |
| `k = 0` | `s = "aabb", k = 0` | 4 | Every character must be deleted |
| One distinct character | `s = "aaaaaa", k = 1` | 0 | Already satisfies the condition |
| All characters distinct | `s = "abcdef", k = 3` | 3 | Keep any three and delete the other three |
| Empty string | `s = "", k = 2` | 0 | Nothing needs to be deleted |

The implementation handles these cases, assuming the problem constraints guarantee `0 <= k <= 26` and lowercase English input.

---

## 12. Important Implementation Insights

### A. Why sort all 26 entries?

Sorting the entire fixed-size frequency array is simple. Zero-frequency entries do not affect the deletion sum.

We could sort only non-zero frequencies, but that would require collecting them separately.

### B. Why does Python `freq[k:]` work?

Python slicing returns the elements starting at index `k` through the end.

```python
freq = [8, 5, 3, 2, 1]
k = 2

freq[k:]       # [3, 2, 1]
sum(freq[k:])  # 6
```

### C. Why use reverse iterators in C++?

```cpp
sort(freq.rbegin(), freq.rend());
```

This sorts in descending order.

By contrast:

```cpp
sort(freq.begin(), freq.end());
```

Sorts in ascending order, which would require changing the selection/deletion logic.

### D. Why use an array instead of a HashMap?

A fixed-size array is ideal when the input alphabet is known and small. It avoids hashing overhead and gives direct indexing.

For a larger or unrestricted character set, a map or dictionary may be more appropriate.

---

## 13. Pattern Recognition — DSA Preparation

This problem combines three concepts:

### 1. Frequency Counting

Convert repeated elements into occurrence counts.

### 2. Greedy Selection

Preserve the most valuable groups and discard the least valuable ones.

### 3. Sorting

Arrange frequencies so the best `k` choices are easy to identify.

### When Should You Recognize This Pattern?

Look for problems involving:

- At most `k` distinct elements.
- Minimum deletions to satisfy a distinct-count limit.
- Maximum number of elements that can be retained.
- Selecting `k` categories with the largest total contribution.
- Groups whose contributions can be measured independently.

**Recognition Trigger:** If selecting a category preserves all of its occurrences, and you may select at most `k` categories, consider retaining the `k` categories with the largest frequencies.

---

## 14. Common Mistakes

| Mistake | Why It Is Wrong |
|---|---|
| Deleting the most frequent characters | This discards the largest possible contribution. |
| Sorting ascending but using the same loop | It selects the wrong frequencies to delete. |
| Counting only distinct characters | Deletions count individual occurrences, not character types. |
| Returning `distinct - k` | This counts character types, not deleted characters. |
| Forgetting the `k = 0` case | When `k = 0`, every character must be deleted. |
| Assuming a 26-entry array works for every character set | It is valid only for the stated lowercase English alphabet. |

---

## 15. Interview Explanation — 30 Seconds

"I first calculate the frequency of every lowercase character using a fixed-size array. Since we can retain at most K distinct characters, minimizing deletions is equivalent to maximizing the total frequency of retained characters.

I sort the frequencies in descending order, keep the K largest frequencies, and sum the remaining frequencies to obtain the minimum deletions.

The time complexity is `O(n + 26 log 26)`, which simplifies to `O(n)`, and the auxiliary space complexity is `O(1)`."

---

## 16. Revision Flashcards

**Q1. What is the primary greedy decision?**

Keep the `k` most frequent characters.

**Q2. Why is this greedy strategy optimal?**

Selecting the `k` largest frequencies maximizes the total number of retained characters.

**Q3. What does `freq.rbegin(), freq.rend()` do?**

It sorts the frequency array in descending order.

**Q4. Why does deletion counting start at index `k`?**

The first `k` frequencies are retained; all remaining frequencies are deleted.

**Q5. Why is auxiliary space `O(1)`?**

The frequency array always has exactly 26 entries.

**Q6. What is the time complexity?**

`O(n)`, because the alphabet size is fixed at 26.

**Q7. What happens when `k` is greater than or equal to the number of distinct characters?**

The answer is zero.

**Q8. What is the underlying optimization objective?**

Maximize retained frequency, which is equivalent to minimizing deleted frequency.

---

## 17. Final Mental Model

Remember the solution through this equation:

$$
\boxed{
\text{Minimum Deletions}
=
\text{Total Characters}
-
\text{Sum of Top K Frequencies}
}
$$

### The Four-Step Pattern

```text
COUNT
  |
  v
SORT DESCENDING
  |
  v
KEEP TOP K
  |
  v
DELETE THE REST
```

**Core Lesson:** When you can retain at most `k` independent categories and each category contributes according to its frequency, retain the `k` categories with the largest contributions.

Remember the greedy intuition, not just the code.

---

## 18. Further Optimization Challenge

Can we solve this problem without sorting?

Explore these alternatives:

- **Min Heap of Size K:** Maintain the largest `k` frequencies seen so far.
- **Quickselect:** Find the top `k` frequencies without fully sorting the array.

The current sorting solution is already more than sufficient for a fixed alphabet of 26 characters. These alternatives are useful for understanding Top-K selection when the number of categories is much larger.
