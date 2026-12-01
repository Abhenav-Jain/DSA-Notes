# 🔢 LeetCode 1201 — Ugly Number III

> **Difficulty:** Medium  |  **Pattern:** Binary Search on Answer + Inclusion-Exclusion  |  **Time:** O(log R)  |  **Space:** O(1)

---

## 🏷️ Tags

`Math` · `Binary Search` · `Binary Search on Answer` · `Number Theory` · `LCM / GCD` · `Inclusion-Exclusion`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Ugly number | Wo positive integer jo `a`, `b` **ya** `c` me se kisi se divisible ho |
| Goal | **`n`-th** ugly number |
| ⚠️ `n` bahut bada (`10⁹`) | List banake sort/merge karna **impossible** |
| Core idea | `count(x)` = `x` tak kitne ugly numbers hain (O(1) formula) |
| `count(x)` formula | `x/a + x/b + x/c − x/lcm(a,b) − x/lcm(b,c) − x/lcm(a,c) + x/lcm(a,b,c)` |
| Search | Sabse chhota `x` jahan `count(x) >= n` (**lower bound**) |
| Range | `1` se `2×10⁹` (problem guarantee deti hai) |
| ⚠️ Type | `long long` (lcm bada ho sakta hai, `≤ 10¹⁸`) |

**One-liner:** *"x tak kitne ugly hain, ye O(1) me nikalo (inclusion-exclusion). Phir smallest x dhundo jahan count >= n, binary search se."*

---

## 📝 1. Problem Statement

**Ugly number** = positive integer jo `a`, `b` ya `c` me se kisi ek se bhi **divisible** ho.

`n`, `a`, `b`, `c` diye hain. **`n`-th ugly number** return karo.

**Constraints:** `1 <= n, a, b, c <= 10⁹`, `1 <= a * b * c <= 10¹⁸`, answer `[1, 2 × 10⁹]` me aayega.

### Examples

| `n` | `a, b, c` | Output | Ugly numbers (order me) |
|---|---|---|---|
| 3 | 2, 3, 5 | 4 | 2, 3, **4**, 5, 6, 8, 9, 10, ... |
| 4 | 2, 3, 4 | 6 | 2, 3, 4, **6**, 8, 9, 10, 12, ... |
| 5 | 2, 11, 13 | 10 | 2, 4, 6, 8, **10**, 11, 12, ... |

---

## 🧠 2. Core Intuition

### Seedha generate kyun nahi?

`n` `10⁹` tak ja sakta hai. Teen sorted sequences (multiples of a, b, c) ko merge karke `n`-th tak jaana **O(n)** hoga, jo `10⁹` pe **TLE**.

### "Count karo, search karo" ka idea

Mushkil sawal: *"n-th ugly number kaunsa hai?"*
Aasan sawal: *"x tak kitne ugly numbers hain?"* (O(1) me nikal sakta hai)

Aasan sawal ko binary search me daalo:

```
count(x) non-decreasing hai (x badhne par count kam nahi hota)
→ sabse chhota x dhundo jahan count(x) >= n
```

### Counting: Inclusion-Exclusion

`x` tak `a` ke multiples = `x / a` (integer division). Par agar seedha jod do:

```
x/a + x/b + x/c   → ⚠️ jo number do ya teen ke multiple hain wo kai baar gin jaate hain
```

Venn diagram socho:

```
        ┌───────────────┐
        │   A    ┌──────┼──────┐
        │     ┌──┼──┐   │      │
        └─────┼─AB─┼───┘      │
              │ ABC │    B    │
        ┌─────┼─────┼─────────┘
        │  AC │ BC  │
        └─────┴─────┘   (C)
```

| Step | Formula |
|---|---|
| Teeno ke multiples jodo | `x/a + x/b + x/c` |
| Do-do ke common (double count) hatao | `− x/lcm(a,b) − x/lcm(b,c) − x/lcm(a,c)` |
| Teeno ke common (ab zyada hat gaya) wapas jodo | `+ x/lcm(a,b,c)` |

**Kyun lcm?** Jo number `a` aur `b` dono se divisible ho wo `lcm(a,b)` ka multiple hota hai (`a*b` ka nahi!). Isliye overlap `x / lcm(a,b)` hai.

---

## 💻 3. Solution (aapka version)

```cpp
class Solution {
public:
    typedef long long ll;
    ll ab, bc, ca, abc;

    ll count_ugly_numbers(ll n, ll a, ll b, ll c) {
        ll count = n/a + n/b + n/c;          // singles

        count -= n/ab;                       // pairs hatao
        count -= n/bc;
        count -= n/ca;

        count += n/abc;                      // triple wapas jodo
        return count;
    }
    int nthUglyNumber(int n, int a, int b, int c) {
        ab = lcm(1LL*a, 1LL*b);
        bc = lcm(1LL*b, 1LL*c);
        ca = lcm(1LL*a, 1LL*c);
        abc = lcm(1LL*ab, 1LL*c);            // lcm(a,b,c) = lcm(lcm(a,b), c)
        ll l = 1;
        ll r = 2e9;
        ll result = 2e9;
        while (l <= r) {
            ll mid = (l + (r - l) / 2);
            if (count_ugly_numbers(mid, a, b, c) >= n) {
                result = mid;                // yeh mid answer ho sakta hai
                r = mid - 1;                 // aur chhota dhundo
            } else {
                l = mid + 1;                 // mid kaafi chhota hai
            }
        }
        return result;
    }
};
```

### ✅ Kya achha hai

- **`1LL * a`** se `lcm` `long long` me hota hai. `int` me overflow hota (lcm `10¹⁸` tak ja sakta hai).
- `abc = lcm(ab, c)` sahi hai: `lcm(a,b,c) = lcm(lcm(a,b), c)`.
- **Lower-bound pattern** (`result = mid; r = mid - 1`) bilkul sahi.
- `mid = l + (r - l)/2` overflow-safe.
- Member variables (`ab`, `bc`, ...) har call me dobara set hote hain, to purani state ka koi risk nahi.
- Final `return result` (`≤ 2×10⁹ < 2³¹ − 1`) `int` me fit hota hai.

### 📝 Note: `std::lcm` kahan se?

`std::lcm` **C++17** ka `<numeric>` me hai (LeetCode pe available hai). Agar available na ho:

```cpp
ll lcm(ll x, ll y) { return x / __gcd(x, y) * y; }   // pehle divide, phir multiply (overflow se bachav)
```

---

## 🔬 4. Binary Search Sahi Kyun Hai?

### `count(x)` monotonic hai

`x` badhne par ugly numbers ki ginti **ghat nahi sakti**. Isliye binary search laga sakte hain.

### Smallest `x` with `count(x) >= n` khud ugly kyun hota hai?

`count(x) − count(x−1)` = 1 agar `x` ugly hai, warna 0.

Maan lo `x` sabse chhota hai jahan `count(x) >= n`. Tab `count(x−1) < n <= count(x)`. Matlab `count` `x` pe badha hai, yaani **`x` khud ugly hai**, aur use exactly `n`-th ugly number hona chahiye. ✅

### Upper bound `2×10⁹`

Problem guarantee deti hai ki answer `[1, 2×10⁹]` me hai. (Bina guarantee ke safe upper bound `n × min(a,b,c)` hota, jo `≤ 10¹⁸` me `long long` me fit hota hai.)

---

## 🔍 5. Dry Runs

### Example 1: `n = 3`, `a = 2, b = 3, c = 5`

Pehle LCMs: `ab = 6`, `bc = 15`, `ca = 10`, `abc = 30`.

`count(x) = x/2 + x/3 + x/5 − x/6 − x/15 − x/10 + x/30`

**count ka sanity check:**

| `x` | singles `x/2 + x/3 + x/5` | pairs `x/6 + x/15 + x/10` | triple `x/30` | `count(x)` | Asli ugly numbers `≤ x` |
|---|---|---|---|---|---|
| 3 | 1 + 1 + 0 = 2 | 0 | 0 | **2** | {2, 3} ✓ |
| 4 | 2 + 1 + 0 = 3 | 0 | 0 | **3** | {2, 3, 4} ✓ |
| 6 | 3 + 2 + 1 = 6 | 1 + 0 + 0 = 1 | 0 | **5** | {2,3,4,5,6} ✓ |
| 10 | 5 + 3 + 2 = 10 | 1 + 0 + 1 = 2 | 0 | **8** | {2,3,4,5,6,8,9,10} ✓ |

(`x = 6` pe: `6` do baar gina gaya (2 se aur 3 se), isliye `x/6 = 1` hataya. Yeh inclusion-exclusion ka kamaal hai.)

**Binary search (samajhne ke liye range `[1, 10]` maan lo; asli code `[1, 2×10⁹]` me chalta hai):**

| `l` | `r` | `mid` | `count(mid)` | `>= 3`? | Action | `result` |
|---|---|---|---|---|---|---|
| 1 | 10 | 5 | 2+1+1 − 0 = **4** | Haan | `result = 5`, `r = 4` | 5 |
| 1 | 4 | 2 | 1+0+0 = **1** | Nahi | `l = 3` | 5 |
| 3 | 4 | 3 | **2** | Nahi | `l = 4` | 5 |
| 4 | 4 | 4 | **3** | Haan | `result = 4`, `r = 3` | **4** |
| 4 | 3 | | | | loop khatam | **4** ✅ |

Answer = **4** ✅

### Example 2: `n = 4`, `a = 2, b = 3, c = 4` → `6`

Yahan `c = 4` `a = 2` ka multiple hai, to **lcm trick** dikhta hai:

`ab = 6`, `bc = 12`, `ca = lcm(2,4) = 4` (⚠️ `a*c = 8` nahi!), `abc = lcm(6, 4) = 12`.

| `x` | singles | pairs | triple | `count(x)` |
|---|---|---|---|---|
| 5 | 2 + 1 + 1 = 4 | `5/6 + 5/12 + 5/4` = 0 + 0 + 1 = 1 | 0 | **3** |
| 6 | 3 + 2 + 1 = 6 | `6/6 + 6/12 + 6/4` = 1 + 0 + 1 = 2 | 0 | **4** |

Sabse chhota `x` jahan `count >= 4` → **6** ✅

> 💡 Agar `ca` ke liye `a*c = 8` use karte to `4` ka overlap (jo 2 aur 4 dono ka multiple hai) hat'ta hi nahi aur count galat aata. **Hamesha lcm.**

---

## ⏱️ 6. Complexity

| | Value | Reason |
|---|---|---|
| **Time** | O(log R) | Binary search ~ `log₂(2×10⁹) ≈ 31` iterations, har iteration me count O(1) |
| **Space** | O(1) | Sirf kuch variables |
| LCM precompute | O(log max(a,b,c)) | GCD ki wajah se |

---

## 🧰 7. "Binary Search on Answer" Template (Counting Version)

Jab sawal **"k-th smallest element jo kisi property wala ho"** ho aur `count(x)` (x tak kitne) nikalna aasan ho:

```cpp
long long lo = LOW, hi = HIGH, ans = HIGH;
while (lo <= hi) {
    long long mid = lo + (hi - lo) / 2;
    if (count(mid) >= k) {      // mid ya usse chhota answer ho sakta hai
        ans = mid;
        hi = mid - 1;
    } else {
        lo = mid + 1;
    }
}
return ans;
```

| Problem | `count(x)` kya hai |
|---|---|
| **1201. Ugly Number III** | `x` tak a/b/c ke multiples (inclusion-exclusion) |
| **878. Nth Magical Number** | `x` tak a/b ke multiples (`x/a + x/b − x/lcm`) |
| **668. Kth Smallest in Multiplication Table** | Table me `<= x` entries ki ginti |
| **719. K-th Smallest Pair Distance** | `<= x` distance wale pairs |
| **378. Kth Smallest Element in Sorted Matrix** | Matrix me `<= x` elements |

---

## ⚠️ 8. Common Mistakes

1. **`int` use karna.** `lcm` aur `x` ke divisions me overflow. `long long` zaroori.
2. **`lcm` ki jagah `a*b` use karna.** Overlap galat hota hai (Example 2).
3. **`+ n/abc` bhoolna.** Triple common teen baar gina, teen baar hataya, ab ek baar wapas jodna hai.
4. **`lcm(a,b,c)` ko `a*b*c / gcd(...)` jaisa galat nikalna.** Sahi: `lcm(lcm(a,b), c)`.
5. **Binary search ka direction galat** (`count > n` ya `result` ki jagah `l` return karna bina soche).
6. **Upper bound chhota rakhna.** Answer `2×10⁹` tak ja sakta hai.
7. **`mid` ko `(l + r) / 2` likhna** jab `l + r` overflow kar sakta ho (yahan `long long` me safe, par `l + (r-l)/2` best practice).
8. **Linear generation / heap use karna** (LC 264 jaisa). `n = 10⁹` pe TLE.
9. **lcm ko `int` me store karna.** `ab`, `bc`, ... `ll` hone chahiye.

---

## 🧪 9. Edge Cases Checklist

- [ ] `n = 1` → `min(a, b, c)`
- [ ] `a = 1` (ya koi bhi 1) → answer `n`
- [ ] `a = b = c` → answer `n * a`
- [ ] Ek number doosre ka multiple (`a=2, c=4`) → lcm trick (Example 2)
- [ ] Pairwise coprime numbers (`2, 3, 5`)
- [ ] Bahut bade `a, b, c` (`10⁶` ke aas-paas, lcm `10¹⁸` tak)
- [ ] `n = 10⁹` aur chhote `a, b, c` → answer upper bound ke paas
- [ ] LCMs `2×10⁹` se bade (`x / lcm = 0` hona chahiye, koi crash nahi)

---

## 🔗 10. Related Problems

| Problem | Link in concept |
|---|---|
| **878. Nth Magical Number** | **Bilkul wahi idea**, bas 2 numbers (`a`, `b`) |
| **264. Ugly Number II** | Fixed primes 2, 3, 5, `n` chhota (`1690`), DP/heap se |
| **263. Ugly Number** | Check karna ki number ugly hai ya nahi |
| **313. Super Ugly Number** | k primes ke saath, heap/DP |
| **875. Koko Eating Bananas** | Binary search on answer (feasibility) |
| **1011. Capacity To Ship Packages Within D Days** | Binary search on answer |
| **410. Split Array Largest Sum** | Binary search on answer |
| **668. Kth Smallest Number in Multiplication Table** | Counting + binary search |

> ⚠️ **Dhyan:** 264 aur 1201 ka naam milta hai par definition alag hai. 264 me "ugly" = sirf primes 2, 3, 5 ke factors wale numbers. 1201 me "ugly" = a/b/c me se kisi se **divisible**.

---

## 🎯 11. Interview Talking Points

1. *"`n` `10⁹` tak ja sakta hai, to ugly numbers generate nahi kar sakta. Answer pe binary search lagaunga."*
2. *"`count(x)` = `x` tak ugly numbers ki ginti. Yeh monotonic hai, to binary search valid hai."*
3. *"`count(x)` inclusion-exclusion se nikalta hu: singles minus pair-LCMs plus triple-LCM."*
4. *"Pairs ke liye `a*b` nahi, `lcm(a,b)` use karta hu, kyunki overlap lcm ke multiples ka hota hai."*
5. *"Sabse chhota `x` jahan `count(x) >= n` khud ugly hota hai, kyunki count wahi par badhta hai. Wohi `n`-th ugly number hai."*
6. *"Time O(log R) (~31 iterations), space O(1). `long long` zaroori hai lcm ki wajah se."*

---

## ✅ 12. Final Revision Checklist

- [ ] Count-then-search idea samajh aaya
- [ ] Inclusion-exclusion formula (singles − pairs + triple) yaad hai
- [ ] **lcm** use karna hai, `a*b` nahi
- [ ] `lcm(a,b,c) = lcm(lcm(a,b), c)`
- [ ] Lower-bound binary search (`result = mid; r = mid - 1`)
- [ ] `long long` kyun zaroori hai
- [ ] Smallest `x` with `count >= n` ugly hota hai, uska reason
- [ ] Dry run `n=3, (2,3,5)` → `4` bina dekhe kar sakta hu

> **Memory hook:** 🔢 *"Count nikalo (singles − pairs + triple), phir binary search karo. lcm use karo, long long rakho."*
