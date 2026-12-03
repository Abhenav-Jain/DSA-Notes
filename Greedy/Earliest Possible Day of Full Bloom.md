# 🌱 LeetCode 2136 — Earliest Possible Day of Full Bloom

> **Difficulty:** Hard (par solution short)  |  **Pattern:** Greedy Scheduling (Sort by Tail, Descending)  |  **Time:** O(n log n)  |  **Space:** O(n)

---

## 🏷️ Tags

`Array` · `Greedy` · `Sorting` · `Scheduling` · `Exchange Argument` · `Counting Sort (alt)`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Planting | **Serial** hai: ek time pe ek hi seed pe kaam |
| Growing | **Parallel** hai: planting ke baad seed apne aap ugta hai, tumhe kuch nahi karna |
| Sort | **`growTime` ke descending order** me seeds plant karo |
| Logic | Jis seed ko ugne me zyada time lagta hai use **pehle** plant karo, taaki uska growing time baaki planting ke saath overlap ho jaaye |
| Simulation | `planted += plantTime[i]`, `bloom = planted + growTime[i]`, `ans = max(ans, bloom)` |
| Answer | Sab seeds ke `bloom` ka **maximum** |
| ⚠️ Trap | `plantTime` ya `plant + grow` se sort karna galat |

**One-liner:** *"Planting ek ek karke, growing saath saath. Jiska grow lamba hai use pehle lagao, taaki uska intezaar baaki kaam ke peeche chhup jaaye."*

---

## 📝 1. Problem Statement

Tumhare paas `n` flower seeds hain. Har seed ke liye:

- `plantTime[i]` = us seed ko plant karne me lagne wale **full days** (ek din me ek hi seed pe kaam, aur ye din **consecutive hone zaroori nahi**)
- `growTime[i]` = plant hone ke **baad** ugne me lagne wale days. Phir seed **full bloom** me aa jaata hai.

Seeds **kisi bhi order me** plant kar sakte ho. Return karo **sabse jaldi wo din** jab **saare** seeds full bloom me hon.

**Constraints:** `n == plantTime.length == growTime.length`, `1 <= n <= 10⁵`, `1 <= plantTime[i], growTime[i] <= 10⁴`

### Examples

| `plantTime` | `growTime` | Output |
|---|---|---|
| `[1,4,3]` | `[2,3,1]` | 9 |
| `[1,2,3,2]` | `[2,1,2,1]` | 9 |
| `[1]` | `[1]` | 2 |

---

## 🧠 2. Core Intuition

### Do alag-alag tarah ka time

| Kaam | Kaise chalta hai |
|---|---|
| **Planting** | Tum khud karte ho. Ek time pe ek seed. **Serial.** Isme jo time lagta hai wo hamesha total me jud'ta hai |
| **Growing** | Seed apne aap ugta hai. Tumhe kuch nahi karna. **Parallel** (sab seeds ek saath ug sakte hain) |

### Planting me gap kyun nahi chhodna?

Agar planting ke beech me idle raho to bas time waste. Isliye **planting hamesha back-to-back** karo. Aur ek seed ko beech me chhodke doosre pe jaane se bhi koi fayda nahi (har seed ke planting days alag-alag baantna koi benefit nahi deta). Isliye har seed ko **ek saath consecutive** plant karo.

Ab sirf **order** decide karna hai.

### Kaunsa seed pehle? (Intuition)

Total time = (sab planting ka sum) + (aakhri seed ke bloom hone tak ka intezaar). Jo seed **sabse last** plant hoga, uske growing ka intezaar **seedha answer me jud jaata hai** (kyunki uske baad koi planting bachi hi nahi jisme wo chhup sake).

Isliye:
- **Lamba grow wale** seeds ko pehle plant karo → unka growing baaki seeds ki planting ke **peeche chhup** jaata hai.
- **Chhote grow wale** ko last me plant karo → last me jo intezaar bachta hai wo chhota hoga.

```
Sort by growTime DESCENDING
```

---

## 📊 3. Timeline Diagram (Example 1)

`plantTime = [1,4,3]`, `growTime = [2,3,1]`

Seeds `(plant, grow)`: A = (1,2), B = (4,3), C = (3,1)

Sort by grow descending: **B (4,3), A (1,2), C (3,1)**

```
Day:       1  2  3  4  5  6  7  8  9
B (4,3):   P  P  P  P  g  g  g           → bloom day 7
A (1,2):               P  g  g           → bloom day 7
C (3,1):                  P  P  P  g     → bloom day 9
                                  ↑
                          sab bloom: day 9
```

`P` = tum plant kar rahe ho, `g` = seed ug raha hai.

Dekho **B ka growing (days 5-7)** A aur C ki planting ke saath **overlap** ho gaya. Isi se time bacha.

---

## 🔬 4. Proof: Exchange Argument (Descending kyun sahi hai)

Maan lo do seeds `i` aur `j` **back-to-back** plant ho rahe hain, aur unse pehle `P` din planting ho chuki hai. Aur `g_i < g_j` (j ka grow bada hai).

**Option A: pehle `i`, phir `j`**

```
Bloom(i) = P + p_i + g_i
Bloom(j) = P + p_i + p_j + g_j
max_A   = P + p_i + p_j + g_j           (kyunki g_j > g_i, to Bloom(j) bada hai)
```

**Option B: pehle `j`, phir `i`** (bade grow wala pehle)

```
Bloom(j) = P + p_j + g_j
Bloom(i) = P + p_j + p_i + g_i
max_B   = max( P + p_j + g_j,  P + p_i + p_j + g_i )
```

Compare `max_B` aur `max_A`:

- `P + p_j + g_j < P + p_i + p_j + g_j` (kyunki `p_i ≥ 1`)
- `P + p_i + p_j + g_i < P + p_i + p_j + g_j` (kyunki `g_i < g_j`)

Dono terms `max_A` se **chhote** hain, to **`max_B < max_A`**.

> **Conclusion:** Agar koi adjacent pair `g_i < g_j` ke saath galat order me ho, to swap karne se answer **behtar hi hota hai**. Isliye optimal order me grow times **non-increasing (descending)** hone chahiye. ✅

(Equal `g` wale seeds ka aapas me order matter nahi karta, answer same rehta hai.)

---

## 💻 5. Solution: Sort by growTime Descending (aapka version)

```cpp
class Solution {
public:
    int earliestFullBloom(vector<int>& plantTime, vector<int>& growTime) {
        int n = plantTime.size();
        vector<pair<int,int>> vec(n);
        for (int i = 0; i < n; i++) {
            vec[i] = {plantTime[i], growTime[i]};
        }
        auto lambda = [](pair<int,int>& p1, pair<int,int>& p2) {
            return p1.second > p2.second;                // growTime descending
        };
        sort(vec.begin(), vec.end(), lambda);
        int maxBloomdays = 0;
        int prevPlantDays = 0;
        for (int i = 0; i < n; i++) {
            int currPlantDays = vec[i].first;
            int currGrowdays = vec[i].second;
            prevPlantDays += currPlantDays;              // ab tak ki total planting
            int bloomday = prevPlantDays + currGrowdays; // is seed ka bloom din
            maxBloomdays = max(maxBloomdays, bloomday);  // sabka max
        }
        return maxBloomdays;
    }
};
```

### ✅ Kya achha hai

- Seeds ke `(plant, grow)` ko **ek saath pair** me sort kiya. Alag-alag sort karne ki galti nahi hui.
- `prevPlantDays += ...` pehle, **phir** `bloom = prevPlantDays + grow`. Yeh order sahi hai (current seed ki planting bhi bloom se pehle poori honi chahiye).
- Maximum track kiya, kyunki answer **sabse late bloom** hone wala seed decide karta hai.

### 📌 Chhoti suggestions

1. **Comparator me `const` reference** lagao: `const pair<int,int>& p1`. Aapka non-const version LeetCode pe chal jaata hai, par standard ke hisaab se comparator ko const refs lena chahiye.
2. `prevPlantDays` ka naam `plantedSoFar` zyada clear rehta (current seed bhi usme shamil hai).

---

## 🔍 6. Dry Runs

### Example 1: `plantTime = [1,4,3]`, `growTime = [2,3,1]` → `9`

Pairs `(plant, grow)`: `(1,2), (4,3), (3,1)` → sorted (grow desc): `(4,3), (1,2), (3,1)`

| `i` | `(plant, grow)` | `plantedSoFar` | `bloom = planted + grow` | `maxBloom` |
|---|---|---|---|---|
| 0 | (4, 3) | 4 | 4 + 3 = **7** | 7 |
| 1 | (1, 2) | 5 | 5 + 2 = **7** | 7 |
| 2 | (3, 1) | 8 | 8 + 1 = **9** | **9** |

Answer = **9** ✅

### Example 2: `plantTime = [1,2,3,2]`, `growTime = [2,1,2,1]` → `9`

Pairs: `(1,2), (2,1), (3,2), (2,1)` → sorted (grow desc): `(1,2), (3,2), (2,1), (2,1)` (equal grow ka order koi bhi ho sakta hai)

| `i` | `(plant, grow)` | `plantedSoFar` | `bloom` | `maxBloom` |
|---|---|---|---|---|
| 0 | (1, 2) | 1 | 3 | 3 |
| 1 | (3, 2) | 4 | 6 | 6 |
| 2 | (2, 1) | 6 | 7 | 7 |
| 3 | (2, 1) | 8 | 9 | **9** |

Answer = **9** ✅

---

## 🚫 7. Galat Orders Kyun Fail Hote Hain?

Chhota example: seeds `A = (plant 10, grow 1)` aur `B = (plant 1, grow 10)`.

| Order | Calculation | Answer |
|---|---|---|
| **grow descending (sahi):** B, A | B: `1 + 10 = 11`. A: `11 + 1 = 12` | **12** |
| plantTime descending: A, B | A: `10 + 1 = 11`. B: `11 + 10 = 21` | 21 ❌ |
| grow ascending: A, B | Upar jaisa | 21 ❌ |

Lamba grow wale B ko pehle lagane se uska 10-din ka growing A ki 10-din ki planting ke saath **overlap** ho gaya. ✅

> 💡 `plant + grow` se sort karna bhi galat hota hai. Sahi key sirf **`grow`** hai.

---

## 🚀 8. Alternatives

### Version A: Index sort (pair banaye bina)

```cpp
int earliestFullBloom(vector<int>& plantTime, vector<int>& growTime) {
    int n = plantTime.size();
    vector<int> idx(n);
    iota(idx.begin(), idx.end(), 0);
    sort(idx.begin(), idx.end(), [&](int a, int b) {
        return growTime[a] > growTime[b];
    });
    int plantedSoFar = 0, ans = 0;
    for (int i : idx) {
        plantedSoFar += plantTime[i];
        ans = max(ans, plantedSoFar + growTime[i]);
    }
    return ans;
}
```

### Version B: Counting sort (O(n + 10⁴))

`growTime ≤ 10⁴`, aur **equal grow wale seeds ka order matter nahi karta**. To har `grow` value ke liye unke planting times ka **sum** bucket me rakho.

```cpp
int earliestFullBloom(vector<int>& plantTime, vector<int>& growTime) {
    const int MAXG = 10000;
    vector<int> bucket(MAXG + 1, 0);                 // bucket[g] = g grow wale seeds ka total plantTime
    for (int i = 0; i < (int)plantTime.size(); i++) {
        bucket[growTime[i]] += plantTime[i];
    }
    int plantedSoFar = 0, ans = 0;
    for (int g = MAXG; g >= 1; g--) {                // bade grow se chhote ki taraf
        if (bucket[g] == 0) continue;
        plantedSoFar += bucket[g];                   // is group ki saari planting
        ans = max(ans, plantedSoFar + g);            // group ka aakhri seed isi din bloom
    }
    return ans;
}
```

**Example 1 pe check:** `bucket[3] = 4`, `bucket[2] = 1`, `bucket[1] = 3`.
`g=3`: planted 4 → 7. `g=2`: planted 5 → 7. `g=1`: planted 8 → 9. Answer **9** ✅

| | Sort (aapka) | Counting sort |
|---|---|---|
| Time | O(n log n) | O(n + maxG) |
| Space | O(n) | O(maxG) |
| Simple | ✅ | Thoda trick |

---

## ⏱️ 9. Complexity

| Approach | Time | Space |
|---|---|---|
| Sort pairs (aapka) | O(n log n) | O(n) |
| Index sort | O(n log n) | O(n) |
| Counting sort | O(n + 10⁴) | O(10⁴) |

---

## 🎓 10. Bonus: Ye Classic Scheduling Rule Hai

Is problem ka asli roop: **ek machine (tum), jobs ka processing time `plantTime`, aur har job ke baad ek "delivery/tail" time `growTime`** (jo machine ko busy nahi rakhta). Goal: sabki **completion + tail** ka maximum minimize karo.

Iska optimal rule **Jackson's rule** hai: **jobs ko tail ke non-increasing order me schedule karo.** Wahi aapka greedy hai.

---

## ⚠️ 11. Common Mistakes

1. **`plantTime` pe sort karna.** Grow ka overlap ka fayda miss.
2. **Ascending grow me sort karna.** Ulta, worst order.
3. **`plantTime` aur `growTime` ko alag-alag sort karna.** Pairing toot jaati hai. Pair ek saath sort karo.
4. **Answer me `sum(plant) + sum(grow)` ya `sum(plant) + max(grow)` likhna.** Seeds ke bloom din alag-alag hote hain, **max over seeds** chahiye.
5. **`max` update karna bhool jaana.** Sirf last seed ka bloom lena galat (last seed ka bloom hamesha max nahi hota).
6. **Planting me gap sochna.** Idle rehna kabhi faydemand nahi.
7. **Comparator me `>=`** (strict weak ordering toot'ti hai, UB/crash ka risk). `>` use karo.

---

## 🧪 12. Edge Cases Checklist

- [ ] `n = 1` → `plant + grow`
- [ ] Saare `growTime` same → order matter nahi, answer `sum(plant) + grow`
- [ ] Saare `plantTime` same
- [ ] Ek seed ka grow bahut bada (usse pehle plant hona chahiye)
- [ ] Ek seed ka plant bahut bada aur grow chhota (last me)
- [ ] `plantTime = 1` ke saath bade grow
- [ ] `n = 10⁵` aur max values: planting ka total `≤ 10⁵ × 10⁴ = 10⁹`, aur bloom `≤ 10⁹ + 10⁴`, jo `int` ki limit (`≈ 2.147×10⁹`) ke andar hai, to overflow nahi

---

## 🔗 13. Related Problems

| Problem | Link in concept |
|---|---|
| **2037. Minimum Moves to Seat Everyone** | Sort + greedy, exchange argument |
| **1665. Minimum Initial Energy to Finish Tasks** | Sort by (minimum − actual), exchange argument |
| **630. Course Schedule III** | Deadline wise sort + heap |
| **1029. Two City Scheduling** | Sort by difference |
| **455. Assign Cookies** | Sort + greedy matching |
| **435. Non-overlapping Intervals** | Sort by end + greedy |
| **1353. Maximum Number of Events That Can Be Attended** | Greedy + heap |

> 💡 **Pattern:** *"Kaunsa kaam pehle?"* wale problems me **do adjacent items ka swap-argument** (exchange argument) likhna sikho. Isse greedy order ka proof mil jaata hai.

---

## 🎯 14. Interview Talking Points

1. *"Planting serial hai, growing parallel. To planting back-to-back karunga, aur sirf order decide karna hai."*
2. *"Jo seed sabse last plant hoga uska growing ka intezaar seedha answer me jud jaata hai, isliye chhote grow wale ko last me rakhunga."*
3. *"Isliye seeds ko `growTime` ke descending order me sort karta hu."*
4. *"Proof: do adjacent seeds me `g_i < g_j` ho aur `i` pehle ho, to swap karne se maximum bloom time strictly kam hota hai."*
5. *"Simulation: `planted += plant`, `bloom = planted + grow`, `ans = max(ans, bloom)`. Time O(n log n)."*
6. *"`growTime` chhoti range me hai, to counting sort se O(n + 10⁴) bhi ho sakta hai."*

---

## ✅ 15. Final Revision Checklist

- [ ] Planting serial, growing parallel
- [ ] Sort **growTime descending** (pair ek saath)
- [ ] `planted += plant` pehle, phir `bloom = planted + grow`
- [ ] Answer = **max** over all blooms
- [ ] Exchange argument ka reason samajh aaya
- [ ] Galat orders (plantTime sort, ascending) kyun fail hote hain
- [ ] Dry run `[1,4,3]`, `[2,3,1]` → `9` bina dekhe kar sakta hu

> **Memory hook:** 🌱 *"Lamba grow pehle lagao. Planting serial jodo, bloom = planted + grow, aur max lo."*
