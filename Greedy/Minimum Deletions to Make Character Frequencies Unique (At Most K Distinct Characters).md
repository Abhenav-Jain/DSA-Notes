# Minimum Deletions to Make Character Frequencies Unique (At Most K Distinct Characters)

## 1. Problem Understanding

Given a string `s` and an integer `k`, we can delete characters from the string.

We need to find the **minimum number of deletions required so that at most `k` distinct characters remain**.

### Important Observations

- We can delete individual occurrences of characters.
- We do not necessarily need to delete all occurrences of a character.
- We want to retain the maximum possible number of characters while keeping at most `k` distinct characters.

### Example

```text
s = "aabbcc"
k = 2

Frequencies:
a -> 2
b -> 2
c -> 2

We can retain any two characters completely.

Delete all occurrences of one character.

Minimum Deletions = 2
```

---

## 2. Core Concept: Frequency Counting

Instead of working directly with individual characters, transform the problem into a frequency-based problem.

For lowercase English letters, there are only 26 possible characters.

Create a frequency array:

```cpp
vector<int> freq(26, 0);
```

Count the occurrences of each character:

```cpp
for(char c : s) {
    freq[c - 'a']++;
}
```

### Why `c - 'a'`?

ASCII values of lowercase English letters are consecutive.

```text
'a' - 'a' = 0
'b' - 'a' = 1
'c' - 'a' = 2
...
'z' - 'a' = 25
```

Therefore, every character gets a unique index.

Example:

```text
s = "aabbccc"

a -> 2
b -> 2
c -> 3

freq = [2, 2, 3, 0, 0, ...]
```

**Key Takeaway:** Frequency counting converts a character-based problem into an array-based problem.

---

## 3. Greedy Intuition — The Most Important Part

Suppose we have the following frequencies:

| Character | Frequency |
|---|---:|
| a | 8 |
| b | 5 |
| c | 3 |
| d | 2 |
| e | 1 |

Given:

```text
k = 3
```

We can retain at most three distinct characters.

Which three should we retain?

Obviously, the characters with the highest frequencies.

```text
Retain: 8, 5, 3
Delete: 2, 1

Total Deletions = 3
```

### Why is this optimal?

Every retained character contributes its frequency to the number of characters preserved.

If we retain a character with frequency 2 instead of one with frequency 8, we lose 6 additional characters.

Therefore:

**To minimize deletions, maximize the total frequency of the retained characters.**

### Mathematical Formulation

Let the frequencies sorted in descending order be:

$$
f_1 \geq f_2 \geq \cdots \geq f_m
$$

Where:
- $m$ = Number of distinct characters.
- $k$ = Maximum number of distinct characters allowed.
- $f_i$ = Frequency of the $i^{th}$ character after sorting.

**Objective 1: Maximize Retained Frequency**

We want to retain the most frequent characters to maximize the total number of characters preserved.

$$
\boxed{
\text{Maximum Retained Frequency}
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

This formula applies when $k < m$. If $k \geq m$, no deletion is required.

**Final Optimization Formula**

$$
\boxed{
\text{Minimum Deletions}
=
\text{Total Frequency}
-
\text{Sum of Top K Frequencies}
}
$$

**Core Greedy Principle:** Retain the $k$ characters having the highest frequencies and delete all occurrences of the remaining characters.
## 4. Sorting — Organizing the Frequencies

After frequency counting, sort the array in descending order.

### C++

```cpp
sort(freq.rbegin(), freq.rend());
```

### Python

```python
freq.sort(reverse=True)
```

Why descending?

Because we want the largest frequencies at the beginning.

```text
Before sorting:

[2, 5, 0, 8, 1, 3, ...]

After sorting:

[8, 5, 3, 2, 1, 0, ...]
```

Now the first `k` positions represent the most valuable characters to retain.

---

## 5. Final Algorithm

1. Create a frequency array of size 26.
2. Count the occurrences of every character.
3. Sort frequencies in descending order.
4. Preserve the first `k` frequencies.
5. Add all remaining frequencies to the deletion count.
6. Return the answer.

### C++ Implementation

```cpp
class Solution {
public:
    int minDeletion(string s, int k) {

        vector<int> freq(26, 0);

        // Step 1: Frequency Mapping
        for(char c : s) {
            freq[c - 'a']++;
        }

        // Step 2: Sort Frequencies in Descending Order
        sort(freq.rbegin(), freq.rend());

        // Step 3: Delete Frequencies Beyond Top K
        int deletions = 0;

        for(int i = k; i < 26; i++) {
            deletions += freq[i];
        }

        return deletions;
    }
};
```

### Python Implementation

```python
class Solution:
    def minDeletion(self, s: str, k: int) -> int:

        freq = [0] * 26

        # Step 1: Frequency Mapping
        for c in s:
            freq[ord(c) - ord('a')] += 1

        # Step 2: Sort in Descending Order
        freq.sort(reverse=True)

        # Step 3: Delete Frequencies Beyond Top K
        return sum(freq[k:])
```

---

## 6. Detailed Dry Run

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
Original frequencies:

[3, 3, 2, 2, 1, 0, ...]

Sorted frequencies:

[3, 3, 2, 2, 1, 0, ...]
```

### Step 3: Retain Top K

```text
k = 2

Retained:
3 + 3 = 6

Deleted:
2 + 2 + 1 = 5
```

### Final Answer

```text
Minimum Deletions = 5
```

The resulting string can be:

```text
"aaabbb"
```

Only two distinct characters remain.

---

## 7. Correctness Proof — Interview Level

We need to prove that retaining the `k` most frequent characters minimizes deletions.

Let the distinct character frequencies be sorted as:

\[
f_1 \geq f_2 \geq \cdots \geq f_m
\]

Suppose we retain any `k` distinct characters.

The maximum number of characters we can preserve is obtained by selecting the `k` largest frequencies.

**Exchange Argument:**

Suppose our selection contains a frequency \(f_j\), while an unselected frequency \(f_i\) exists such that:

\[
f_i > f_j
\]

Replacing \(f_j\) with \(f_i\) increases the number of preserved characters.

Repeating this exchange until no such pair exists gives us exactly the `k` largest frequencies.

Thus, the maximum number of preserved characters is:

\[
\sum_{i=1}^{\min(k,m)} f_i
\]

Since total deletions equal total characters minus preserved characters, retaining the largest `k` frequencies gives the minimum possible deletions.

Hence, the greedy algorithm is optimal.

---

## 8. Complexity Analysis

Let:

- \(n\) = length of the string.
- \(A\) = alphabet size (26 for lowercase English letters).

| Operation | Complexity |
|---|---|
| Initialize frequency array | \(O(A)\) |
| Frequency counting | \(O(n)\) |
| Sorting | \(O(A \log A)\) |
| Calculate deletions | \(O(A)\) |

### Total Time Complexity

\[
O(n + A\log A)
\]

Since \(A = 26\) is constant:

\[
\boxed{O(n)}
\]

### Auxiliary Space Complexity

\[
\boxed{O(A) = O(1)}
\]

The frequency array always contains a fixed number of 26 elements.

**Important:** Sorting does not change the overall asymptotic complexity because the alphabet size is constant.

---

## 9. Edge Cases — Never Ignore These

### Case 1: k >= Number of Distinct Characters

```text
s = "aabbcc"
k = 5

Distinct characters = 3

No deletion required.

Answer = 0
```

### Case 2: k = 0

```text
s = "aabb"
k = 0

All characters must be deleted.

Answer = 4
```

### Case 3: All Characters Are Identical

```text
s = "aaaaaa"
k = 1

Distinct characters = 1

Answer = 0
```

### Case 4: All Characters Are Distinct

```text
s = "abcdef"
k = 3

All frequencies = 1

We retain 3 and delete 3.

Answer = 3
```

### Case 5: Empty String

```text
s = ""
k = 2

Answer = 0
```

---

## 10. Important Implementation Insights

### A. Why sort the entire array of 26 elements?

Sorting the complete fixed-size frequency array is simple and harmless.

Zero-frequency positions do not affect the answer.

We could also sort only the nonzero frequencies, but that would require additional bookkeeping.

### B. Why does `freq[k:]` work in Python?

Python slicing:

```python
freq[k:]
```

Returns all elements starting at index `k` through the end.

Example:

```python
freq = [8, 5, 3, 2, 1]
k = 2

freq[k:] = [3, 2, 1]

sum(freq[k:]) = 6
```

### C. Why use `rbegin()` and `rend()` in C++?

```cpp
sort(freq.rbegin(), freq.rend());
```

Reverse iterators make the sorting order descending.

Without reverse iterators:

```cpp
sort(freq.begin(), freq.end());
```

Would sort in ascending order.

### D. Why not use a HashMap?

A HashMap is useful when the character set is large or unknown.

Here, the input is restricted to lowercase English letters, so a fixed-size array is simpler and memory-efficient.

---

## 11. Pattern Recognition — DSA Preparation

This problem combines three important concepts:

**1. Frequency Counting**

Convert repeated elements into occurrence counts.

**2. Greedy Selection**

Preserve the most valuable elements and discard the least valuable ones.

**3. Sorting**

Arrange frequencies to make the optimal selection straightforward.

### When Should You Recognize This Pattern?

Look for problem statements containing:

- At most K distinct elements.
- Maximum number of elements to retain.
- Minimum deletions required.
- Elements having different frequencies or weights.
- Selecting K categories with maximum total contribution.

Whenever the objective is to retain the maximum total contribution from at most K groups, consider sorting group frequencies and selecting the largest K.

---

## 12. Common Mistakes

| Mistake | Why It Is Wrong |
|---|---|
| Deleting the most frequent characters | We want to preserve the maximum number of characters. |
| Sorting in ascending order but using the same loop | The loop would remove the wrong frequencies. |
| Counting distinct characters instead of occurrences | Deletions depend on frequency, not just the number of unique characters. |
| Returning `distinct - k` | This counts removed character types, not individual deletions. |
| Forgetting `k = 0` | All characters must be deleted in that case. |
| Using a fixed array for unrestricted Unicode input | The character domain is not necessarily 26 letters. |

---

## 13. Interview Explanation — 30 Seconds

"I first calculate the frequency of each lowercase character using a fixed-size array. Since we are allowed to retain at most K distinct characters, minimizing deletions is equivalent to maximizing the total frequency of retained characters.

Therefore, I sort the frequencies in descending order, preserve the K largest frequencies and sum all remaining frequencies to obtain the minimum deletions.

The time complexity is \(O(n + 26\log 26)\), which simplifies to \(O(n)\), and the auxiliary space complexity is \(O(1)\)."

---

## 14. Revision Flashcards

**Q1. What is the primary greedy decision?**

Retain the K most frequent characters.

**Q2. Why is this greedy strategy optimal?**

Because selecting the K largest frequencies maximizes the total number of retained characters.

**Q3. What does `freq.rbegin(), freq.rend()` do?**

Sorts the frequency array in descending order.

**Q4. Why do we start deletion counting from index K?**

The first K frequencies are retained; all remaining frequencies are deleted.

**Q5. Why is auxiliary space O(1)?**

The frequency array always contains exactly 26 elements.

**Q6. What is the time complexity?**

O(n), because the alphabet size is fixed.

**Q7. What happens when K is greater than the number of distinct characters?**

The answer is zero.

**Q8. What is the underlying optimization objective?**

Maximize retained frequency, equivalently minimize deleted frequency.

---

## 15. Final Mental Model

Remember this problem through one simple equation:

\[
\boxed{
\text{Minimum Deletions}
=
\text{Total Frequency}
-
\text{Sum of Top K Frequencies}
}
\]

Or:

**Count → Sort Descending → Preserve Top K → Delete Rest.**

The most important lesson:

> When you can retain only K categories and every category contributes independently according to its frequency, retain the K categories with the largest contributions.

This is the greedy intuition worth remembering, not merely the code.

---

## 16. Further Optimization Challenge

Can we solve this problem without sorting?

**Hint:** We only need the sum of the largest K frequencies, not the complete sorted order.

Explore:

- Min Heap of size K.
- Quickselect.
- Frequency-based selection.

The current sorting solution is already optimal for practical purposes because the alphabet size is fixed at 26. The alternative approaches are useful for understanding Top-K selection patterns in larger datasets.
