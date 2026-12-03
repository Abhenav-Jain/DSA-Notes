# 🚚 LeetCode 1710 — Maximum Units on a Truck

> **Difficulty:** Easy  |  **Pattern:** Greedy (Fractional Knapsack with Unit Weights)  |  **Time:** O(n log n)  |  **Space:** O(1)

---

## 🏷️ Tags

`Array` · `Greedy` · `Sorting` · `Fractional Knapsack` · `Counting Sort (alt)` · `Heap (alt)`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Truck ki limit | **Boxes ki ginti** (`truckSize`), units ka sum nahi |
| Har box ka "weight" | Sab ka **1** (har box ek jagah leta hai) |
| Goal | Total **units** maximize karna |
| Greedy | Box types ko **units per box ke descending order** me sort karo, jitne ho sake lo |
| Kyun sahi | Har box ek hi jagah leta hai, to sabse zyada units wala box hamesha behtar |
| ⚠️ Trap | `numberOfBoxes` ya `boxes × units` (total) se sort karna galat |
| Time | O(n log n) (ya counting sort se O(n + 1000)) |

**One-liner:** *"Truck me jagah limited hai aur har box ek jagah leta hai, to sabse zyada units wale boxes pehle bharo."*

---

## 📝 1. Problem Statement

`boxTypes[i] = [numberOfBoxes_i, numberOfUnitsPerBox_i]`:

- `numberOfBoxes_i` = type `i` ke boxes ki sankhya
- `numberOfUnitsPerBox_i` = type `i` ke **har box** me units

Ek truck hai jisme **maximum `truckSize` boxes** aa sakte hain. Tum **kisi bhi boxes** ko chun sakte ho (poori type lena zaroori nahi). Return karo **maximum total units** jo truck me daale ja sakte hain.

**Constraints:** `1 <= boxTypes.length <= 1000`, `1 <= numberOfBoxes_i, numberOfUnitsPerBox_i <= 1000`, `1 <= truckSize <= 10⁶`

### Examples

| `boxTypes` | `truckSize` | Output | Explanation |
|---|---|---|---|
| `[[1,3],[2,2],[3,1]]` | 4 | 8 | 1 box (3 units) + 2 boxes (2 units each) + 1 box (1 unit) = `3 + 4 + 1` |
| `[[5,10],[2,5],[4,7],[3,9]]` | 10 | 91 | 5×10 + 3×9 + 2×7 = `50 + 27 + 14` |

---

## 🧠 2. Core Intuition

### Yeh Fractional Knapsack ka hi chhota roop hai

| Knapsack term | Is problem me |
|---|---|
| Capacity | `truckSize` (boxes ki ginti) |
| Item ka weight | **1** (har box ek jagah) |
| Item ki value | `numberOfUnitsPerBox` |
| Items divisible? | **Haan**, kisi bhi type ke kuch boxes le sakte ho |

Jab har item ka weight same (1) ho, to **value/weight ratio = value** hi hoti hai. Isliye seedha **units ke descending order me** sort karo.

### Greedy choice

> Jab bhi truck me ek aur box ki jagah ho, **bacha hua sabse zyada units wala box** utha lo.

### 🔬 Proof: Exchange Argument

Maan lo kisi optimal solution me ek box `B1` (units `u1`) liya gaya hai, jabki ek box `B2` (units `u2 > u1`) **chhoda gaya** hai. 

`B1` ko hata ke `B2` daalo. Truck me boxes ki ginti **same** hai (ek gaya, ek aaya), par total units `u2 − u1 > 0` se **badh gaye**. Yeh optimal solution ko sudhar deta hai, jo contradiction hai.

Matlab optimal solution me hamesha **sabse zyada units wale boxes pehle** hote hain, jab tak jagah ho. ✅

---

## 💻 3. Solution: Sort by Units Descending (aapka version)

```cpp
class Solution {
public:
    int maximumUnits(vector<vector<int>>& boxTypes, int truckSize) {
        int n = boxTypes.size();
        auto lambda = [](const vector<int>& v1, const vector<int>& v2) {
            return v1[1] > v2[1];                    // units per box, descending
        };
        sort(boxTypes.begin(), boxTypes.end(), lambda);

        int units = 0;
        int count = truckSize;                       // truck me bachi hui jagah

        for (int i = 0; i < n; i++) {
            int boxes = boxTypes[i][0];
            int unit = boxTypes[i][1];

            if (boxes < count) {
                units += boxes * unit;               // poori type le lo
                count -= boxes;
            } else {
                units += count * unit;               // jitni jagah bachi, utne le lo
                break;                               // truck full
            }
        }
        return units;
    }
};
```

### ✅ Kya achha hai

- Comparator me **`const` reference** (`const vector<int>&`), jo sahi practice hai.
- `else` branch me `break`: truck bhar gaya, aage dekhne ki zarurat nahi.
- `boxes == count` wala case bhi `else` me chala jaata hai aur `count * unit = boxes * unit` jodta hai, to sahi.
- Overflow nahi: max units `truckSize × 1000 = 10⁹`, jo `int` (≈ `2.147×10⁹`) ke andar hai.

### 🧹 Cleaner version (`min` ke saath)

```cpp
for (auto& b : boxTypes) {
    int take = min(b[0], truckSize);     // is type se kitne boxes le sakte hain
    units += take * b[1];
    truckSize -= take;
    if (truckSize == 0) break;
}
```

Same logic, `if/else` ki jagah ek `min`.

---

## 🔍 4. Dry Runs

### Example 1: `[[1,3],[2,2],[3,1]]`, `truckSize = 4`

Sorted by units desc: `[1,3], [2,2], [3,1]` (already sorted)

| `i` | `[boxes, unit]` | `count` (pehle) | Action | `units` | `count` (baad me) |
|---|---|---|---|---|---|
| 0 | `[1, 3]` | 4 | `1 < 4`: poora lo, `+1×3` | 3 | 3 |
| 1 | `[2, 2]` | 3 | `2 < 3`: poora lo, `+2×2` | 7 | 1 |
| 2 | `[3, 1]` | 1 | `3 >= 1`: sirf 1 lo, `+1×1`, **break** | **8** | 0 |

Answer = **8** ✅

### Example 2: `[[5,10],[2,5],[4,7],[3,9]]`, `truckSize = 10`

Sorted by units desc: `[5,10], [3,9], [4,7], [2,5]`

| `i` | `[boxes, unit]` | `count` (pehle) | Action | `units` | `count` (baad me) |
|---|---|---|---|---|---|
| 0 | `[5, 10]` | 10 | `5 < 10`: poora, `+50` | 50 | 5 |
| 1 | `[3, 9]` | 5 | `3 < 5`: poora, `+27` | 77 | 2 |
| 2 | `[4, 7]` | 2 | `4 >= 2`: sirf 2, `+14`, **break** | **91** | 0 |

Answer = **91** ✅

---

## 🚫 5. Galat Greedy: Total Value ya Box Count se Sort

Counter-example: `boxTypes = [[100, 2], [1, 100]]`, `truckSize = 1`

| Sort key | Pehle kaun? | Truck me 1 box | Units |
|---|---|---|---|
| **units per box (sahi)** | `[1,100]` | 1 box × 100 | **100** ✅ |
| `boxes × units` (total value) | `[100,2]` (total 200 > 100) | 1 box × 2 | 2 ❌ |
| `numberOfBoxes` descending | `[100,2]` | 1 box × 2 | 2 ❌ |

Truck ki limit **boxes ki ginti** hai, units ka sum nahi. Isliye ek jagah ki **value (units per box)** hi matter karti hai.

---

## 🚀 6. Alternatives

### Version A: Counting sort (O(n + 1000))

`units per box ≤ 1000`, to sort ki jagah **bucket** use kar sakte ho.

```cpp
int maximumUnits(vector<vector<int>>& boxTypes, int truckSize) {
    vector<int> bucket(1001, 0);                      // bucket[u] = u units wale boxes ki total ginti
    for (auto& b : boxTypes) {
        bucket[b[1]] += b[0];
    }
    int units = 0;
    for (int u = 1000; u >= 1 && truckSize > 0; u--) {
        int take = min(bucket[u], truckSize);         // is value ke kitne boxes le sakte hain
        units += take * u;
        truckSize -= take;
    }
    return units;
}
```

### Version B: Max-heap

```cpp
int maximumUnits(vector<vector<int>>& boxTypes, int truckSize) {
    priority_queue<pair<int,int>> pq;                 // (units per box, number of boxes)
    for (auto& b : boxTypes) pq.push({b[1], b[0]});
    int units = 0;
    while (!pq.empty() && truckSize > 0) {
        pair<int,int> top = pq.top();
        pq.pop();
        int take = min(top.second, truckSize);
        units += take * top.first;
        truckSize -= take;
    }
    return units;
}
```

| | Sort (aapka) | Counting sort | Heap |
|---|---|---|---|
| Time | O(n log n) | O(n + 1000) | O(n log n) |
| Space | O(1) | O(1000) | O(n) |
| Simple | ✅ | Thoda trick | Thoda zyada code |

---

## ⏱️ 7. Complexity

| Approach | Time | Space |
|---|---|---|
| Sort + greedy (aapka) | O(n log n) | O(1) (in-place) |
| Counting sort | O(n + 1000) | O(1000) |
| Heap | O(n log n) | O(n) |

---

## 🔁 8. Greedy vs DP: Knapsack ka Farak (Bahut Important)

| Problem | Items divisible? | Approach |
|---|---|---|
| **Fractional Knapsack** (GFG) | Haan | **Greedy** (value/weight ratio sort) |
| **1710 (yeh)** | Haan (kisi bhi type ke kuch boxes) | **Greedy** (weight sab ka 1) |
| **0/1 Knapsack** | Nahi (poora lo ya chhodo) | **DP**, greedy fail |

**0/1 Knapsack me greedy kyun fail?** Capacity 50, items `(w=10, v=60)`, `(w=20, v=100)`, `(w=30, v=120)`. Ratio sort: 6, 5, 4. Greedy: pehle do le lo (`w=30`, `v=160`), teesra nahi aata (`30 + 30 > 50`). Par optimal: doosra + teesra (`w=50`, `v=220`). 

> 💡 **Rule:** Agar items ko **tod** sakte ho (ya sab ka weight 1 ho aur kuch bhi chun sakte ho) to greedy. Agar "poora lo ya chhodo" ho aur weights alag hon to DP.

---

## ⚠️ 9. Common Mistakes

1. **`boxes × units` ya `numberOfBoxes` se sort karna.** Truck ki limit boxes ki ginti hai, total value nahi (upar counter-example).
2. **Ascending order me sort karna.** Sabse kam units wale pehle uth jaate hain.
3. **`truckSize` se zyada boxes le lena** (min nahi lena).
4. **`break` bhoolna.** `count` negative ho sakta hai aur answer galat aata hai.
5. **`int` overflow ki chinta bina soche.** Yahan max `10⁹` hai, safe. Par doosre variants me `long long` lagao.
6. **Comparator me `>=` likhna.** Strict weak ordering toot'ti hai. `>` use karo.
7. **Poori type lene ki zid karna.** Kisi type ke sirf kuch boxes bhi le sakte ho.

---

## 🧪 10. Edge Cases Checklist

- [ ] `truckSize` saare boxes se bada → saare boxes le lo
- [ ] `truckSize` pehli hi type ke boxes se chhota → sirf pehli type ke kuch boxes
- [ ] `boxes == count` exactly (equal case)
- [ ] Ek hi box type
- [ ] Sab types me same units per box
- [ ] Sab types me `numberOfBoxes = 1`
- [ ] Max values (`truckSize = 10⁶`, units `1000`)

---

## 🔗 11. Related Problems

| Problem | Link in concept |
|---|---|
| **Fractional Knapsack (GFG)** | Isi ka general version (weights alag) |
| **455. Assign Cookies** | Sort + greedy matching |
| **881. Boats to Save People** | Sort + two pointers |
| **1029. Two City Scheduling** | Sort by relative cost |
| **2037. Minimum Moves to Seat Everyone** | Sort + pairing |
| **561. Array Partition** | Sort + greedy sum |
| **1046. Last Stone Weight** | Greedy + max heap |
| **322. Coin Change** | ⚠️ Yahan greedy fail hota hai, DP chahiye |

---

## 📋 12. Tracker ke liye Ready-to-Paste Entries

Greedy Mastery Tracker ke yellow columns me yeh likh sakte ho (problem #1):

| Column | Entry |
|---|---|
| **Greedy choice (1 line)** | Sort box types by units per box (descending) and take as many boxes as fit from the best type first. |
| **Wrong greedy / counter-example** | Sort by boxes × units: `[[100,2],[1,100]]`, `truckSize = 1` picks the 100-box type and gets 2 units, but the best is 100 units. |
| **Proof sketch (exchange argument)** | If the optimal solution skips a box with more units and takes one with fewer, swapping them keeps the box count the same and raises the total. |

---

## 🎯 13. Interview Talking Points

1. *"Truck ki limit boxes ki ginti hai, aur har box ek hi jagah leta hai. To jis box me zyada units hain wo hamesha behtar hai."*
2. *"Isliye box types ko units per box ke descending order me sort karta hu aur greedily bharta hu."*
3. *"Proof: exchange argument. Kam units wala box hata ke zyada units wala daalne se box count same rehta hai aur total badhta hai."*
4. *"Time O(n log n), space O(1). Units `≤ 1000` hain, to counting sort se O(n + 1000) bhi ho sakta hai."*
5. *"Yeh fractional knapsack hai (weight sab ka 1). 0/1 knapsack me greedy fail hota, wahan DP chahiye."*

---

## ✅ 14. Final Revision Checklist

- [ ] Sort key = **units per box**, descending
- [ ] `take = min(boxes, remaining)`, truck bharte hi break
- [ ] Exchange argument ka reason samajh aaya
- [ ] Galat sort keys ke counter-example yaad hain
- [ ] Fractional vs 0/1 knapsack ka farak
- [ ] Dry run `[[1,3],[2,2],[3,1]]`, `4` → `8` bina dekhe kar sakta hu

> **Memory hook:** 🚚 *"Har box ek jagah leta hai. Jis box me zyada units, wo pehle. Truck bhar jaye to ruk jao."*
