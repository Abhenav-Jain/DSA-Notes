# LC 763 — Partition Labels

**Difficulty:** Medium  
**Pattern:** Greedy + Last Occurrence + Boundary Expansion  
**Core Idea:** Every character must belong to exactly one partition, and no character should appear in more than one partition.

---

# 1. Problem Understanding

We are given a string `s`.

We need to partition the string into as many parts as possible such that:

**Each character appears in at most one partition.**

In other words, if a character appears in one partition, all its occurrences must be contained within that same partition.

Return an array containing the lengths of all partitions.

### Example

```text
Input:
s = "ababcbacadefegdehijhklij"

Output:
[9, 7, 8]
```

The partitions are:

```text
"ababcbaca" | "defegde" | "hijhklij"
```

Their lengths are:

```text
9 + 7 + 8 = 24
```

The original string contains 24 characters.

**Important:** We want the maximum number of valid partitions, which means we want to make each partition as small as possible without violating the character constraint.

---

# 2. Core Intuition — Think About Last Occurrences

Let's understand the fundamental observation.

Suppose we have:

```text
s = "abac"
```

Character positions:

```text
Index:  0  1  2  3
String: a  b  a  c
```

The character `a` appears at indices 0 and 2.

If we start a partition at index 0, we cannot finish it before index 2 because another occurrence of `a` exists there.

Therefore, the partition must extend at least until index 2.

Now consider:

```text
s = "abacb"
```

Character positions:

```text
Index:  0  1  2  3  4
String: a  b  a  c  b
```

Last occurrences:

- `a` → index 2
- `b` → index 4
- `c` → index 3

Initially, we might think the partition ends at index 2 because that is the last occurrence of `a`.

But wait!

The character `b` appears again at index 4.

So the partition must extend to index 4.

**This is the central observation:**

A partition's ending boundary can keep expanding because of the last occurrences of characters encountered inside it.

---

# 3. Step 1 — Precompute Last Occurrences

Before creating partitions, store the last occurrence of every character.

We can use an array of size 26 because the problem contains lowercase English letters.

For every character:

```text
last[character] = its last index in the string
```

Example:

```text
s = "abacb"
```

Last occurrence mapping:

| Character | Last occurrence |
|---|---:|
| a | 2 |
| b | 4 |
| c | 3 |

Why is this useful?

Because whenever we encounter a character, we immediately know how far the current partition must extend to include all its occurrences.

Preprocessing takes O(n) time.

---

# 4. Step 2 — Greedy Boundary Expansion

Now comes the actual greedy algorithm.

Maintain three variables:

| Variable | Meaning |
|---|---|
| `i` | Starting index of the current partition |
| `j` | Current traversal index |
| `end` | Farthest boundary required by characters in the current partition |

### Algorithm

**Step 1:** Start a new partition at index `i`.

Initialize:

```text
end = last[s[i]]
j = i
```

The first character tells us the minimum ending boundary.

**Step 2:** Traverse the partition.

For every character at index `j`:

```text
end = max(end, last[s[j]])
```

This expands the partition whenever a character has an occurrence farther ahead.

**Step 3:** Continue until `j` passes `end`.

At this point, every character encountered has all its occurrences inside the current partition.

The partition is complete.

**Step 4:** Calculate its length.

```text
partition_length = j - i
```

Remember that `j` is now one position beyond the ending boundary.

**Step 5:** Start the next partition.

```text
i = j
```

Repeat until the entire string is processed.

---

# 5. Complete Dry Run — Powerful Understanding

Consider:

```text
s = "ababcbacadefegdehijhklij"
```

Last occurrence mapping:

| Character | Last index |
|---|---:|
| a | 8 |
| b | 5 |
| c | 7 |
| d | 14 |
| e | 15 |
| f | 11 |
| g | 13 |
| h | 19 |
| i | 22 |
| j | 23 |
| k | 20 |
| l | 21 |

## Partition 1: Starting at index 0

Initial character:

```text
s[0] = 'a'
```

Therefore:

```text
end = last['a'] = 8
```

Now traverse:

| j | Character | Last occurrence | Updated end |
|---:|---|---:|---:|
| 0 | a | 8 | 8 |
| 1 | b | 5 | 8 |
| 2 | a | 8 | 8 |
| 3 | b | 5 | 8 |
| 4 | c | 7 | 8 |
| 5 | b | 5 | 8 |
| 6 | a | 8 | 8 |
| 7 | c | 7 | 8 |
| 8 | a | 8 | 8 |

At index 8, we have reached the required boundary.

The next value of `j` becomes 9.

Partition:

```text
"ababcbaca"
```

Length:

```text
9 - 0 = 9
```

## Partition 2: Starting at index 9

```text
s[9] = 'd'
end = last['d'] = 14
```

Continue expanding:

| j | Character | Last occurrence | Updated end |
|---:|---|---:|---:|
| 9 | d | 14 | 14 |
| 10 | e | 15 | 15 |
| 11 | f | 11 | 15 |
| 12 | e | 15 | 15 |
| 13 | g | 13 | 15 |
| 14 | d | 14 | 15 |
| 15 | e | 15 | 15 |

We reach the boundary at index 15.

The next value of `j` becomes 16.

Partition:

```text
"defegde"
```

Length:

```text
16 - 9 = 7
```

## Partition 3: Starting at index 16

```text
s[16] = 'h'
end = last['h'] = 19
```

Continue:

| j | Character | Last occurrence | Updated end |
|---:|---|---:|---:|
| 16 | h | 19 | 19 |
| 17 | i | 22 | 22 |
| 18 | j | 23 | 23 |
| 19 | h | 19 | 23 |
| 20 | k | 20 | 23 |
| 21 | l | 21 | 23 |
| 22 | i | 22 | 23 |
| 23 | j | 23 | 23 |

We reach the boundary at index 23.

Partition:

```text
"hijhklij"
```

Length:

```text
24 - 16 = 8
```

### Final Answer

```text
Partitions:

"ababcbaca" | "defegde" | "hijhklij"

Output:

[9, 7, 8]
```

---

# 6. C++ Implementation

### Clean and Interview-Ready

```cpp
class Solution {
public:
    vector<int> partitionLabels(string s) {

        int n = s.length();

        // Step 1: Store last occurrence of every character
        vector<int> last(26, 0);

        for(int i = 0; i < n; i++) {
            last[s[i] - 'a'] = i;
        }

        vector<int> ans;

        // Step 2: Greedy partitioning
        int i = 0;

        while(i < n) {

            int end = last[s[i] - 'a'];
            int j = i;

            // Expand the partition boundary
            while(j <= end) {

                int idx = last[s[j] - 'a'];

                end = max(end, idx);

                j++;
            }

            // Store current partition length
            ans.push_back(j - i);

            // Start the next partition
            i = j;
        }

        return ans;
    }
};
```

### Understanding the Important Lines

**1. Last occurrence mapping**

```cpp
last[s[i] - 'a'] = i;
```

Converts a character into an array index from 0 to 25 and stores its final position.

**2. Initial boundary**

```cpp
int end = last[s[i] - 'a'];
```

The first character determines the minimum boundary of the partition.

**3. Boundary expansion**

```cpp
end = max(end, last[s[j] - 'a']);
```

If the current character occurs farther ahead, expand the partition.

**4. Partition length**

```cpp
ans.push_back(j - i);
```

Since `j` is one position beyond the partition's end, the length is `j - i`.

**5. Next partition**

```cpp
i = j;
```

The next partition starts exactly where the previous partition ended plus one.

---

# 7. Python Implementation

### Clean and Interview-Ready

```python
class Solution:
    def partitionLabels(self, s: str) -> list[int]:

        n = len(s)

        # Step 1: Store last occurrence of every character
        last = [0] * 26

        for i in range(n):
            last[ord(s[i]) - ord('a')] = i

        ans = []

        # Step 2: Greedy partitioning
        i = 0

        while i < n:

            end = last[ord(s[i]) - ord('a')]
            j = i

            # Expand the partition boundary
            while j <= end:

                idx = last[ord(s[j]) - ord('a')]

                end = max(end, idx)

                j += 1

            # Store partition length
            ans.append(j - i)

            # Start next partition
            i = j

        return ans
```

### Python-Specific Understanding

**1. Character to array index**

```python
ord(s[i]) - ord('a')
```

Example:

```text
ord('a') - ord('a') = 0
ord('b') - ord('a') = 1
ord('c') - ord('a') = 2
```

This maps lowercase English characters to indices 0–25.

**2. Initialize the array**

```python
last = [0] * 26
```

Creates an array containing 26 zeros.

**3. Expand the boundary**

```python
end = max(end, idx)
```

Keeps the farthest required ending position.

**4. Move to the next partition**

```python
i = j
```

No extra index calculation is needed because `j` already points to the next unprocessed character.

---

# 8. Correctness Proof — Why Does Greedy Work?

We need to prove two things:

1. Every generated partition is valid.
2. We cannot create more partitions by ending the current partition earlier.

### Part A: Every partition is valid

Suppose a partition starts at index `i`.

We initialize:

```text
end = last[s[i]]
```

As we process each character, we update:

```text
end = max(end, last[s[j]])
```

Therefore, `end` always represents the farthest last occurrence of any character encountered in the current partition.

We stop only after processing every index up to `end`.

Consequently, every character encountered has all its occurrences inside the partition.

Thus, no character can appear in another partition.

### Part B: The partition cannot end earlier

Suppose the algorithm has established a boundary `end`.

At least one character inside the current partition has its last occurrence at `end`.

Therefore, ending the partition before `end` would split that character's occurrences across multiple partitions.

That would violate the problem condition.

Hence, the earliest valid ending boundary is exactly the boundary discovered by greedy expansion.

By choosing the earliest possible valid ending boundary repeatedly, we maximize the number of partitions.

**Therefore, the greedy algorithm is optimal.**

---

# 9. Edge Cases

| Input | Expected output | Explanation |
|---|---|---|
| `"a"` | `[1]` | Single character |
| `"aaaa"` | `[4]` | All occurrences belong together |
| `"abcdef"` | `[1,1,1,1,1,1]` | Every character is unique |
| `"abac"` | `[3,1]` | First partition must include both occurrences of a |
| `"abab"` | `[4]` | Both a and b extend to the end |
| `"eccbbbbdec"` | `[10]` | Character dependencies connect the entire string |

### Important Observation

If all characters are unique, every character can form its own partition.

If a character appears near the beginning and again near the end, the partition must extend to include both occurrences.

---

# 10. Common Mistakes

### Mistake 1: Using first occurrence instead of last occurrence

We need the last occurrence because it tells us how far the partition must extend.

### Mistake 2: Not expanding the boundary

Incorrect:

```cpp
end = last[s[i] - 'a'];
```

And then directly ending the partition.

Why wrong?

Other characters inside the partition may have last occurrences beyond the initial boundary.

Correct:

```cpp
end = max(end, last[s[j] - 'a']);
```

### Mistake 3: Wrong partition length

Incorrect:

```cpp
ans.push_back(end - i);
```

Correct:

```cpp
ans.push_back(j - i);
```

Because `j` is one position beyond the ending index.

Equivalent expression:

```cpp
ans.push_back(end - i + 1);
```

Both are correct after the traversal completes.

### Mistake 4: Moving the next starting index incorrectly

Correct:

```cpp
i = j;
```

Because `j` already points to the next unprocessed position.

### Mistake 5: Confusing overlap with partition validity

The objective is not simply to split the string wherever characters change.

A partition is valid only when all occurrences of every character inside it are contained within that partition.

---

# 11. Complexity Analysis

Let `n` be the length of the string.

| Operation | Time Complexity |
|---|---|
| Build last occurrence array | O(n) |
| Greedy partition traversal | O(n) |
| Append partition lengths | O(n) overall |

**Total Time Complexity: O(n)**

Why is greedy traversal O(n)?

Because every character is processed exactly once across all partitions.

**Auxiliary Space Complexity: O(1)**

Reason:

- Last occurrence array has exactly 26 elements.
- The greedy variables use constant space.
- The output array is not counted as auxiliary space.

Including the output array, total additional storage is O(k), where `k` is the number of partitions, and `k <= n`.

---

# 12. Alternative Mental Model — Expanding Windows

Think of every partition as a window.

Initially:

```text
start = i
end = last occurrence of first character
```

As we move inside the window:

- A character may extend the window.
- Another character may extend it further.
- The window keeps expanding until all dependencies are satisfied.

Visual representation:

```text
Initial:

[a b a c b]
 ^
 start
     ^
     end (last occurrence of a)


After discovering b:

[a b a c b]
 ^       ^
 start   extended end
```

The partition closes only when the traversal reaches the final boundary.

This is why the algorithm is called **Greedy Boundary Expansion**.

---

# 13. Related Problems and Pattern Connections

| Problem | Main Pattern |
|---|---|
| LC 763 — Partition Labels | Last Occurrence + Greedy Expansion |
| LC 56 — Merge Intervals | Sorting + Interval Merging |
| LC 57 — Insert Interval | Interval Processing |
| LC 1288 — Remove Covered Intervals | Sorting + Maximum Ending Point |
| LC 435 — Non-overlapping Intervals | Greedy Interval Selection |

**Important distinction:**

LC 763 is not a conventional interval sorting problem.

We do not sort the characters or intervals. Instead, we use last occurrence information to dynamically determine partition boundaries.

---

# 14. Interview Questions to Test Your Understanding

1. Why do we store the last occurrence instead of the first occurrence of every character?

2. Why can the partition boundary increase while traversing the string?

3. What does the `end` variable represent at every point in the algorithm?

4. Why is `j - i` the correct partition length?

5. Why can we guarantee that every character belongs to only one partition?

6. What happens if every character in the string is unique?

7. What happens if the first and last characters are the same?

8. Why does the algorithm produce the maximum possible number of partitions?

9. Can this problem be solved in O(n) time without sorting? Explain.

10. Why is the auxiliary space O(1) even though we use an array?

---

# FINAL REVISION CHEAT SHEET

```text
LC 763 — PARTITION LABELS

PATTERN:
Greedy + Last Occurrence + Boundary Expansion

STEP 1:
Store the last occurrence of every character.

STEP 2:
Start a partition at index i.

STEP 3:
Initialize:
end = last[s[i]]

STEP 4:
Traverse while j <= end:

    end = max(end, last[s[j]])
    j++

STEP 5:
Partition length = j - i

STEP 6:
Start next partition:
i = j

COMPLEXITY:
Time  = O(n)
Space = O(1) auxiliary

CORE INTUITION:

Every character must remain inside one partition.
Whenever a character extends farther into the string,
expand the current partition boundary.

Close the partition only when all character dependencies
have been satisfied.
```

**ONE-LINE INTERVIEW EXPLANATION:**

"I precompute the last occurrence of every character. Then I greedily construct each partition by maintaining the farthest last occurrence of all characters encountered so far. Once my traversal reaches that boundary, the partition is complete and I move to the next one."

