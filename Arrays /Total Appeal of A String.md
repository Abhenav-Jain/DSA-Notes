# 🔤 LeetCode 2262 — Total Appeal of A String

> **Difficulty:** Hard  |  **Pattern:** Contribution Technique (Count Each Position's Contribution)  |  **Time:** O(n)  |  **Space:** O(26) = O(1)

---

## 🏷️ Tags

`String` · `Hash Table` · `Dynamic Programming` · `Contribution Technique` · `Counting` · `Last Occurrence`

> ℹ️ Yeh **greedy nahi**, balki **counting / contribution** wali problem hai. Par 828, 907, 2104 jaisi bahut saari Hard problems isi soch pe chalti hain, isliye yeh pattern seekhna bahut kaam ka hai.

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Appeal | Substring me **distinct characters** ki ginti |
| Goal | **Saare substrings** ke appeal ka sum |
| Brute force | Saare `O(n²)` substrings, har ek ka appeal → `O(n³)` ya `O(n²)` |
| 🔑 Soch ulti karo | Har **substring** ka appeal nikalne ke bajaye, har **position** pooch: *"kitne substrings me tum apne character ke pehle occurrence ho?"* |
| Formula | Position `i` ke liye: **`(i − last[c]) × (n − i)`** |
| Kyun | Start `(last[c], i]` me (`i − last[c]` choices), end `[i, n−1]` me (`n − i` choices) |
| Update | `last[c] = i` (formula **ke baad**) |
| Type | **`long long`** (answer ~`10¹¹`) |

**One-liner:** *"Har character ko us substring me gino jahan wo apne type ka pehla ho. Pehle ka matlab: uske left me same character na ho."*

---

## 📝 1. Problem Statement

Ek string ka **appeal** = usme **distinct characters** ki ginti. Jaise `"abbca"` ka appeal 3 (`a`, `b`, `c`).

Lowercase letters ki string `s` di hai. `s` ke **saare substrings ke appeal ka sum** return karo.

**Constraints:** `1 <= s.length <= 10⁵`, `s` lowercase letters ki hai.

### Examples

| `s` | Output | Explanation |
|---|---|---|
| `"abbca"` | 28 | Length 1: 5 substrings → 5. Length 2: `ab=2, bb=1, bc=2, ca=2` → 7. Length 3: `abb=2, bbc=2, bca=3` → 7. Length 4: `abbc=3, bbca=3` → 6. Length 5: `abbca=3` → 3. Total `5+7+7+6+3 = 28` |
| `"code"` | 20 | Sab chars alag: har substring ka appeal = uski length. `4·1 + 3·2 + 2·3 + 1·4 = 20` |

---

## 🧠 2. Core Intuition

### Seedha: har substring ka appeal jodo

`O(n²)` substrings hain, aur `n = 10⁵` pe `10¹⁰` bahut zyada. Alag soch chahiye.

### 🔑 Sum ko ulta karke dekho (Contribution Technique)

Kisi substring ka appeal = **distinct chars ki ginti** = **un positions ki ginti jo apne character ka pehla occurrence hain us substring me**.

```
substring "abbca":
   a b b c a
   ✓ ✓ ✗ ✓ ✗     ← ✓ = us char ka pehla occurrence is substring me → appeal = 3
```

To:

```
Total = Σ over all substrings (appeal)
      = Σ over all positions p ( kitne substrings me p "pehla occurrence" hai )
```

Ab har position `p` alag sawal hai, jo O(1) me solve hota hai.

### Position `i` kitne substrings me "pehla" hai?

Maan lo `s[i] = c`, aur `c` ka pichhla occurrence index `last[c]` par tha (na ho to `-1`).

Substring `[L, R]` me `i` apne char `c` ka **pehla** tabhi hai jab:

| Shart | Matlab | Choices |
|---|---|---|
| `L <= i` | Substring `i` ko cover kare | |
| `L > last[c]` | `i` ke **left me `c` na aaye** (warna wo pehla hota) | `L` ∈ `(last[c], i]` → **`i − last[c]`** choices |
| `R >= i` | Substring `i` tak jaaye | `R` ∈ `[i, n−1]` → **`n − i`** choices |

Left aur right independent hain, to multiply:

```
contribution(i) = (i − last[c]) × (n − i)
```

### Diagram: `"abbca"`, `i = 2` (dusra `b`)

```
index:   0   1   2   3   4
char:    a   b   b   c   a
              ↑   ↑
          last[b]=1  i=2

L ∈ (1, 2] → L = 2          → 1 choice   (i − last = 2 − 1 = 1)
R ∈ [2, 4] → R = 2,3,4      → 3 choices  (n − i = 5 − 2 = 3)
contribution = 1 × 3 = 3    → substrings: "b", "bc", "bca"
```

`L = 1` allowed nahi, kyunki tab pehla `b` (index 1) bhi substring me hota aur index 2 "pehla" na rehta.

---

## 💻 3. Solution A: Most Brute Force (aapka pehla version)

```cpp
class Solution {
public:
    long long findappeal(string str) {
        int n = str.size();
        vector<int> char_map(26, 0);
        for (int i = 0; i < n; i++) {
            char c = str[i];
            char_map[c - 'a']++;
        }
        int cnt = 0;
        for (int i = 0; i < 26; i++) {
            if (char_map[i] != 0) {
                cnt++;
            }
        }
        return cnt;
    }
    long long appealSum(string s) {
        long long cnt = 0;
        int n = s.length();
        for (int i = 0; i < n; i++) {
            string temp = "";
            for (int j = i; j < n; j++) {
                temp += s[j];
                cnt += findappeal(temp);              // har substring ka appeal scratch se
            }
        }
        return cnt;
    }
};
```

| | Value |
|---|---|
| **Time** | **O(n³)** (`O(n²)` substrings × `O(n)` har ka appeal) |
| **Space** | O(n) (`temp`) |
| Kab chalega | `n` ~ 100-200 tak |

⚠️ `findappeal(string str)` **string by value** leta hai (har baar poori copy). Phir bhi complexity wahi rehti, par aur slow.

---

## 💻 4. Solution B: Faster Brute Force (aapka doosra version)

```cpp
class Solution {
public:
    long long appealSum(string s) {
        long long cnt = 0;
        int n = s.length();
        for (int i = 0; i < n; i++) {
            vector<int> char_map(26, 0);
            int unique = 0;
            for (int j = i; j < n; j++) {
                if (char_map[s[j] - 'a'] == 0) {
                    unique++;                          // naya distinct char
                }
                char_map[s[j] - 'a']++;
                cnt += unique;                         // substring [i..j] ka appeal
            }
        }
        return cnt;
    }
};
```

### ✅ Improvement

Fixed `i` ke liye `j` badhate hue **appeal incrementally** update hota hai (agar `s[j]` pehli baar dikha to `unique++`). Har substring ka appeal **O(1)** me.

| | Value |
|---|---|
| **Time** | **O(n²)** (+ `O(26n)` map creation) |
| **Space** | O(26) |
| `n = 10⁵` | `10¹⁰` operations → **TLE** ❌ |

---

## 💻 5. Solution C: Optimal, Contribution (aapka teesra version) ⭐

```cpp
class Solution {
public:
    long long appealSum(string s) {
        int n = s.length();
        long long result = 0;
        vector<int> last_idx(26, -1);                  // har char ka pichhla index, -1 = nahi mila
        for (int i = 0; i < n; i++) {
            int ch = s[i] - 'a';
            int leftStart = i - last_idx[ch];          // L ke choices
            int rightEnd = n - i;                      // R ke choices
            result += 1LL * leftStart * rightEnd;      // contribution(i)
            last_idx[ch] = i;                          // ab is char ka latest index
        }
        return result;
    }
};
```

### ✅ Kya achha hai

- **`1LL * leftStart * rightEnd`:** product `2.5×10⁹` tak ja sakta hai, jo `int` me overflow karta. `1LL` se `long long`. 
- **`last_idx[ch] = i` formula ke baad:** pehle contribution nikalo (purane `last` ke saath), phir update. Order sahi.
- Initial `-1` se pehla occurrence ka `leftStart = i + 1` (poore prefix me koi bhi start chalega).
- `O(n)` time, `O(26)` space.

---

## 🔍 6. Dry Runs

### Example 1: `s = "abbca"`, `n = 5` → `28`

| `i` | `s[i]` | `last[c]` (pehle) | `leftStart = i − last` | `rightEnd = n − i` | Contribution | Running sum |
|---|---|---|---|---|---|---|
| 0 | a | −1 | 1 | 5 | **5** | 5 |
| 1 | b | −1 | 2 | 4 | **8** | 13 |
| 2 | b | 1 | 1 | 3 | **3** | 16 |
| 3 | c | −1 | 4 | 2 | **8** | 24 |
| 4 | a | 0 | 4 | 1 | **4** | **28** |

Answer = **28** ✅

**Check karne ke liye `i = 4` (dusra `a`):** `last[a] = 0`, to `L ∈ {1,2,3,4}` (4 choices), `R = 4` (1 choice). Substrings: `"bbca"`, `"bca"`, `"ca"`, `"a"` (ye 4 substrings me yeh `a` pehla hai, kyunki `L = 0` hota to index 0 ka `a` pehla hota).

### Example 2: `s = "code"`, `n = 4` → `20`

Sab chars alag, `last = −1` hamesha: `contribution(i) = (i + 1)(n − i)`.

| `i` | `(i+1)` | `(n−i)` | Contribution |
|---|---|---|---|
| 0 | 1 | 4 | 4 |
| 1 | 2 | 3 | 6 |
| 2 | 3 | 2 | 6 |
| 3 | 4 | 1 | 4 |

Total = **20** ✅

---

## 🔁 7. Alternative View: DP (Substrings ending at `i`)

`cur[i]` = **`i` par khatam hone wale saare substrings ka appeal sum**. Answer = `Σ cur[i]`.

**Transition:** `s[i]` ko har substring `[L, i-1]` ke aage jodo.

- Agar `L <= last[c]`: `c` pehle se hai, appeal **same**.
- Agar `L > last[c]`: `c` naya hai, appeal **+1**. Aise `L` ki ginti: `(i − 1) − last[c]`.
- Aur ek naya substring `[i, i]` (appeal 1).

```
cur[i] = cur[i−1] + (i − 1 − last[c]) + 1 = cur[i−1] + (i − last[c])
```

```cpp
long long appealSum(string s) {
    vector<int> last(26, -1);
    long long cur = 0, ans = 0;
    for (int i = 0; i < (int)s.size(); i++) {
        int c = s[i] - 'a';
        cur += i - last[c];       // is index par khatam hone wale substrings ka appeal sum
        ans += cur;
        last[c] = i;
    }
    return ans;
}
```

**`"abbca"` pe check:** `cur` = 1, 3, 4, 8, 12 → sum = **28** ✅

Dono views same hain, bas gino alag tarah se (contribution position-wise, DP end-wise).

---

## ⏱️ 8. Complexity Comparison

| Approach | Time | Space | `n = 10⁵` |
|---|---|---|---|
| A. Most brute force | O(n³) | O(n) | ❌ |
| B. Faster brute force | O(n²) | O(26) | ❌ TLE |
| **C. Contribution (optimal)** | **O(n)** | **O(26)** | ✅ |
| DP (end-wise) | O(n) | O(26) | ✅ |

**Answer ka size:** max `≈ 26 × n(n+1)/2 ≈ 1.3×10¹¹`, **`long long` zaroori**.

---

## 🧰 9. Contribution Technique: Template aur Cousins

> **Idea:** Total ko "har substring ka kuch" ki jagah "har element ka kul contribution" ke roop me likho. Phir har element ka contribution (aksar left choices × right choices) O(1) me nikalo.

| Problem | Har position ka contribution |
|---|---|
| **2262 (yeh)** | `(i − prevSame) × (n − i)` (pehla occurrence) |
| **828. Count Unique Characters of All Substrings** | `(i − prevSame) × (nextSame − i)` (**exactly ek baar** aane wale chars) |
| **907. Sum of Subarray Minimums** | `arr[i] × (i − prevSmaller) × (nextSmaller − i)` (monotonic stack) |
| **2104. Sum of Subarray Ranges** | Max ka sum minus min ka sum, dono contribution se |
| **1856. Maximum Subarray Min-Product** | Min ke contribution + prefix sum |

### 2262 vs 828 (confuse mat hona)

| | Kya gin rahe hain | Right boundary |
|---|---|---|
| **2262** | Distinct chars (pehle occurrence ko) | `n − i` (end kahin bhi) |
| **828** | Chars jo substring me **sirf ek baar** aate hain | `nextSame − i` (agla same char aane se pehle ruk jao) |

---

## ⚠️ 10. Common Mistakes

1. **`int` me multiply karna.** `leftStart × rightEnd` `2.5×10⁹` tak, overflow. `1LL` lagao.
2. **Result ko `int` rakhna.** Total `~10¹¹`.
3. **`last_idx[ch] = i` ko formula se pehle likhna.** Tab `leftStart = 0` ho jaata hai.
4. **`last_idx` ko `0` se initialize karna.** `-1` hona chahiye, warna pehle occurrence ka `leftStart` ek kam aata hai.
5. **`n − i` ki jagah `n − i − 1` ya `n − i + 1`.** Off-by-one. `R ∈ [i, n−1]` → `n − i` choices.
6. **Distinct substrings ki ginti se confuse karna.** Yahan **saare** substrings (duplicate ke saath) ginte hain.
7. **828 ka formula (`nextSame`) yahan lagana.**
8. **Brute force pe ruk jaana.** `n = 10⁵` pe TLE.

---

## 🧪 11. Edge Cases Checklist

- [ ] `n = 1` → `1`
- [ ] Sab same (`"aaaa"`) → `n(n+1)/2` = `10`
- [ ] Sab alag (`"abcd"`) → `n(n+1)(n+2)/6` = `20`
- [ ] Alternating (`"abab"`)
- [ ] Do hi chars baar-baar
- [ ] Max `n = 10⁵` (overflow check)
- [ ] 26 letters repeat hote hue

**Sanity formulas:**
- `"aaaa"`: `4·1... ` → `i=0: 1·4`, `i=1: 1·3`, `i=2: 1·2`, `i=3: 1·1` = `4+3+2+1 = 10` ✅
- `"abcd"`: `1·4 + 2·3 + 3·2 + 4·1 = 20` ✅

---

## 🔗 12. Related Problems

| Problem | Link in concept |
|---|---|
| **828. Count Unique Characters of All Substrings of a Given String** | Bhai problem, `nextSame` ke saath |
| **907. Sum of Subarray Minimums** | Contribution + monotonic stack |
| **2104. Sum of Subarray Ranges** | Max aur min ka contribution |
| **1856. Maximum Subarray Min-Product** | Contribution + prefix sums |
| **1930. Unique Length-3 Palindromic Subsequences** | First/last occurrence ka use |
| **992. Subarrays with K Different Integers** | Distinct count + sliding window |
| **3. Longest Substring Without Repeating Characters** | `last` index ka use |

---

## 🎯 13. Interview Talking Points

1. *"Substring ka appeal distinct chars ki ginti hai, jo wahi hai jitne positions apne char ke pehle occurrence hain us substring me."*
2. *"Sum ko ulta karta hu: har position ke liye ginta hu kitne substrings me wo pehla occurrence hai."*
3. *"Position `i` ke liye start `(last[c], i]` me, end `[i, n−1]` me, to `(i − last[c]) × (n − i)`."*
4. *"`last[c]` ko formula ke baad update karta hu. Time O(n), space O(26)."*
5. *"Answer `10¹¹` tak jaata hai aur product `10⁹` se bada, to `long long`."*
6. *"DP se bhi: `cur[i] = cur[i−1] + (i − last[c])`, answer `Σ cur`."*
7. *"Yeh contribution technique hai, 907 aur 828 isi pattern ke hain."*

---

## ✅ 14. Final Revision Checklist

- [ ] Appeal = distinct count = "pehle occurrence" wale positions ki ginti
- [ ] `contribution(i) = (i − last[c]) × (n − i)`
- [ ] `last` initial `−1`, update **baad me**
- [ ] `long long` aur `1LL *`
- [ ] DP view (`cur[i] = cur[i−1] + (i − last[c])`) pata hai
- [ ] 2262 vs 828 ka farak
- [ ] Dry run `"abbca"` → `28` bina dekhe kar sakta hu

> **Memory hook:** 🔤 *"Har position pooch: main kitne substrings me apne char ka pehla hu? (i − last) × (n − i). Sab jod do."*
