# 🚉 GFG — Minimum Platforms (LeetCode 253 Meeting Rooms II jaisa)

> **Platform:** GeeksforGeeks  |  **Difficulty:** Medium  |  **Pattern:** Sweep Line / Two Pointers on Sorted Events  |  **Time:** O(n log n)  |  **Space:** O(1)

---

## 🏷️ Tags

`Array` · `Greedy` · `Sorting` · `Two Pointers` · `Sweep Line` · `Intervals` · `Min Heap (alt)` · `Difference Array (alt)`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Goal | Ek saath **sabse zyada kitni trains station par** hongi = minimum platforms |
| Key insight | Sirf **ginti** matter karti hai, kaun si train kaun si departure ki hai wo nahi |
| Approach | `arr` aur `dep` ko **alag-alag sort** karo, **do pointers** se timeline pe chalo |
| Arrival event | `cnt++`, `maxi = max(maxi, cnt)` |
| Departure event | `cnt--` |
| ⚠️ Tie (GFG) | Arrival time == kisi ki departure time → **alag platform** → `arr[i] <= dep[j]` |
| ⚠️ Tie (LC 253) | Meeting end == next start → **same room** reuse → `arr[i] < dep[j]` |
| Time | O(n log n) (sorting) |

**One-liner:** *"Arrivals aur departures ko alag sort karo. Jo pehle ho wo event chalao: aana to +1, jaana to −1. Beech me jo max ginti mile wahi answer."*

---

## 📝 1. Problem Statement

Ek station par aane wali trains ke **arrival** aur **departure** times diye hain. Minimum **platforms** batao taaki **koi train wait na kare**.

- Saari trains ek hi din aati aur jaati hain.
- Ek train ka arrival aur departure alag hota hai, par **ek train ka arrival kisi doosri train ke departure ke barabar** ho sakta hai. Aisi stithi me **alag platform** chahiye (us time dono train station par hain).

**Constraints (GFG):** `1 <= n <= 50000`, `0000 <= arr[i] <= dep[i] <= 2359` (time `HHMM` format me integer, jaise `1235` = 12:35)

### Examples

| `arr` | `dep` | Output | Explanation |
|---|---|---|---|
| `[900, 940, 950, 1100, 1500, 1800]` | `[910, 1200, 1120, 1130, 1900, 2000]` | 3 | 11:00 pe trains 940-1200, 950-1120, 1100-1130 teeno station par hain |
| `[900, 1235, 1100]` | `[1000, 1240, 1200]` | 1 | Koi overlap nahi |
| `[1000, 935, 1100]` | `[1200, 1240, 1130]` | 3 | 11:00 pe teeno |

---

## 🧠 2. Core Intuition

### Kya count karna hai?

Kisi bhi time `t` pe platforms ki zarurat = **us time station par maujood trains ki ginti**. Answer = **us ginti ka maximum**.

```
trains present at t  =  (arrivals jo t tak ho chuke)  −  (departures jo t se pehle ho chuke)
```

### 🔑 Sort alag-alag kar sakte ho (pairing tod do)

Ye ginti sirf do cheezon pe depend karti hai: **kitne log aa chuke** aur **kitne ja chuke**. **Kaun si arrival kaun si departure se juda hai**, ye matter nahi karta.

To arrivals aur departures ko **do alag sorted lists** bana do. Fir time ke saath chalte jao:

```
arr (sorted):  900   940   950  1100  1500  1800
dep (sorted):  910  1120  1130  1200  1900  2000
```

### Do pointers: kaun sa event pehle?

Pointer `i` arrivals par, `j` departures par. Har step me **jo event pehle ho** wo chalao:

| Condition | Matlab | Action |
|---|---|---|
| `arr[i] <= dep[j]` | Agli arrival, agli departure se pehle (ya barabar) | Train aayi: `cnt++`, `maxi` update, `i++` |
| `arr[i] > dep[j]` | Agli departure pehle | Train gayi: `cnt--`, `j++` |

### Max sirf arrival ke baad hi kyun update?

`cnt` departure par ghat'ta hai, to peak hamesha kisi **arrival ke turant baad** aata hai. Isliye `maxi` sirf arrival branch me update karna kaafi hai.

---

## 🔬 3. Tie Rule: GFG vs LeetCode (Bahut Important)

Jab ek train ka arrival aur doosri ka departure **same time** par ho:

| Platform | Rule | Kyun | Condition |
|---|---|---|---|
| **GFG Minimum Platforms** | Dono us time station par hain → **alag platform** | Statement me likha hai | `arr[i] <= dep[j]` (arrival **pehle** process) |
| **LC 253 Meeting Rooms II** | Meeting `[1,2]` aur `[2,3]` → same room reuse ho sakta hai | End time pe room free | `arr[i] < dep[j]` (departure **pehle** process) |
| **LC 2406 Divide Intervals Into Min Groups** | Intervals inclusive, touch karna = intersect | Statement | `arr[i] <= dep[j]` (GFG jaisa) |

**Example:** `arr = [900, 1000]`, `dep = [1000, 1100]`

| Rule | Platforms |
|---|---|
| GFG (`<=`) | **2** (1000 pe pehli train abhi platform par hai, doosri aa gayi) |
| LC 253 (`<`) | **1** |

> 💡 Hamesha **problem statement ka tie rule padho** aur `<` / `<=` usi hisaab se chuno. Yeh sabse common bug hai.

---

## 💻 4. Solution: Sort + Two Pointers (aapka version)

```cpp
class Solution {
  public:
    int minPlatform(vector<int>& arr, vector<int>& dep) {
        sort(arr.begin(), arr.end());
        sort(dep.begin(), dep.end());
        int i = 0;                         // arrivals pointer
        int j = 0;                         // departures pointer
        int cnt = 0;                       // abhi station par kitni trains
        int maxi = 0;
        int n = arr.size();
        while (i < n) {
            if (arr[i] <= dep[j]) {        // agli arrival pehle (ya barabar)
                cnt += 1;
                maxi = max(maxi, cnt);
                i++;
            } else {                       // agli departure pehle
                cnt -= 1;
                j++;
            }
        }
        return maxi;
    }
};
```

### ✅ Kya achha hai

- **`<=` GFG ke tie rule ke bilkul sahi hai.**
- **Loop `i < n` tak**: saari arrivals process ho gayi to ab `cnt` sirf ghat'ega, `maxi` badal nahi sakta, to bachi hui departures dekhne ki zarurat nahi.
- `maxi` sirf arrival branch me update, jo sahi hai (peak arrival ke baad hi aata hai).
- Space O(1) (in-place sort).

### 🛡️ `j` out of bounds kyun nahi hota?

`j` tabhi badhta hai jab `dep[j] < arr[i]`. Jo train `arr[i]` se pehle gayi, wo pehle aayi bhi hogi. To `arr[i]` se chhoti departures ki ginti `≤` `arr[i]` se chhoti arrivals ki ginti `≤ i`. Isliye `j ≤ i < n`, kabhi `n` tak nahi pahunchta. ✅

---

## 🔍 5. Dry Runs

### Example 1: `arr = [900,940,950,1100,1500,1800]`, `dep = [910,1200,1120,1130,1900,2000]` → `3`

Sorted `arr`: `[900, 940, 950, 1100, 1500, 1800]`
Sorted `dep`: `[910, 1120, 1130, 1200, 1900, 2000]`

| Step | `i` | `j` | `arr[i]` | `dep[j]` | `arr[i] <= dep[j]`? | Action | `cnt` | `maxi` |
|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 900 | 910 | Haan | Arrival, `i=1` | 1 | 1 |
| 2 | 1 | 0 | 940 | 910 | Nahi | Departure, `j=1` | 0 | 1 |
| 3 | 1 | 1 | 940 | 1120 | Haan | Arrival, `i=2` | 1 | 1 |
| 4 | 2 | 1 | 950 | 1120 | Haan | Arrival, `i=3` | 2 | 2 |
| 5 | 3 | 1 | 1100 | 1120 | Haan | Arrival, `i=4` | 3 | **3** |
| 6 | 4 | 1 | 1500 | 1120 | Nahi | Departure, `j=2` | 2 | 3 |
| 7 | 4 | 2 | 1500 | 1130 | Nahi | Departure, `j=3` | 1 | 3 |
| 8 | 4 | 3 | 1500 | 1200 | Nahi | Departure, `j=4` | 0 | 3 |
| 9 | 4 | 4 | 1500 | 1900 | Haan | Arrival, `i=5` | 1 | 3 |
| 10 | 5 | 4 | 1800 | 1900 | Haan | Arrival, `i=6` | 2 | 3 |

`i == n`, loop khatam. Answer = **3** ✅

### Example 2: `arr = [900,1235,1100]`, `dep = [1000,1240,1200]` → `1`

Sorted: `arr = [900, 1100, 1235]`, `dep = [1000, 1200, 1240]`

| `i` | `j` | `arr[i]` vs `dep[j]` | Action | `cnt` | `maxi` |
|---|---|---|---|---|---|
| 0 | 0 | 900 ≤ 1000 | Arrival | 1 | 1 |
| 1 | 0 | 1100 > 1000 | Departure | 0 | 1 |
| 1 | 1 | 1100 ≤ 1200 | Arrival | 1 | 1 |
| 2 | 1 | 1235 > 1200 | Departure | 0 | 1 |
| 2 | 2 | 1235 ≤ 1240 | Arrival | 1 | 1 |

Answer = **1** ✅

### Example 3: Tie case, `arr = [900,1000]`, `dep = [1000,1100]` → `2` (GFG)

| `i` | `j` | `arr[i]` vs `dep[j]` | Action | `cnt` | `maxi` |
|---|---|---|---|---|---|
| 0 | 0 | 900 ≤ 1000 | Arrival | 1 | 1 |
| 1 | 0 | **1000 ≤ 1000** | **Arrival** (tie: arrival pehle) | 2 | **2** |

Answer = **2** ✅ (`<` lagate to `1`, jo GFG ke hisaab se galat hota)

---

## 🚀 6. Alternatives

### Version A: Min-Heap of Departures

Trains ko arrival se sort karo. Heap me **abhi platform par maujood trains ki departure** rakho.

```cpp
int minPlatform(vector<int>& arr, vector<int>& dep) {
    int n = arr.size();
    vector<pair<int,int>> t(n);
    for (int i = 0; i < n; i++) t[i] = {arr[i], dep[i]};
    sort(t.begin(), t.end());                                    // arrival se sort

    priority_queue<int, vector<int>, greater<int>> pq;           // min-heap of departures
    int ans = 0;
    for (auto& x : t) {
        while (!pq.empty() && pq.top() < x.first) pq.pop();      // GFG: dep < arr par hi platform khaali
        pq.push(x.second);
        ans = max(ans, (int)pq.size());                          // heap size = platforms in use
    }
    return ans;
}
```

**Idea:** Naya train aaya. Jo trains `arr` se **pehle** ja chuki hain unhe heap se hatao. Phir is train ko push karo. **Heap ka size** hi platforms ki ginti.

(LC 253 ke liye `pq.top() <= x.first` pop karo, kyunki end == start par room free hai.)

### Version B: Difference Array (times chhote hain)

Times `0..2359` hain, to **counting/prefix sum**:

```cpp
int minPlatform(vector<int>& arr, vector<int>& dep) {
    vector<int> diff(2362, 0);
    for (int i = 0; i < (int)arr.size(); i++) {
        diff[arr[i]]++;                      // train aayi
        diff[dep[i] + 1]--;                  // dep ke "baad" platform khaali (tie: dep time tak train maujood)
    }
    int cur = 0, ans = 0;
    for (int t = 0; t < 2362; t++) {
        cur += diff[t];
        ans = max(ans, cur);
    }
    return ans;
}
```

Yahan train `[arr, dep]` **dono sirey inclusive** maani gayi (isi se GFG ka tie rule apne aap lag jaata hai). `dep + 1` index sirf comparison ke liye hai, `HHMM` ke hisaab se "ek minute baad" nahi.

| | Two pointers (aapka) | Heap | Difference array |
|---|---|---|---|
| Time | O(n log n) | O(n log n) | **O(n + 2360)** |
| Space | **O(1)** | O(n) | O(2360) |
| Idea | Sorted events sweep | Live trains ka heap | Prefix sum of ±1 |

---

## ⏱️ 7. Complexity

| Approach | Time | Space |
|---|---|---|
| Brute force (har train ke liye overlap count) | O(n²) | O(1) |
| **Two pointers (aapka)** | **O(n log n)** | **O(1)** |
| Min-heap | O(n log n) | O(n) |
| Difference array | O(n + range) | O(range) |

Sorting dominate karti hai, two-pointer loop khud O(n) hai.

---

## ⚠️ 8. Common Mistakes

1. **Tie rule galat lagana.** GFG: `<=`. LC 253: `<`. (Upar ka section.)
2. **Sirf ek array sort karna.** Dono sort karni hain (is approach me).
3. **Sort ke baad pairing maan lena** (ki `arr[i]` ki departure `dep[i]` hai). Pairing toot chuki hai aur zaroori bhi nahi.
4. **`maxi` ko departure branch me update karna** ya update hi na karna.
5. **`HHMM` times ko minutes samajhkar subtract karna.** `1005 − 955` ka koi matlab nahi. Sirf **comparison** karo.
6. **`while (i < n && j < n)`** likhna aur bachi hui arrivals chhod dena. Loop `i < n` tak hona chahiye (`j` automatic safe hai).
7. **Ek train ke arrival ko usi train ke departure se compare karna.** Alag sorted arrays me ye pairing nahi rehti.
8. **Platforms ki jagah `n`** return karna (har train ko naya platform).

---

## 🧪 9. Edge Cases Checklist

- [ ] `n = 1` → `1`
- [ ] Koi overlap nahi → `1`
- [ ] Sab overlap (sab ek saath) → `n`
- [ ] Ek ka arrival == doosre ka departure (GFG: alag platform)
- [ ] Same arrival times
- [ ] Same departure times
- [ ] Ek train me `arr == dep` (GFG constraints me allowed)
- [ ] Unsorted input
- [ ] Late-night times (`2359`)

---

## 🔗 10. Related Problems

| Problem | Link in concept |
|---|---|
| **253. Meeting Rooms II (premium)** | Wahi problem, tie rule alag (`<`) |
| **2406. Divide Intervals Into Minimum Number of Groups** | **Non-premium** version, GFG jaisa tie rule (`<=`), isse practice karo |
| **252. Meeting Rooms (premium)** | Koi overlap hai ya nahi |
| **1094. Car Pooling** | Difference array / sweep line, capacity check |
| **732. My Calendar III** | Maximum overlap, sweep line |
| **731. My Calendar II** | Triple booking check |
| **435. Non-overlapping Intervals** | Tracker Phase 2, sort by end |
| **452. Minimum Arrows to Burst Balloons** | Tracker Phase 2, interval grouping |
| **1353. Max Events That Can Be Attended** | Tracker Phase 6, sort + min heap |

---

## 📋 11. Tracker ke liye Ready-to-Paste Entries (Problem #11)

| Column | Entry |
|---|---|
| **Greedy choice (1 line)** | Sort arrivals and departures separately, sweep through time adding 1 on every arrival and subtracting 1 on every departure, and take the maximum count. |
| **Wrong greedy / counter-example** | Using `<` instead of `<=` on ties: `arr = [900, 1000]`, `dep = [1000, 1100]` gives 1 platform, but one train is still at the platform at 1000, so 2 are needed. |
| **Proof sketch (exchange argument)** | Platforms needed at time t = arrivals so far minus departures so far, which does not depend on which departure belongs to which arrival; the count can peak only right after an arrival, so checking after each arrival finds the maximum. |

---

## 🎯 12. Interview Talking Points

1. *"Platforms ki zarurat = ek saath station par maujood trains ki max ginti."*
2. *"Ye ginti sirf aane aur jaane ke events ki ginti par depend karti hai, to arrival aur departure ko alag sort kar sakta hu."*
3. *"Do pointers se timeline chalata hu: pehle jo event ho. Arrival par count badhta hai aur max update hota hai, departure par ghat'ta hai."*
4. *"Tie: GFG me arrival == departure par alag platform chahiye, isliye `<=`. LC 253 me same room reuse hota hai, isliye wahan `<`."*
5. *"Time O(n log n), space O(1). Heap ya difference array se bhi ho sakta hai."*
6. *"Peak hamesha kisi arrival ke baad aata hai, isliye `maxi` sirf arrival par update karta hu."*

---

## ✅ 13. Final Revision Checklist

- [ ] Platforms = max simultaneous trains
- [ ] Arrivals aur departures **alag sort**
- [ ] `arr[i] <= dep[j]` → arrival (GFG tie rule), warna departure
- [ ] `maxi` arrival par update
- [ ] GFG (`<=`) vs LC 253 (`<`) ka farak
- [ ] Heap aur difference array alternatives yaad hain
- [ ] Dry run Example 1 (`3`) bina dekhe kar sakta hu

> **Memory hook:** 🚉 *"Aana +1, jaana −1, max yaad rakho. Tie pe GFG me aane wala pehle."*
