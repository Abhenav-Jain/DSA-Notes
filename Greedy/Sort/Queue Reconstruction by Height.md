# 🧍 LeetCode 406 — Queue Reconstruction by Height

> **Difficulty:** Medium  |  **Pattern:** Greedy Sort + Insertion (Tall First)  |  **Time:** O(n²)  |  **Space:** O(n)

---

## 🏷️ Tags

`Array` · `Greedy` · `Sorting` · `Insertion` · `Tie-Break Sorting` · `Fenwick Tree (alt)`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Input | `people[i] = [h, k]`: height `h`, aur `k` = apne **aage** kitne log **`h` ya usse lambe** hain |
| Key insight | Kisi ka `k` sirf **lambe ya barabar** logon ko gintaa hai. **Chhote log uske liye invisible** hain |
| Greedy | **Height descending** sort karo, ties me **`k` ascending** |
| Build | Har person ko result me **index `k`** par insert karo |
| Kyun | Insert ke waqt result me sirf `>= h` wale log hote hain, to index `k` ka matlab exactly `k` log aage |
| Time | O(n²) (insert ki wajah se), `n ≤ 2000` to theek |
| ⚠️ Tie-break | Same height me **`k` ascending**, warna insert index out of range |

**One-liner:** *"Lambe pehle lagao. Chhote log lambe logon ki ginti ko kabhi nahi bigaadte, isliye baad me unhe index `k` par ghusa do."*

---

## 📝 1. Problem Statement

Ek queue ke logon ki list `people` hai. `people[i] = [h_i, k_i]` ka matlab:

- `h_i` = us insaan ki height
- `k_i` = us insaan ke **aage** wale logon me se kitne ki height **`>= h_i`** hai

Queue ko reconstruct karke return karo (jis order me log khade hain). Input aisa hai ki valid queue hamesha exist karti hai.

**Constraints:** `1 <= people.length <= 2000`, `0 <= h_i <= 10⁶`, `0 <= k_i < people.length`

### Examples

| `people` | Output |
|---|---|
| `[[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]` | `[[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]` |
| `[[6,0],[5,0],[4,0],[3,2],[2,2],[1,4]]` | `[[4,0],[5,0],[2,2],[3,2],[1,4],[6,0]]` |

**Example 1 ka check:** Output me `[4,4]` ke aage `[5,0],[7,0],[5,2],[6,1]` hain. Sab ki height `>= 4`, to 4 log ✅. `[6,1]` ke aage `[5,0],[7,0],[5,2]` hain; unme se sirf `[7,0]` `>= 6` hai, to 1 ✅.

---

## 🧠 2. Core Intuition

### Sabse important observation

> Kisi insaan ka `k` **sirf utne hi log** ginta hai jo uske jitne **ya usse lambe** hain.
> **Chhote log uske liye maayne nahi rakhte.**

To agar tum **lambe logon ko pehle** queue me bitha do, aur baad me chhote log kahin bhi ghusao, to **lambe logon ki `k` condition kabhi nahi bigadti** (kyunki unke liye chhote log "invisible" hain).

### Chhote se shuru karoge to?

Agar chhote logon ko pehle rakho, to baad me lambe log aake unke aage ghus jaate hain aur unka count badal dete hain. Matlab chhote ke liye jo position pehle sahi lagi thi wo baad me galat ho jaati hai.

### Insertion ka logic

Descending height me process karte waqt, jab tum `[h, k]` ko insert karte ho:

- Result me **abhi sirf wo log hain jo `h` se lambe ya barabar hain** (kyunki chhote abhi aaye hi nahi).
- Index `k` par insert karne ka matlab: uske aage **exactly `k` log, sab `>= h`** ✅

Baad me jo log aayenge (chhote), unke insert hone se `[h, k]` ke aage ka count **`>= h` wale logon ka** nahi badlega, bhale unki position shift ho jaaye.

---

## 🔬 3. Tie-Break Kyun Zaroori Hai?

Same height wale logon me **`k` ascending** order me process karna zaroori hai.

**Galat tie-break (`k` descending) ka example:** `people = [[7,0],[7,1]]`

| Order | Process |
|---|---|
| `[7,1]` pehle | Khaali result me **index 1** par insert → **out of range** (UB!) ❌ |
| `[7,0]` pehle (sahi) | Index 0 par insert → `[[7,0]]`. Phir `[7,1]` index 1 par → `[[7,0],[7,1]]` ✅ |

Same height me jiska `k` chhota hai wo queue me **aage** khada hota hai. Use pehle insert karna hi logical hai.

---

## 🔬 4. Proof Sketch (Exchange / Invariant)

**Invariant:** Har step ke baad result me jo log hain, unme se har ek ka `k` **sahi** hai (sirf result ke andar ke logon ke hisaab se).

- **Shuruat:** khaali, trivially sahi.
- **Naya `[h, k]` insert (sab existing log `>= h`):** index `k` par insert karne se uske aage exactly `k` log, sab `>= h`. ✅
- **Existing logon ka count:** Naya insert hua insaan `h` height ka hai. Existing log `[h', k']` ke liye `h' >= h`. Agar naya insaan unke **aage** gaya, to wo `h'` se **chhota ya barabar** hai.
  - **Strictly chhota:** `h < h'` to wo `[h', k']` ke count me nahi aata. ✅
  - **Barabar:** `h == h'`. Tie-break (`k` ascending) ki wajah se `k > k'`. Naya insaan index `k > k'` par jaata hai, to wo `[h', k']` ke **peeche** hi hoga, aage nahi. ✅

Isliye invariant bana rehta hai, aur ant me poori queue valid hoti hai. ✅

---

## 💻 5. Solution: Sort + Insert (aapka version)

```cpp
class Solution {
public:
    vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
        int n = people.size();
        auto lambda = [](vector<int>& vec1, vector<int>& vec2) {
            if (vec1[0] == vec2[0]) {
                return vec1[1] < vec2[1];          // same height: k ascending
            } else {
                return vec1[0] > vec2[0];          // height descending
            }
        };
        sort(people.begin(), people.end(), lambda);
        vector<vector<int>> result;
        for (int i = 0; i < n; i++) {
            int idx = people[i][1];
            result.insert(result.begin() + idx, people[i]);   // index k par ghusao
        }
        return result;
    }
};
```

### ✅ Kya achha hai

- Sort key aur tie-break bilkul sahi (`height` descending, `k` ascending).
- `insert(begin() + idx, ...)` se person seedha index `k` par jaata hai.
- Problem guarantee deti hai ki valid queue hai, to `idx <= result.size()` hamesha rehta hai.

### 📌 Chhoti suggestion

Comparator me **`const` references**: `const vector<int>& vec1, const vector<int>& vec2`. Aapka non-const version LeetCode pe chal jaata hai, par standard ke hisaab se const refs hone chahiye.

---

## 🔍 6. Dry Run: `[[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]`

**Sort (height desc, `k` asc):**
`[7,0], [7,1], [6,1], [5,0], [5,2], [4,4]`

| Step | Person `[h,k]` | Insert index `k` | `result` (baad me) |
|---|---|---|---|
| 1 | `[7,0]` | 0 | `[7,0]` |
| 2 | `[7,1]` | 1 | `[7,0], [7,1]` |
| 3 | `[6,1]` | 1 | `[7,0], [6,1], [7,1]` |
| 4 | `[5,0]` | 0 | `[5,0], [7,0], [6,1], [7,1]` |
| 5 | `[5,2]` | 2 | `[5,0], [7,0], [5,2], [6,1], [7,1]` |
| 6 | `[4,4]` | 4 | `[5,0], [7,0], [5,2], [6,1], [4,4], [7,1]` |

Answer = **`[[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]`** ✅

> 💡 Step 3: `[6,1]` ko index 1 par daala. Us waqt result me sirf `[7,0],[7,1]` the (dono `>= 6`). Uske aage ek (`[7,0]`) ✅. Step 4 me `[5,0]` index 0 par aaya aur sabko ek jagah peeche dhakel diya, par `[6,1]` ke liye `[5,0]` chhota hai, to uska count nahi badla.

---

## 🚀 7. Alternative: Chhote se Shuru (Empty Slots)

Soch ulti: **sabse chhote ko pehle** final jagah do. Result ko `n` khaali slots ka array maano.

- `[h, k]` ke aage **exactly `k` khaali slots** chhodo (jo baad me aane wale **lambe ya barabar** logon se bharenge).
- To `[h, k]` ko **`(k+1)`-th khaali slot** me rakh do.
- Ties me **`k` descending** process karo (bada `k` pehle), kyunki same height wala chhote `k` wala uske aage aayega, to uska slot abhi khaali rehna chahiye.

```cpp
vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
    int n = people.size();
    sort(people.begin(), people.end(), [](const vector<int>& a, const vector<int>& b) {
        return a[0] == b[0] ? a[1] > b[1] : a[0] < b[0];   // height ascending, ties k descending
    });
    vector<vector<int>> res(n);
    vector<bool> filled(n, false);
    for (auto& p : people) {
        int empty = p[1];                                   // is ke aage kitne khaali slots chahiye
        for (int i = 0; i < n; i++) {
            if (!filled[i]) {
                if (empty == 0) {
                    res[i] = p;
                    filled[i] = true;
                    break;
                }
                empty--;
            }
        }
    }
    return res;
}
```

**Example 1 pe check:** Sorted `[4,4],[5,2],[5,0],[6,1],[7,1],[7,0]` → slots: `[4,4]`→4, `[5,2]`→2, `[5,0]`→0, `[6,1]`→3, `[7,1]`→5, `[7,0]`→1 → `[[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]` ✅

| | Tall-first insertion (aapka) | Short-first empty slots |
|---|---|---|
| Time | O(n²) | O(n²) simple, **O(n log n)** Fenwick/segment tree se "k-th empty slot" dhundke |
| Idea | Index `k` par insert | `(k+1)`-th khaali slot |
| Tie-break | `k` ascending | `k` descending |

---

## ⏱️ 8. Complexity

| Approach | Time | Space |
|---|---|---|
| Sort + insert (aapka) | O(n log n) sort + O(n²) inserts = **O(n²)** | O(n) |
| Empty slots (simple scan) | O(n²) | O(n) |
| Empty slots + Fenwick tree | O(n log n) | O(n) |

`n ≤ 2000`, to `n² = 4×10⁶`, bahut tez. (`vector<vector<int>>` me insert shift karte waqt sirf inner vectors ke pointers move hote hain.)

---

## 🧰 9. "Tie-Break Opposite Direction" Pattern

Yeh trick kai problems me aati hai: ek key pe sort, **ties me doosri key ulti direction me**.

| Problem | Sort rule | Kyun ulta tie-break |
|---|---|---|
| **406 (yeh)** | Height desc, ties `k` asc | Same height me chhote `k` wale ko pehle insert karna hai |
| **354. Russian Doll Envelopes** | Width asc, ties height **desc** | Same width wale envelopes ek doosre me nahi aa sakte (LIS me ek se zyada na chunein) |
| **1996. Weak Characters in the Game** | Attack desc, ties defense **asc** | Same attack wale ko "weak" na ginein |

---

## ⚠️ 10. Common Mistakes

1. **Height ascending sort karna.** Pehle chhote ko rakhne se baad me lambe unka count bigaad dete hain.
2. **Tie-break `k` descending (insertion version me).** Index out of range ya galat position.
3. **Tie-break bhoolna** (sirf height pe sort). Same height ke `k` ka order bigad jaata hai.
4. **`k` ko "kitne log lambe hain" ki jagah "kitne log chhote hain" samajhna.** `k` me **`>= h`** wale ginte hain.
5. **Insert index `k` ki jagah `k - 1` ya `k + 1` likhna.** Off-by-one.
6. **Input vector ko sort karne ka side effect** bhool jaana (yahan koi problem nahi).
7. **Comparator me `<=` / `>=`** (strict weak ordering toot'ti hai).
8. **Linked list ya array shift ki cost** na samajhna. n chhota hai to theek.

---

## 🧪 11. Edge Cases Checklist

- [ ] Ek hi insaan `[[h, 0]]` → wahi
- [ ] Saare same height (`[[5,0],[5,1],[5,2]]`) → `k` ascending order
- [ ] Saare `k = 0` (`[[5,0],[6,0]]` → `[[5,0],[6,0]]`, kyunki 5 ke aage koi nahi, aur 6 ke aage jo 5 hai wo chhota hai)
- [ ] Height strictly increasing ya decreasing
- [ ] `h = 0` wale log
- [ ] Bahut saare duplicates
- [ ] `k` ka maximum (`n - 1`), sabse peeche khada

---

## 🔗 12. Related Problems

| Problem | Link in concept |
|---|---|
| **1996. The Number of Weak Characters in the Game** | Sort + tie-break opposite direction |
| **354. Russian Doll Envelopes** | Same tie-break trick + LIS |
| **135. Candy** | Dono taraf ki relative conditions |
| **179. Largest Number** | Greedy custom sort |
| **1029. Two City Scheduling** | Sort by relative key |
| **2136. Earliest Possible Day of Full Bloom** | Sort order ka proof (exchange argument) |
| **315. Count of Smaller Numbers After Self** | Fenwick tree ka k-th / count idea |

---

## 📋 13. Tracker ke liye Ready-to-Paste Entries (Problem #5)

| Column | Entry |
|---|---|
| **Greedy choice (1 line)** | Sort by height descending (ties: k ascending) and insert each person at index k of the result list. |
| **Wrong greedy / counter-example** | Shortest first with insert at k: `[[4,4]]` would need index 4 of an empty list. Same-height with k descending: `[7,1]` before `[7,0]` has to be inserted at index 1 of an empty list. |
| **Proof sketch (exchange argument)** | A person's k counts only people at least as tall, so shorter people inserted later never change it; at insert time everyone placed is >= h, so index k gives exactly k taller-or-equal people in front. |

---

## 🎯 14. Interview Talking Points

1. *"Har insaan ka `k` sirf lambe ya barabar logon ko ginta hai. Chhote log uske liye invisible hain."*
2. *"Isliye lambe logon ko pehle rakhta hu, aur chhote ko baad me index `k` par insert karta hu. Chhote insert hone se lambe logon ka count nahi badalta."*
3. *"Sort: height descending, ties me `k` ascending, taaki same height me jiska `k` chhota hai wo pehle aaye."*
4. *"Time O(n²) kyunki vector me insert O(n) hai. Chaho to Fenwick tree se O(n log n) kar sakte hain."*
5. *"Ulta bhi soch sakte hain: chhote se shuru karke `(k+1)`-th khaali slot me rakho."*

---

## ✅ 15. Final Revision Checklist

- [ ] `k` sirf **`>= h`** wale logon ko ginta hai
- [ ] Sort: **height desc, `k` asc**
- [ ] Har person ko **index `k`** par insert
- [ ] Tie-break kyun `k` ascending
- [ ] Short-first (empty slots) alternative yaad hai
- [ ] "Tie-break opposite direction" pattern (354, 1996)
- [ ] Dry run `[[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]` bina dekhe kar sakta hu

> **Memory hook:** 🧍 *"Lambe pehle, chhote baad me. Index `k` par ghusa do. Chhote lambe ka count nahi bigaadte."*
