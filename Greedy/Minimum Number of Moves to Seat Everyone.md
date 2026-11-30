# 🪑 LeetCode 2037 — Minimum Number of Moves to Seat Everyone

> **Difficulty:** Easy  |  **Pattern:** Sort Both + Greedy Pairing (Matching on a Line)  |  **Time:** O(n log n)  |  **Space:** O(1)

---

## 🏷️ Tags

`Array` · `Sorting` · `Greedy` · `Counting Sort` · `Matching` · `Exchange Argument`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Problem | `n` seats aur `n` students ek line pe. Har student ko ek alag seat chahiye. 1 move = student ko ±1 position hilana |
| Greedy | **Dono arrays sort karo**, `i`-th chhote student ko `i`-th chhoti seat do |
| Answer | `Σ |students[i] − seats[i]|` (sorted order me) |
| Kyun sahi | Crossing matching kabhi behtar nahi hoti (exchange argument) |
| ⚠️ Trap | Sirf ek array sort karna ya bina sort kiye index-wise match karna **galat** |
| Time | O(n log n) |
| Bonus | Values chhoti (`≤ 100`) hain, to **counting/prefix balance** se O(n + 100) |

**One-liner:** *"Line pe matching: chhote ko chhote se, bade ko bade se. Dono ko sort karo, doori jodo."*

---

## 📝 1. Problem Statement

Ek line (number line) pe `n` seats hain aur `n` students hain. Arrays `seats` aur `students` diye hain:

- `seats[i]` = `i`-th seat ki position
- `students[j]` = `j`-th student ki position

Ek **move** me tum kisi student ki position ko `+1` ya `-1` kar sakte ho. Har student ko **alag seat** pe baithana hai. **Minimum total moves** return karo.

Ek hi position pe **kai seats ya kai students** ho sakte hain.

**Constraints:** `n == seats.length == students.length`, `1 <= n <= 100`, `1 <= seats[i], students[j] <= 100`

### Examples

| `seats` | `students` | Output | Matching (sorted) |
|---|---|---|---|
| `[3,1,5]` | `[2,7,4]` | 4 | seats `[1,3,5]`, students `[2,4,7]` → `1+1+2` |
| `[4,1,5,9]` | `[1,3,2,6]` | 7 | seats `[1,4,5,9]`, students `[1,2,3,6]` → `0+2+2+3` |
| `[2,2,6,6]` | `[1,3,2,6]` | 4 | seats `[2,2,6,6]`, students `[1,2,3,6]` → `1+0+3+0` |

---

## 🧠 2. Core Intuition

### Yeh ek "matching on a line" problem hai

Har student ko ek seat assign karni hai aur total doori minimize karni hai. Number line pe:

```
Seats:     1       3       5
Students:      2       4           7

Sorted matching:  2→1  (1),  4→3  (1),  7→5  (2)   → total 4
```

### Greedy: sorted order me pair karo

Dono ko sort karo, phir `i`-th student ↔ `i`-th seat.

**Seedha intuition:** Sabse left wala student sabse left wali seat ke paas hi baithna chahiye. Agar wo kisi door ki seat le legaa, to kisi aur ko "cross" karke jaana padega, jo extra kharcha hai.

### 🔬 Proof: Exchange Argument (crossing kabhi faydemand nahi)

Maan lo do seats `s1 ≤ s2` aur do students `t1 ≤ t2` hain. Do tarike hain:

- **Sorted (no crossing):** `s1 ↔ t1`, `s2 ↔ t2`. Cost = `|s1 − t1| + |s2 − t2|`
- **Crossed:** `s1 ↔ t2`, `s2 ↔ t1`. Cost = `|s1 − t2| + |s2 − t1|`

**Claim:** `|s1 − t1| + |s2 − t2| ≤ |s1 − t2| + |s2 − t1|`

Number check:

```
seats: 1, 10     students: 2, 9
Sorted : |1-2| + |10-9| = 1 + 1  = 2
Crossed: |1-9| + |10-2| = 8 + 8  = 16
```

Doori ka function (`|x|`) **convex** hota hai, isliye uncrossing se cost **kabhi badhta nahi**. Kisi bhi optimal matching me jahan crossing ho, use swap karke sorted version bana sakte ho bina cost badhaye. Isliye **sorted matching optimal hai**. ✅

---

## 💻 3. Solution: Sort + Sum of Abs Differences (aapka version)

```cpp
class Solution {
public:
    int minMovesToSeat(vector<int>& seats, vector<int>& students) {
        sort(seats.begin(), seats.end());
        sort(students.begin(), students.end());
        int moves = 0;
        int n = students.size();
        for (int i = 0; i < n; i++) {
            moves += (abs(students[i] - seats[i]));
        }
        return moves;
    }
};
```

### ✅ Kya achha hai

- Dono arrays sort kiye (zaroori).
- `abs` se direction ki parwah nahi (student seat ke left ho ya right).
- Total max: `100 × 99 = 9900`, `int` me safe.

### 📌 Note

`sort` **input arrays ko modify** karta hai (in-place). Is problem me koi dikkat nahi. Agar original order chahiye ho to copy pe sort karo.

---

## 🔍 4. Dry Runs

### Example 1: `seats = [3,1,5]`, `students = [2,7,4]` → `4`

| Step | Detail |
|---|---|
| Sort seats | `[1, 3, 5]` |
| Sort students | `[2, 4, 7]` |

| `i` | `students[i]` | `seats[i]` | `|diff|` | `moves` |
|---|---|---|---|---|
| 0 | 2 | 1 | 1 | 1 |
| 1 | 4 | 3 | 1 | 2 |
| 2 | 7 | 5 | 2 | **4** |

Answer = **4** ✅

### Example 2: `seats = [4,1,5,9]`, `students = [1,3,2,6]` → `7`

Sorted: seats `[1,4,5,9]`, students `[1,2,3,6]`

| `i` | `students[i]` | `seats[i]` | `|diff|` | `moves` |
|---|---|---|---|---|
| 0 | 1 | 1 | 0 | 0 |
| 1 | 2 | 4 | 2 | 2 |
| 2 | 3 | 5 | 2 | 4 |
| 3 | 6 | 9 | 3 | **7** |

Answer = **7** ✅

### Example 3 (duplicates): `seats = [2,2,6,6]`, `students = [1,3,2,6]` → `4`

Sorted: seats `[2,2,6,6]`, students `[1,2,3,6]`

| `i` | `students[i]` | `seats[i]` | `|diff|` | `moves` |
|---|---|---|---|---|
| 0 | 1 | 2 | 1 | 1 |
| 1 | 2 | 2 | 0 | 1 |
| 2 | 3 | 6 | 3 | 4 |
| 3 | 6 | 6 | 0 | **4** |

Answer = **4** ✅

---

## 🚀 5. Bonus: Counting / Prefix Balance (O(n + range))

Values chhoti hain (`≤ 100`), to **sort ki zarurat nahi**.

### Idea: Har "edge" pe kitne log guzarenge?

Number line ko positions `1, 2, ..., 100` maano. Position `p` aur `p+1` ke beech ke edge se **kitne students ko guzarna padega**, wo hai:

```
balance(p) = (p tak ki seats) − (p tak ke students)
```

Agar `balance = +2`, to 2 seats aage khaali hain jinke liye 2 students ko **right** jaana padega. Agar `-2`, to 2 students ko **left** jaana padega. Dono me us edge se `|balance|` log guzarenge, har ek ka **1 move** lagega.

```
Total moves = Σ |balance(p)|   (p = 1..100)
```

```cpp
int minMovesToSeat(vector<int>& seats, vector<int>& students) {
    vector<int> diff(101, 0);                       // positions 1..100
    for (int s : seats)    diff[s]++;               // seat: +1
    for (int t : students) diff[t]--;               // student: -1
    int bal = 0, moves = 0;
    for (int p = 1; p <= 100; p++) {
        bal += diff[p];                             // ab tak seats - students
        moves += abs(bal);                          // is edge se guzarne wale log
    }
    return moves;
}
```

### 🔍 Dry Run (Example 1): seats `{1,3,5}`, students `{2,4,7}`

| Position `p` | `diff[p]` | `bal` | `|bal|` | `moves` |
|---|---|---|---|---|
| 1 | +1 (seat) | 1 | 1 | 1 |
| 2 | −1 (student) | 0 | 0 | 1 |
| 3 | +1 | 1 | 1 | 2 |
| 4 | −1 | 0 | 0 | 2 |
| 5 | +1 | 1 | 1 | 3 |
| 6 | 0 | 1 | 1 | 4 |
| 7 | −1 | 0 | 0 | 4 |
| 8..100 | 0 | 0 | 0 | **4** |

Answer = **4** ✅ (sorted-pairing jaisa hi)

| | Sort + pair | Counting / balance |
|---|---|---|
| Time | O(n log n) | O(n + 100) |
| Space | O(1) | O(range) |
| Works when | Hamesha | Values ki range chhoti ho |

---

## ⏱️ 6. Complexity

| Approach | Time | Space |
|---|---|---|
| Sort + pair (aapka) | O(n log n) | O(1) (in-place sort) |
| Counting / prefix balance | O(n + R), `R = 100` | O(R) |

---

## ⚠️ 7. Common Mistakes

1. **Sirf ek array sort karna.** Dono sort karna zaruri hai.
2. **Bina sort kiye `i`-th se `i`-th match karna.** Galat, kyunki original order random hai.
3. **Hungarian algorithm / DP sochna.** Overkill hai, line pe sorted matching hi optimal.
4. **`abs` bhoolna.** Negative difference se total ghat jaata hai.
5. **Input arrays modify hone ki parwah na karna** (agar baad me original order chahiye ho).
6. **Duplicate positions se ghabrana.** Sort ke baad woh apne aap sahi pair ho jaate hain.
7. **Seats aur students ki count alag samajhna.** Dono hamesha barabar (`n`) hote hain.

---

## 🧪 8. Edge Cases Checklist

- [ ] `n = 1` → `|student − seat|`
- [ ] Sab students pehle se seats pe → `0`
- [ ] Sab students ek hi position pe, seats alag-alag
- [ ] Sab seats ek hi position pe, students alag-alag
- [ ] Duplicate seats aur duplicate students (Example 3)
- [ ] Already sorted inputs
- [ ] Reverse sorted inputs
- [ ] Max values (`100`)

---

## 🔗 9. Related Problems

| Problem | Link in concept |
|---|---|
| **455. Assign Cookies** | Sort + greedy pairing |
| **561. Array Partition** | Sort + pair adjacent |
| **462. Minimum Moves to Equal Array Elements II** | Sab ko **median** pe laao, absolute differences ka sum |
| **1029. Two City Scheduling** | Sort by difference + greedy |
| **1685. Sum of Absolute Differences in a Sorted Array** | Absolute differences ka efficient sum |
| **1710. Maximum Units on a Truck** | Sort + greedy |
| **1578. Minimum Time to Make Rope Colorful** | Greedy, group-wise |

> 💡 **Pattern:** "Do groups ko ek line pe match karo, total doori minimize karo" → **dono sort karo aur index-wise match karo**.

---

## 🎯 10. Interview Talking Points

1. *"Yeh line pe matching problem hai. Chhote student ko chhoti seat deni chahiye."*
2. *"Dono arrays sort karke `i`-th student ko `i`-th seat dunga, aur absolute differences ka sum nikalunga."*
3. *"Proof: do crossing pairs ko swap karke uncross karne se cost kam hi hota hai, badhta nahi (|x| convex hai)."*
4. *"Time O(n log n), space O(1)."*
5. *"Values `≤ 100` hain, to counting se O(n + 100) bhi ho sakta hai: har position pe prefix balance ka absolute value jodo."*

---

## ✅ 11. Final Revision Checklist

- [ ] Dono arrays sort
- [ ] `i`-th student ↔ `i`-th seat
- [ ] Sum of `abs` differences
- [ ] Exchange argument ka reason samajh aaya
- [ ] Counting/prefix balance alternative yaad hai
- [ ] Dry run `[3,1,5]`, `[2,7,4]` → `4` bina dekhe kar sakta hu

> **Memory hook:** 🪑 *"Line pe matching: dono sort, chhote ko chhote se. Doori ka sum hi answer."*
