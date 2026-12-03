# 🚣 LeetCode 881 — Boats to Save People

> **Difficulty:** Medium  |  **Pattern:** Sort + Two Pointers (Heaviest with Lightest)  |  **Time:** O(n log n)  |  **Space:** O(1)

---

## 🏷️ Tags

`Array` · `Greedy` · `Sorting` · `Two Pointers` · `Counting Sort (alt)`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Rule | Ek boat me **at most 2 log**, aur unka total weight `<= limit` |
| Goal | Minimum boats |
| Greedy | **Sort karo.** Sabse bhaari (`j`) ko sabse halke (`i`) ke saath bithane ki koshish karo |
| Agar fit ho | Dono ek boat me (`i++`, `j--`) |
| Agar fit nahi | Bhaari akela (`j--`). Koi aur uske saath fit hi nahi hoga |
| Boats | **Har iteration me ek boat** (`cnt++`) |
| Loop | `while (i <= j)` |
| ⚠️ Zaroori shart | "At most 2 log" na hota to yeh **bin packing** ban jaata (NP-hard) |

**One-liner:** *"Sabse bhaari ko dekho: sabse halka uske saath fit ho gaya to dono jaao, nahi to bhaari akela jaao."*

---

## 📝 1. Problem Statement

`people[i]` = `i`-th insaan ka weight. Infinite boats hain, har boat ki weight limit `limit` hai. Ek boat me **ek saath maximum 2 log** baith sakte hain, aur unka **total weight `<= limit`** hona chahiye.

Sabko bachane ke liye **minimum boats** return karo.

**Constraints:** `1 <= people.length <= 5 × 10⁴`, `1 <= people[i] <= limit <= 3 × 10⁴`

### Examples

| `people` | `limit` | Output | Explanation |
|---|---|---|---|
| `[1,2]` | 3 | 1 | `(1,2)` ek boat me |
| `[3,2,2,1]` | 3 | 3 | `(1,2)`, `(2)`, `(3)` |
| `[3,5,3,4]` | 5 | 4 | Koi pair fit nahi hota, sab akele |

---

## 🧠 2. Core Intuition

### Sabse mushkil insaan kaun?

**Sabse bhaari** insaan ko bithana sabse mushkil hai. Pehle usi ka faisla karo.

Do hi possibility hain:

| Case | Matlab |
|---|---|
| **Sabse halka bhi uske saath fit nahi hota** (`lightest + heaviest > limit`) | Toh koi aur bhi fit nahi hoga (baaki sab halke se bhaari hain). **Bhaari akela jaayega.** |
| **Sabse halka fit hota hai** (`lightest + heaviest <= limit`) | Dono ko ek boat me daal do. |

### Sabse halka hi kyun, koi aur kyun nahi?

Sabse halka insaan **sabse zyada logon ke saath fit ho sakta hai**, to wo sabse "flexible" hai. Agar wo bhaari ke saath fit hai to use bhaari ke saath bhej dena **koi nuksan nahi karta**. Aur agar wo bhi fit nahi hota to bhaari ke liye koi partner hai hi nahi.

### Two pointers

```
sorted:   [ 1,  2,  2,  3 ]
            i           j
         lightest    heaviest
```

- `i` halke ki taraf (left), `j` bhaari ki taraf (right).
- **Har iteration me ek boat.** `j` hamesha ghat'ta hai (bhaari chadh gaya). `i` tabhi badhta hai jab halka bhi saath gaya.

---

## 🔬 3. Proof: Exchange Argument

Maan lo `H` sabse bhaari hai aur `L` sabse halka (`L ≠ H`).

**Case 1: `L + H > limit`**
Baaki sab logon ka weight `>= L`, to `X + H >= L + H > limit` har `X` ke liye. Koi bhi `H` ke saath fit nahi hota. `H` ko akela jaana hi padega. ✅

**Case 2: `L + H <= limit`**
Claim: koi optimal solution hai jisme `H` aur `L` ek hi boat me hain.

Kisi optimal solution me maan lo `H` boat me `X` ke saath (ya akela) hai, aur `L` boat me `Y` ke saath (ya akela).

- Agar dono pehle se saath hain, kaam khatam.
- Warna dono boats ko is tarah badlo: **`(H, L)`** aur **`(X, Y)`**.
  - `(H, L)`: `L + H <= limit` (given). ✓
  - `(X, Y)`: `Y <= H` (kyunki `H` sabse bhaari hai), to `X + Y <= X + H <= limit` (kyunki `(H, X)` pehle valid tha). ✓
  - Boats ki ginti **same** rahi.
- Agar `H` ya `L` akela tha, to bhi `(H, L)` banane se boats ki ginti **badhti nahi**.

Isliye greedy pairing optimal hai. ✅

---

## 💻 4. Solution: Sort + Two Pointers (aapka version)

```cpp
class Solution {
public:
    int numRescueBoats(vector<int>& people, int limit) {
        sort(people.begin(), people.end());
        int i = 0;                                   // sabse halka
        int j = people.size() - 1;                   // sabse bhaari
        int cnt = 0;
        while (i <= j) {
            if (people[i] + people[j] <= limit) {
                i++;                                 // halka bhi chadh gaya
                j--;
            } else {
                j--;                                 // bhaari akela
            }
            cnt++;                                   // har iteration me ek boat
        }
        return cnt;
    }
};
```

### ✅ Kya achha hai

- **`cnt++` dono branches ke baahar**, kyunki har iteration me ek boat lagti hai.
- **`i <= j` (strict `<` nahi):** jab `i == j`, ek akela insaan bacha hai, use bhi ek boat chahiye. 
- `i == j` pe `people[i] + people[j]` (ek hi insaan ko do baar jodna) `<= limit` ho sakta hai. Tab `i++`, `j--` se `i > j` ho jaata hai, aur ek boat gini jaati hai. Agar nahi hota to `j--` aur ek boat. Dono me **ek hi boat** lagti hai, jo sahi hai.

---

## 🔍 5. Dry Runs

### Example 1: `people = [1,2]`, `limit = 3` → `1`

Sorted: `[1, 2]`

| `i` | `j` | `people[i] + people[j]` | `<= 3`? | Action | `cnt` |
|---|---|---|---|---|---|
| 0 | 1 | 3 | Haan | `i=1`, `j=0` | 1 |
| | | | | `i > j`, loop khatam | **1** ✅ |

### Example 2: `people = [3,2,2,1]`, `limit = 3` → `3`

Sorted: `[1, 2, 2, 3]`

| `i` | `j` | `people[i] + people[j]` | `<= 3`? | Action | `cnt` |
|---|---|---|---|---|---|
| 0 | 3 | 1 + 3 = 4 | Nahi | `3` akela, `j=2` | 1 |
| 0 | 2 | 1 + 2 = 3 | Haan | `(1,2)` saath, `i=1`, `j=1` | 2 |
| 1 | 1 | 2 + 2 = 4 | Nahi | `2` akela, `j=0` | 3 |
| | | | | `i > j`, khatam | **3** ✅ |

### Example 3: `people = [3,5,3,4]`, `limit = 5` → `4`

Sorted: `[3, 3, 4, 5]`

| `i` | `j` | `people[i] + people[j]` | `<= 5`? | Action | `cnt` |
|---|---|---|---|---|---|
| 0 | 3 | 3 + 5 = 8 | Nahi | `5` akela | 1 |
| 0 | 2 | 3 + 4 = 7 | Nahi | `4` akela | 2 |
| 0 | 1 | 3 + 3 = 6 | Nahi | `3` akela | 3 |
| 0 | 0 | 3 + 3 = 6 | Nahi | `3` akela | 4 |

Answer = **4** ✅

---

## 🚫 6. Galat Greedy: Do Sabse Halke Ko Pair Karna

Counter-example: `people = [1, 1, 5, 5]`, `limit = 6`

| Strategy | Boats |
|---|---|
| **Heaviest + lightest (sahi):** `(1,5)`, `(1,5)` | **2** ✅ |
| Do sabse halke saath: `(1,1)`, `(5)`, `(5)` | 3 ❌ |

Halke logon ko aapas me jodna unki flexibility **barbaad** karta hai. Wo bhaari logon ke saath bithaye jaane chahiye jinhe partner mushkil se milta hai.

---

## ⚠️ 7. Yeh Greedy Kyun Chalta Hai? ("At most 2" ki shart)

Agar boat me **kitne bhi log** baith sakte (jab tak weight `<= limit`), to yeh **Bin Packing** ban jaata, jo **NP-hard** hai aur is tarah ka simple greedy optimal nahi hota. "Sirf 2 log" ki shart ne problem ko aasan bana diya, kyunki ab sirf **pairing** decide karni hai.

> 💡 **Lesson:** Greedy ka proof hamesha **problem ki shartein** use karta hai. Shart badli, to greedy toot sakta hai.

---

## 🚀 8. Bonus: Counting Sort (O(n + limit))

`people[i] <= limit <= 3×10⁴`, to sort ki jagah **count array** use kar sakte ho. Do pointers ab **weights** par chalte hain.

```cpp
int numRescueBoats(vector<int>& people, int limit) {
    vector<int> cnt(limit + 1, 0);
    for (int p : people) cnt[p]++;

    int lo = 1, hi = limit, boats = 0;
    while (true) {
        while (lo <= limit && cnt[lo] == 0) lo++;      // sabse halka bacha hua weight
        while (hi >= 1 && cnt[hi] == 0) hi--;          // sabse bhaari bacha hua weight
        if (lo > hi) break;                            // koi bacha nahi
        boats++;
        cnt[hi]--;                                     // bhaari chadha
        if (lo + hi <= limit && cnt[lo] > 0) {
            cnt[lo]--;                                 // halka bhi chadha
        }
    }
    return boats;
}
```

**`lo == hi` ka case:** Pehle `cnt[hi]--` hota hai. Phir `cnt[lo] > 0` tabhi hoga jab us weight ka **doosra** insaan bacha ho (aur `2·lo <= limit` ho). Ek hi insaan ko do baar nahi gina jaata. ✅

| | Sort + two pointers | Counting sort |
|---|---|---|
| Time | O(n log n) | O(n + limit) |
| Space | O(1) | O(limit) |
| Simple | ✅ | Thoda trick |

---

## ⏱️ 9. Complexity

| Approach | Time | Space |
|---|---|---|
| Sort + two pointers (aapka) | O(n log n) | O(1) (in-place sort) |
| Counting sort | O(n + limit) | O(limit) |

Two-pointer loop khud O(n) hai. Sort ki wajah se overall O(n log n).

---

## ⚠️ 10. Common Mistakes

1. **Sort karna bhool jaana.** Two pointers sorted array pe hi chalte hain.
2. **`while (i < j)` likhna.** `i == j` pe bacha hua akela insaan gina nahi jaata, answer 1 kam aata hai.
3. **`cnt++` ko sirf `else` me ya sirf `if` me rakhna.** Har iteration me ek boat lagti hai.
4. **`i++` aur `j--` dono ek saath na karna** jab fit ho (ya galat pointer badhana).
5. **Do halke logon ko pair karne ki koshish.** Heaviest + lightest hi sahi hai.
6. **"3 log ek boat me" socha.** Max 2.
7. **Bhaari ke liye "best fit" partner dhundne ki koshish.** Zarurat nahi, lightest hi kaafi hai.
8. **`people[i] > limit`** ki chinta (is problem me guarantee hai `people[i] <= limit`, har insaan akela ja sakta hai).

---

## 🧪 11. Edge Cases Checklist

- [ ] Ek hi insaan → `1`
- [ ] Sab ka weight `limit` ke barabar → har koi akela, `n` boats
- [ ] Sab ka weight `<= limit / 2` → `ceil(n / 2)` boats
- [ ] Odd ginti ke log
- [ ] Do sabse bhaari log pair nahi ho paate
- [ ] Sab same weight
- [ ] `i == j` pe bacha hua akela insaan
- [ ] `n = 5×10⁴`, `limit = 3×10⁴`

---

## 🔗 12. Related Problems

| Problem | Link in concept |
|---|---|
| **1877. Minimize Maximum Pair Sum in Array** | Sort, sabse halke ko sabse bhaari se pair karo |
| **948. Bag of Tokens** | Sort + two pointers greedy (kab power kharch, kab score) |
| **826. Most Profit Assigning Work** | Sort + two pointers |
| **1710. Maximum Units on a Truck** | Sort + greedy |
| **455. Assign Cookies** | Sort + two pointers matching |
| **2037. Minimum Moves to Seat Everyone** | Sort + pairing |
| **167. Two Sum II** | Sorted array pe two pointers |
| **11. Container With Most Water** | Do pointers, kaun sa side move karna hai (greedy) |

---

## 📋 13. Tracker ke liye Ready-to-Paste Entries (Problem #2)

| Column | Entry |
|---|---|
| **Greedy choice (1 line)** | Sort, then try to pair the heaviest person with the lightest one; if they do not fit, the heaviest goes alone. |
| **Wrong greedy / counter-example** | Pairing the two lightest people: `[1,1,5,5]`, `limit = 6` gives 3 boats, but `(1,5)` and `(1,5)` gives 2. |
| **Proof sketch (exchange argument)** | If the lightest cannot fit with the heaviest, nobody can. If it fits, any optimal answer with `(H, X)` and `(L, Y)` can become `(H, L)` and `(X, Y)`, since `X + Y <= X + H <= limit`. |

---

## 🎯 14. Interview Talking Points

1. *"Boat me max 2 log hain, to sirf pairing decide karni hai."*
2. *"Sort karke sabse bhaari ko sabse halke ke saath bithane ki koshish karta hu. Fit ho to dono jaate hain, nahi to bhaari akela."*
3. *"Agar halka bhi bhaari ke saath fit nahi hota to koi aur bhi nahi hoga, isliye bhaari akela jaana padta hai."*
4. *"Proof: `(H, X)` aur `(L, Y)` ko `(H, L)` aur `(X, Y)` se badal sakte hain, kyunki `X + Y <= X + H <= limit`. Boats ki ginti same rehti hai."*
5. *"Time O(n log n), space O(1). Weights `<= 3×10⁴` hain, to counting sort se O(n + limit) bhi."*
6. *"Agar max 2 ki shart na hoti to yeh bin packing hota, jisme yeh greedy optimal nahi hota."*

---

## ✅ 15. Final Revision Checklist

- [ ] Sort karo, `i` = halka, `j` = bhaari
- [ ] Fit ho to `i++, j--`, warna sirf `j--`; **har iteration me `cnt++`**
- [ ] Loop `i <= j` (`<` nahi)
- [ ] Exchange argument ka reason samajh aaya
- [ ] Galat greedy (do halke pair) ka counter-example yaad hai
- [ ] "At most 2" ki shart kyun zaroori hai
- [ ] Dry run `[3,2,2,1]`, `limit = 3` → `3` bina dekhe kar sakta hu

> **Memory hook:** 🚣 *"Bhaari ko dekho. Halka fit ho to dono jaao, warna bhaari akela. Har round me ek boat."*
