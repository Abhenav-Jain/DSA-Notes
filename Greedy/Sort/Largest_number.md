# 🔟 LeetCode 179 — Largest Number

> **Difficulty:** Medium  |  **Pattern:** Greedy with Custom Comparator (Concatenation Order)  |  **Time:** O(n log n · L)  |  **Space:** O(n · L)

---

## 🏷️ Tags

`Array` · `String` · `Greedy` · `Sorting` · `Custom Comparator` · `Exchange Argument`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Goal | Numbers ko jodke **sabse bada number** (string) banao |
| Greedy | Sort karo is rule se: `a` pehle `b` se **agar `a+b > b+a`** (string concatenation) |
| ⚠️ Numeric sort galat | `[3, 30]` → `303` nahi, `330` chahiye |
| ⚠️ Lexicographic sort bhi galat | `[9, 91]` → `919` nahi, `991` chahiye |
| Zero ka case | Sorted ke baad pehla element `0` ho to **sab 0** hain → `"0"` return |
| Comparator | Strict weak ordering chahiye: **`>`** use karo, `>=` nahi |
| Type | Number nahi, **string** me jodo (int me overflow hota hai) |

**One-liner:** *"Do numbers `a`, `b` me se jo pehle rakhne par bada number bane wohi pehle. Is rule se sort karo aur jod do."*

---

## 📝 1. Problem Statement

Non-negative integers ka array `nums` diya hai. Unhe is tarah arrange karo ki **jodne par sabse bada number** bane. Result bahut bada ho sakta hai, isliye **string** me return karo.

**Constraints:** `1 <= nums.length <= 100`, `0 <= nums[i] <= 10⁹`

### Examples

| `nums` | Output | Explanation |
|---|---|---|
| `[10,2]` | `"210"` | `"210"` > `"102"` |
| `[3,30,34,5,9]` | `"9534330"` | Order: `9, 5, 34, 3, 30` |

---

## 🧠 2. Core Intuition

### Seedha sorting kyun fail hoti hai?

| Sort ka tarika | Counter-example | Galat result | Sahi |
|---|---|---|---|
| Numeric descending | `[3, 30]` | `"303"` (30 pehle) | `"330"` |
| Lexicographic descending (string compare) | `[9, 91]` | `"919"` (`"91"` > `"9"` kyunki `"9"` ka prefix hai) | `"991"` |

Dono me problem ye hai ki **numbers ki lengths alag** hoti hain.

### Sahi tarika: dono order try karo

Do numbers `a` aur `b` ke liye **dono jodke dekho**:

```
a + b  vs  b + a        (string concatenation)
```

Jo bada ho, wohi order sahi hai.

```
a = 3, b = 30:   "3"+"30" = "330"   vs   "30"+"3" = "303"   → "330" bada → 3 pehle
a = 9, b = 91:   "9"+"91" = "991"   vs   "91"+"9" = "919"   → "991" bada → 9 pehle
```

### Greedy choice

> Final answer me **kisi bhi do adjacent numbers `a`, `b`** ke liye `a+b >= b+a` hona chahiye. Warna unhe swap karne se number bada ho jaata.

Isi rule ko comparator bana ke sort kar do.

---

## 🔬 3. Proof: Yeh Comparator Valid Kyun Hai? (Transitivity)

`std::sort` ko **strict weak ordering** chahiye, yani comparator transitive hona chahiye. Concatenation wala rule transitive hai ya nahi, yeh sochna zaroori hai.

### Algebra

Maan lo `a` ke `la` digits hain aur `b` ke `lb` digits. Tab:

```
a + b  (concat)  =  a · 10^lb + b
b + a  (concat)  =  b · 10^la + a
```

Is liye:

```
a+b > b+a
⟺  a · 10^lb + b  >  b · 10^la + a
⟺  a · (10^lb − 1)  >  b · (10^la − 1)
⟺  a / (10^la − 1)  >  b / (10^lb − 1)
```

### Key trick

Har number ke liye ek **real-valued key** define karo:

```
key(x) = x / (10^len(x) − 1)
```

(Yeh basically `0.xxxxxx...` ka repeating decimal hai, jaise `3 → 0.3333...`, `30 → 0.303030...`.)

Ab `a` ko `b` se pehle rakhna ⟺ `key(a) > key(b)`. Real numbers ki tulna **hamesha transitive** hoti hai, to comparator bhi transitive hai. ✅

### Example: `[3,30,34,5,9]`

| Number | `key = x / (10^len − 1)` | Value |
|---|---|---|
| 9 | 9 / 9 | **1.0000** |
| 5 | 5 / 9 | **0.5556** |
| 34 | 34 / 99 | **0.3434** |
| 3 | 3 / 9 | **0.3333** |
| 30 | 30 / 99 | **0.3030** |

Descending key order: `9, 5, 34, 3, 30` → `"9534330"` ✅

### Exchange argument (greedy ka proof)

Optimal arrangement me agar koi adjacent pair `(a, b)` ho jisme `b+a > a+b`, to unhe swap karne se **poora number bada** ho jaata (baaki hisse same rehte hain, sirf wo do blocks badalte hain). To optimal arrangement me har adjacent pair `a+b >= b+a` ko satisfy karta hai. Transitive order ke saath yeh poori sorted sequence ban jaati hai, jo unique (up to ties) maximum hai. ✅

---

## 💻 4. Solution: Custom Comparator (aapka version)

```cpp
class Solution {
public:
    string largestNumber(vector<int>& nums) {
        int n = nums.size();
        auto lambda = [](int& a, int& b) {
            string str1 = to_string(a) + to_string(b);
            string str2 = to_string(b) + to_string(a);
            return str1 > str2;                          // a pehle agar a+b bada
        };
        sort(nums.begin(), nums.end(), lambda);
        string largest_number = "";
        if (nums[0] == 0) {
            return "0";                                  // sabse bada 0 → sab 0
        }
        for (int i = 0; i < n; i++) {
            largest_number += to_string(nums[i]);
        }
        return largest_number;
    }
};
```

### ✅ Kya achha hai

- Comparator bilkul sahi (`a+b > b+a`), aur **strict `>`** hai.
- **All-zeros check** sahi hai: sorted order me pehla element sabse bada hota hai. Agar wahi `0` hai to baaki bhi sab `0` hain. Output `"000"` ki jagah `"0"` milta hai.
- Pehle sort, phir check, phir join. Order sahi.

### 📌 Chhoti suggestions

1. **Comparator me `const` references:** `const int& a, const int& b`. Aapka non-const `int&` LeetCode pe chal jaata hai, par standard me comparator ko const refs lene chahiye.
2. **Har comparison me `to_string` calls.** Sort me `O(n log n)` comparisons hote hain, har ek me 4 `to_string`. Pehle ek baar saare numbers ko strings me badal lo (neeche optimized version).

---

## 🧹 5. Optimized Version: Pehle Strings Banao

```cpp
class Solution {
public:
    string largestNumber(vector<int>& nums) {
        vector<string> s;
        for (int x : nums) s.push_back(to_string(x));        // ek baar conversion

        sort(s.begin(), s.end(), [](const string& a, const string& b) {
            return a + b > b + a;                            // concatenation order
        });

        if (s[0] == "0") return "0";                         // sab zero

        string ans;
        for (const string& x : s) ans += x;
        return ans;
    }
};
```

---

## 🔍 6. Dry Runs

### Example 1: `[10, 2]` → `"210"`

| Pair `(a, b)` | `a+b` | `b+a` | Kaun pehle? |
|---|---|---|---|
| `(10, 2)` | `"102"` | `"210"` | `"210"` bada → **2 pehle** |

Sorted: `[2, 10]` → `"2" + "10"` = **`"210"`** ✅

### Example 2: `[3, 30, 34, 5, 9]` → `"9534330"`

Key comparisons:

| Pair | `a+b` | `b+a` | Result |
|---|---|---|---|
| `(9, 5)` | `"95"` | `"59"` | 9 pehle |
| `(5, 34)` | `"534"` | `"345"` | 5 pehle |
| `(34, 3)` | `"343"` | `"334"` | 34 pehle |
| `(3, 30)` | `"330"` | `"303"` | 3 pehle |

Chain: `9 ≻ 5 ≻ 34 ≻ 3 ≻ 30`

Sorted: `[9, 5, 34, 3, 30]` → `"9"+"5"+"34"+"3"+"30"` = **`"9534330"`** ✅

### Example 3 (all zeros): `[0, 0]` → `"0"`

Comparator: `"00"` vs `"00"` barabar, order kuch bhi. Sorted `[0, 0]`, `nums[0] == 0` → return **`"0"`** ✅ (warna `"00"` aata)

### Example 4 (prefix wale): `[12, 121]` → `"12121"`

`"12"+"121"` = `"12121"` vs `"121"+"12"` = `"12112"` → `"12121"` bada → **12 pehle** → `"12121"` ✅

---

## ⏱️ 7. Complexity

| | Value | Reason |
|---|---|---|
| **Time** | O(n log n · L) | `n log n` comparisons, har comparison me `L` (≤ 10) digits ki concatenation |
| **Space** | O(n · L) | Strings ka array |

`n ≤ 100`, `L ≤ 10`, to bahut chhota.

---

## ⚠️ 8. Common Mistakes

1. **Numeric descending sort.** `[3,30]` galat (`303`).
2. **Plain string lexicographic sort.** `[9,91]` galat (`919`).
3. **All zeros ka case bhoolna.** `"000"` return ho jaata hai.
4. **Comparator me `>=` likhna.** Strict weak ordering toot'ti hai, UB ya crash ka risk. `>` hi use karo.
5. **Concatenated result ko `long long` me banana.** `10⁹` aur `10⁹` jodne par 20 digits (`>9.2×10¹⁸`), overflow. Strings me hi kaam karo.
6. **Comparator me non-const references.** Compile ho jaata hai par standard-compliant nahi.
7. **Sort ke bajaye brute force permutations.** `n!`, TLE.
8. **Leading zeros check galat jagah.** Check **sort ke baad** `nums[0] == 0`, pehle nahi.

---

## 🧪 9. Edge Cases Checklist

- [ ] Ek hi element → wahi number string me
- [ ] Sab zeros (`[0,0,0]`) → `"0"`
- [ ] Zero ke saath aur numbers (`[0, 1]` → `"10"`)
- [ ] Ek number doosre ka prefix (`[3,30]`, `[9,91]`, `[12,121]`)
- [ ] Same digits wale numbers (`[111, 11]`)
- [ ] Duplicates (`[5, 5, 5]`)
- [ ] `10⁹` (10 digits)
- [ ] Single digit numbers (sirf descending)

---

## 🔗 10. Related Problems

| Problem | Link in concept |
|---|---|
| **402. Remove K Digits** | Digits ke saath lexicographic greedy |
| **316. Remove Duplicate Letters** | Lexicographically smallest, stack + greedy |
| **1029. Two City Scheduling** | Sort by relative key (difference) |
| **2136. Earliest Possible Day of Full Bloom** | Custom ordering + exchange argument |
| **406. Queue Reconstruction by Height** | Sort with a custom rule + insertion |
| **937. Reorder Data in Log Files** | Custom comparator sorting |
| **Smallest number by concatenation (GFG)** | Wahi rule, bas `a+b < b+a` |

> 💡 **Variant:** Sabse chhota number chahiye to comparator `a+b < b+a` kar do (aur leading zero ka dhyan rakho).

---

## 📋 11. Tracker ke liye Ready-to-Paste Entries (Problem #4)

| Column | Entry |
|---|---|
| **Greedy choice (1 line)** | Sort numbers as strings with the rule "a goes before b if a+b > b+a", then join them. |
| **Wrong greedy / counter-example** | Plain numeric or lexicographic sort: `[3,30]` gives "303" instead of "330", and `[9,91]` gives "919" instead of "991". |
| **Proof sketch (exchange argument)** | Swapping an adjacent pair with b+a > a+b makes the number larger, so an optimal order has a+b >= b+a for every adjacent pair; that rule is transitive (it compares x / (10^len(x) − 1)), so sorting by it is globally optimal. |

---

## 🎯 12. Interview Talking Points

1. *"Alag lengths ki wajah se numeric ya string sort galat hai. Do numbers ke liye dono concatenation order dekhne padte hain."*
2. *"Comparator: `a` pehle `b` se agar `a+b > b+a`. Isse sort karke jod deta hu."*
3. *"Proof: adjacent pair swap karne se bada number banta ho to swap faydemand hai. Aur yeh order transitive hai kyunki yeh `x / (10^len − 1)` ko compare karta hai."*
4. *"All zeros ka case alag: sorted ke baad pehla element 0 ho to `"0"` return."*
5. *"Strings me kaam karta hu kyunki concatenation int/long long me overflow karega."*
6. *"Time O(n log n · L), space O(n · L)."*

---

## ✅ 13. Final Revision Checklist

- [ ] Comparator: `a + b > b + a` (strings)
- [ ] Numeric aur lexicographic sort kyun galat, counter-example yaad hai
- [ ] Transitivity ka reason (`x / (10^len − 1)`)
- [ ] Strict `>` (kabhi `>=` nahi)
- [ ] Sort ke baad `nums[0] == 0` → `"0"`
- [ ] Comparator me `const` references
- [ ] Dry run `[3,30,34,5,9]` → `"9534330"` bina dekhe kar sakta hu

> **Memory hook:** 🔟 *"Dono order jodke dekho, jo bada ho wo pehle. Sab zero hon to sirf '0'."*
