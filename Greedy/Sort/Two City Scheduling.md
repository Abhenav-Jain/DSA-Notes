# LeetCode 1029 — Two City Scheduling

**Difficulty:** Medium | **Pattern:** Sort by Difference (Exchange Argument) | **Time:** O(n log n) | **Space:** O(log n)

---

### 🏷️ Tags

`Array` · `Greedy` · `Sorting`

---

### ⚡ 30-Second Recap

**Cheez yaad rakhne wali baat**

| Rule | Explanation |
|---|---|
| Har person ko A ya B city me bhejna hai | Exactly `n` log A me, `n` log B me (total 2n log) |
| Cost | `costs[i][0]` = A city ki cost, `costs[i][1]` = B city ki cost |
| Greedy | Har person ka relative cost nikaalo: `B - A` |
| Sort | Relative cost ke hisaab se sort karo (descending) |
| Decision | Pehle `n` logon ko A city me bhejo, baaki `n` ko B me |

**One-liner:**

"Jis person ko B me bhejne se A ke comparison me zyada extra cost lagti hai, usko A me bhejo."

---

### 📝 1. Problem Statement

Company `2n` logon ko interview ke liye bula rahi hai.

Har person ko exactly ek city me bhejna hai — City A ya City B.

Exactly `n` log City A me aur `n` log City B me jaane chahiye.

`costs[i] = [costA, costB]`

- `costs[i][0]` = Person i ko City A bhejne ki cost.
- `costs[i][1]` = Person i ko City B bhejne ki cost.

**Goal:** Minimum total cost nikaalo.

**Constraints:**
- `2 <= costs.length <= 100` (even)
- `1 <= costs[i][0], costs[i][1] <= 1000`

---

### 🧠 2. Core Intuition

Har person ke liye socho:

"Agar main isko A me bhejta hoon, toh B me bhejne ke comparison me kitna extra ya kam padega?"

Isliye relative cost nikaalte hain:

`relative = costB - costA`

- Agar `relative` bada positive hai → B me bhejna A ke comparison me kaafi mehnga hai → A better hai.
- Agar `relative` negative hai → B me bhejna comparatively sasta hai → B better hai.
- Agar `relative = 0` hai → Dono cities ki cost equal hai.

Isliye hum `B - A` ke according descending sort karte hain.

Jinka relative cost sabse bada hai, unko pehle A me bhejte hain.

**Final Decision:**
- Pehle `n` log → City A
- Baaki `n` log → City B

---

### 🔬 3. Proof (Exchange Argument)

Maan lo kisi optimal solution me do log `i` aur `j` hain:

- Person `i` ko B me bheja gaya.
- Person `j` ko A me bheja gaya.
- Lekin `(costB_i - costA_i) > (costB_j - costA_j)`.

Matlab Person `i` ko A me bhejna, Person `j` ke comparison me zyada beneficial tha.

Ab dono ko swap kar do:

- Person `i` → A
- Person `j` → B

**Old Cost:**

`costB_i + costA_j`

**New Cost:**

`costA_i + costB_j`

Difference:

`Old - New`

`= (costB_i + costA_j) - (costA_i + costB_j)`

`= (costB_i - costA_i) - (costB_j - costA_j)`

`> 0`

Matlab `New < Old`.

Swap karne se total cost kam ho gaya, jo original solution ke optimal hone ke against hai.

**Conclusion:**

Optimal solution me aisa pair nahi ho sakta.

Isliye relative cost ke descending order me pehle `n` logon ko A aur baaki ko B bhejna optimal hai.

---

### 💻 4. Solution (C++)

    class Solution {
    public:
        int twoCitySchedCost(vector<vector<int>>& costs) {
            int n = costs.size() / 2;

            // Relative cost = B - A (descending)
            sort(costs.begin(), costs.end(),
                 [](const vector<int>& a, const vector<int>& b) {
                     return (a[1] - a[0]) > (b[1] - b[0]);
                 });

            int total = 0;

            for (int i = 0; i < n; i++) {
                total += costs[i][0];  // City A
            }

            for (int i = n; i < 2 * n; i++) {
                total += costs[i][1];  // City B
            }

            return total;
        }
    };

---

### 🔍 5. Dry Run

**Example:**

`costs = [[10,20], [30,200], [400,50], [30,20]]`

Relative costs (`B - A`):

- Person 0: `20 - 10 = 10`
- Person 1: `200 - 30 = 170`
- Person 2: `50 - 400 = -350`
- Person 3: `20 - 30 = -10`

**Descending Sort:**

| Person | Cost A | Cost B | B - A |
|---|---:|---:|---:|
| Person 1 | 30 | 200 | 170 |
| Person 0 | 10 | 20 | 10 |
| Person 3 | 30 | 20 | -10 |
| Person 2 | 400 | 50 | -350 |

Ab:

- Pehle 2 log (`n = 2`) → City A → `30 + 10 = 40`
- Baaki 2 log → City B → `20 + 50 = 70`

**Total Cost = 40 + 70 = 110** ✅

---

### 🚫 6. Galat Greedy

**Galat soch:**

Har person ko uski individually sasti city me bhej do aur baad me adjust kar lena.

Ye kaam nahi karta kyunki exactly `n` log har city me bhejne ki constraint toot sakti hai.

Baad me adjustment karne par total cost zyada ho sakti hai.

---

### 💡 7. Kyun Ye Greedy Chalta Hai?

Har person ka relative cost batata hai ki us person ko A ke bajaye B me bhejne par kitna extra cost lagega.

Descending order me sabse bade relative costs ko A assign karna best hai.

Exchange argument prove karta hai ki agar smaller-difference person ko A aur larger-difference person ko B diya gaya ho, toh unhe swap karke total cost kam ki ja sakti hai.

---

### ⏱️ 8. Complexity

Let `N = costs.length` (`N = 2n`).

| Operation | Complexity |
|---|---|
| Sorting | O(N log N) |
| First loop | O(N) |
| Second loop | O(N) |
| Total Time | O(N log N) |
| Auxiliary Space | O(log N) |

**Note:** Sorting in-place hoti hai, lekin C++ `std::sort` typically O(log N) stack space use karta hai.

---

### ⚠️ 9. Common Mistakes

1. Relative cost `A - B` nikaalna — sign ulta ho jaata hai.
2. Ascending sort kar dena.
3. `n = costs.size()` lena — correct value `costs.size() / 2` hai.
4. Sort ke baad galat half ko A/B assign karna.
5. Absolute difference se sort karna — ye relative preference preserve nahi karta.

---

### 🧪 10. Edge Cases

1. **Sab logon ke liye A sasta:** Exactly `n` log A me assign honge, baaki B me.
2. **Sab logon ke liye B sasta:** Relative costs negative honge; exactly `n` log A aur baaki B me jayenge.
3. **Equal relative costs:** In logon ko interchange karne se total cost par koi farq nahi padega.
4. **Minimum size (2 people):** Ek person A aur ek person B me jayega.

---

### 🔗 11. Related Problems

| Problem | Concept |
|---|---|
| 1029. Two City Scheduling | Sort by Difference |
| 870. Advantage Shuffle | Greedy Matching after Sort |
| 455. Assign Cookies | Greedy Assignment |
| 881. Boats to Save People | Sort + Two Pointers |
| 1383. Maximum Performance of a Team | Sort + Heap |

---

### 📋 12. Tracker Entry

| Column | Entry |
|---|---|
| Greedy Choice | Sort by `(costB - costA)` descending, first n → A, remaining n → B |
| Wrong Greedy | Har person ko individually sasti city me bhejna |
| Proof | Exchange Argument on Relative Cost |

---

### 🎯 13. Interview Talking Points

1. "Main har person ka relative cost `(B - A)` calculate karta hoon."
2. "Jiska `B - A` sabse bada hai, usko A me bhejna sabse beneficial hai."
3. "Descending sort karke pehle `n` log A me aur baaki `n` log B me bhejunga."
4. "Exchange argument se prove hota hai ki ye assignment optimal hai."

---

### ✅ 14. Final Revision Checklist

- [ ] Relative cost = `B - A`
- [ ] Descending sort
- [ ] Pehle `n` → `costs[i][0]` (City A)
- [ ] Baaki `n` → `costs[i][1]` (City B)
- [ ] Exchange argument samajh aaya
- [ ] Dry run khud kar sakta hoon
- [ ] C++ implementation independently likh sakta hoon

---

### 🧠 Memory Hook

🎯 **"B minus A. Bada positive → A me bhejo. Sort karke pehle aadhe A, baaki B."**
