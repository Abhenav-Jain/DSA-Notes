# 💡 LeetCode 319 — Bulb Switcher

> **Difficulty:** Medium  |  **Pattern:** Math / Pattern Spotting (Divisor Parity → Perfect Squares)  |  **Time:** O(1)  |  **Space:** O(1)

---

## 🏷️ Tags

`Math` · `Brainteaser` · `Number Theory` · `Divisors` · `Perfect Squares` · `Simulation → Pattern`

> ℹ️ Yeh greedy nahi, **math/brainteaser** hai. Par iska tareeka (chhote `n` pe simulate karo, pattern pakdo, phir proof karo) har brainteaser me kaam aata hai.

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Round `i` | Har `i`-th bulb ko toggle karo (round 1: saare on) |
| Bulb `k` kab toggle hota hai | Round `d` me, jab **`d` divides `k`**, yani `k` ke **har divisor** par ek baar |
| Final state | Shuru me off. **Odd** baar toggle → **on** |
| Odd divisors | Sirf **perfect squares** ke hote hain |
| Answer | `[1, n]` me perfect squares ki ginti = **`floor(sqrt(n))`** |
| Brute force | Simulation, O(n log n) time, O(n) space (`n = 10⁹` pe fail) |

**One-liner:** *"Bulb `k` utni baar toggle hota hai jitne uske divisors hain. Divisors jode me aate hain, to odd ginti sirf perfect square ki hoti hai. Answer = kitne perfect squares `≤ n`."*

---

## 📝 1. Problem Statement

`n` bulbs hain, shuru me **sab off**.

- **Round 1:** saare bulbs on kar do.
- **Round 2:** har **2nd** bulb ko toggle karo (on ↔ off).
- **Round 3:** har **3rd** bulb ko toggle karo.
- ...
- **Round `n`:** sirf **`n`-th** bulb ko toggle karo.

`n` rounds ke baad **kitne bulbs on** hain?

**Constraints:** `0 <= n <= 10⁹`

### Examples

| `n` | Output | Explanation |
|---|---|---|
| 3 | 1 | `[off,off,off]` → `[on,on,on]` → `[on,off,on]` → `[on,off,off]` |
| 0 | 0 | Koi bulb nahi |
| 1 | 1 | Round 1 me on ho gaya |

---

## 🧠 2. Core Intuition

### Step 1: Chhote `n` pe simulate karo

| `n` | Bulbs on (positions) | Count |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 1 | 1 |
| 3 | 1 | 1 |
| 4 | 1, 4 | 2 |
| 8 | 1, 4 | 2 |
| 9 | 1, 4, 9 | 3 |
| 10 | 1, 4, 9 | 3 |

Pattern: on bulbs ki positions **1, 4, 9, 16, ...**, yani **perfect squares**! 🎯

### Step 2: Kyun? Divisors ka khel

Bulb `k` round `d` me toggle hota hai **agar `d` divides `k`**. To bulb `k` ka toggle count = **`k` ke divisors ki ginti**.

**`n = 10` ke liye (kaun se rounds me toggle hua):**

| Bulb `k` | Divisors (= rounds jisme toggle) | Count | Final |
|---|---|---|---|
| 1 | 1 | **1** (odd) | **ON** ✅ |
| 2 | 1, 2 | 2 | off |
| 3 | 1, 3 | 2 | off |
| 4 | 1, 2, 4 | **3** (odd) | **ON** ✅ |
| 5 | 1, 5 | 2 | off |
| 6 | 1, 2, 3, 6 | 4 | off |
| 7 | 1, 7 | 2 | off |
| 8 | 1, 2, 4, 8 | 4 | off |
| 9 | 1, 3, 9 | **3** (odd) | **ON** ✅ |
| 10 | 1, 2, 5, 10 | 4 | off |

Shuru me off, to **odd** toggles ke baad on. On bulbs: **1, 4, 9** ✅

### Step 3: Odd divisors sirf perfect squares ke kyun?

Divisors **jode me** aate hain: agar `d` divides `k`, to `k/d` bhi divides `k`.

```
k = 12:   (1, 12)  (2, 6)  (3, 4)      → 3 jode = 6 divisors (even)
k = 16:   (1, 16)  (2, 8)  (4, 4)      → 4 apna hi jodidaar hai! → 5 divisors (odd)
```

Jode tab tak alag-alag hote hain jab tak `d ≠ k/d`. Agar `d = k/d`, yani `d² = k`, to wo ek **akela** divisor bachta hai, jo jode me nahi aata.

- `k` perfect square nahi → saare divisors jode me → **even** ginti.
- `k` perfect square → ek akela `√k` bachta hai → **odd** ginti. ✅

### Step 4: Perfect squares ki ginti

`[1, n]` me perfect squares: `1², 2², 3², ..., m²` jahan `m² ≤ n`. Yaani `m = floor(√n)`.

```
Answer = floor(sqrt(n))
```

---

## 💻 3. Solution A: Brute Force Simulation (aapka version)

```cpp
class Solution {
public:
    int bulbSwitch(int n) {
        vector<int> bulbs(n, 0);            // round 1 ke baad saare on (0 = on, 1 = off)
        if (n == 1 || n == 2) {
            return 1;
        }
        for (int i = 1; i < n; i++) {       // rounds 2..n
            int j = -1;
            while (j < n) {
                j += (i + 1);               // har (i+1)-th bulb (0-indexed: index i, 2i+1, ...)
                if (j < n) {
                    if (bulbs[j] == 1) {    // off ho to on
                        bulbs[j] = 0;
                    } else {                // on ho to off
                        bulbs[j] = 1;
                    }
                }
            }
        }
        int cnt = 0;
        for (int i = 0; i < n; i++) {
            if (bulbs[i] == 0) {
                cnt++;                      // on bulbs gino
            }
        }
        return cnt;
    }
};
```

### ✅ Logic sahi hai

- Round 1 ko pehle hi apply maan liya (sab on), phir `i = 1..n-1` ye rounds 2 se `n` tak hain.
- `j` `-1` se shuru, `j += (i+1)` pehle index `i` par jaata hai, jo 0-indexed me **`(i+1)`-th bulb** hai. ✅
- `n == 0` pe `bulbs(0)` khaali, loops skip, `cnt = 0`, to sahi.
- `n == 1 || n == 2` ka shortcut zaroori nahi (sahi hai par hata sakte ho).

### 🔍 Dry Run: `n = 3` (0 = on, 1 = off)

| Step | `bulbs` | Matlab |
|---|---|---|
| Round 1 ke baad | `[0, 0, 0]` | sab on |
| `i = 1` (round 2) | index 1 toggle → `[0, 1, 0]` | bulb 2 off |
| `i = 2` (round 3) | index 2 toggle → `[0, 1, 1]` | bulb 3 off |
| Count `bulbs == 0` | **1** | ✅ |

### ⚠️ Kyun slow hai

| | Value |
|---|---|
| **Time** | O(n log n) (`n/2 + n/3 + ... + n/n` = harmonic sum) |
| **Space** | O(n) |
| `n = 10⁹` | `vector<int>(10⁹)` ≈ **4 GB** → **MLE**, aur time bhi TLE ❌ |

### 🧹 Thoda clean version

```cpp
for (int step = 2; step <= n; step++) {
    for (int idx = step - 1; idx < n; idx += step) {     // har step-th bulb (0-indexed)
        bulbs[idx] ^= 1;                                  // toggle
    }
}
```

---

## 💻 4. Solution B: Optimal, Math (aapka version) ⭐

```cpp
class Solution {
public:
    int bulbSwitch(int n) {
        return sqrt(n);
    }
};
```

### ✅ Kya achha hai

- **O(1) time, O(1) space.**
- `sqrt(n)` ka `double` result `int` me convert hote waqt **truncate** hota hai, yani `floor`. Yehi chahiye.

### 🔬 Precision ki chinta (kya `sqrt` safe hai?)

- `n ≤ 10⁹` ke liye **safe**. `double` me `√n` (≈ 31622) bahut accurately aata hai. Perfect square pe `sqrt` exact deta hai. `m² − 1` jaise numbers pe `√ ≈ m − 1/(2m)`, yani `m` se kam se kam `≈ 1.6×10⁻⁵` neeche, jabki `double` ki error is range me `≈ 10⁻¹²` se bhi chhoti hoti hai. To truncate karne par galti se `m` nahi aata.
- **Bahut bade `n`** (jaise `long long` ~ `10¹⁸`) pe `double` precision gadbad kar sakti hai. Tab **integer sqrt** ya binary search use karo.

### 🔒 Integer-safe version (Binary Search)

```cpp
int bulbSwitch(int n) {
    long long l = 0, r = n, ans = 0;
    while (l <= r) {
        long long mid = l + (r - l) / 2;
        if (mid * mid <= n) {          // mid ek valid candidate
            ans = mid;
            l = mid + 1;
        } else {
            r = mid - 1;
        }
    }
    return (int)ans;
}
```

**Time O(log n)**, floating point ka koi risk nahi. (Wahi "largest `x` jahan condition true" wala binary search template jo Ugly Number III me tha.)

---

## 🔍 5. Dry Runs (Math)

| `n` | `sqrt(n)` | `floor` | Squares `≤ n` | Answer |
|---|---|---|---|---|
| 0 | 0 | 0 | none | **0** |
| 1 | 1 | 1 | 1 | **1** |
| 3 | 1.73 | 1 | 1 | **1** ✅ |
| 4 | 2 | 2 | 1, 4 | **2** |
| 8 | 2.83 | 2 | 1, 4 | **2** |
| 9 | 3 | 3 | 1, 4, 9 | **3** |
| 10 | 3.16 | 3 | 1, 4, 9 | **3** ✅ (divisor table se match) |
| `10⁹` | 31622.77 | 31622 | `31622² = 999,950,884 ≤ 10⁹` | **31622** |

---

## ⏱️ 6. Complexity Comparison

| Approach | Time | Space | `n = 10⁹` |
|---|---|---|---|
| Simulation (aapka brute) | O(n log n) | O(n) | ❌ MLE/TLE |
| Har bulb ke divisors ginna (`√k` me) | O(n √n) | O(1) | ❌ TLE |
| **`sqrt(n)`** | **O(1)** | **O(1)** | ✅ |
| Integer binary search | O(log n) | O(1) | ✅ (precision-safe) |

---

## 🧰 7. Brainteaser ka Tareeka (Har Baar Kaam Aayega)

1. **Chhote `n` pe haath se simulate karo** (1 se 10 tak).
2. **Pattern dekho** (`1, 4, 9, ...` squares).
3. **"Kyun" poocho** (toggle count = divisors ki ginti).
4. **Math fact lagao** (odd divisors ⟺ perfect square).
5. **Brute force se verify karo** (chhote `n` pe formula aur simulation match karte hain).

> 💡 Interview me brute force dikhake phir "pattern nikalta hu" bolna **bahut strong** signal hai.

---

## ⚠️ 8. Common Mistakes

1. **Brute force pe ruk jaana.** `n = 10⁹` pe memory aur time dono fail.
2. **Round 1 ko alag na samajhna.** Shuru me sab off hain, round 1 me sab on hote hain.
3. **0-indexed me round ka off-by-one.** Round `r` ka pehla bulb index `r − 1` hai.
4. **`sqrt` ke result ko `round` karna.** `floor` (truncation) chahiye, `round` nahi (`n = 3` pe `round(1.73) = 2` galat).
5. **Bahut bade `n` pe `double sqrt`** par bharosa (precision).
6. **`n = 0` ka case.** Answer 0, `sqrt(0) = 0` sahi.
7. **"On" aur "off" ka meaning ulta lena** (0/1 encoding).

---

## 🧪 9. Edge Cases Checklist

- [ ] `n = 0` → `0`
- [ ] `n = 1` → `1`
- [ ] `n = 2, 3` → `1`
- [ ] `n = 4` (perfect square) → `2`
- [ ] `n = 8, 15` (square se ek kam) → `2, 3`
- [ ] `n = 16` → `4`
- [ ] `n = 10⁹` → `31622`

---

## 🔗 10. Related Problems

| Problem | Link in concept |
|---|---|
| **672. Bulb Switcher II** | Bulbs aur buttons, state/pattern compress karna |
| **1375. Number of Times Binary String Is Prefix-Aligned** | Bulb Switcher III, max index track |
| **69. Sqrt(x)** | Integer sqrt, binary search |
| **367. Valid Perfect Square** | Perfect square check |
| **279. Perfect Squares** | Squares ke sums (DP) |
| **1025. Divisor Game** | Divisors + pattern spotting |
| **292. Nim Game** | Brainteaser, pattern from small cases |

---

## 🎯 11. Interview Talking Points

1. *"Bulb `k` utni baar toggle hota hai jitne uske divisors hain."*
2. *"Shuru me off, to final on tabhi jab divisors odd ho."*
3. *"Divisors jode me aate hain `(d, k/d)`. Sirf perfect square me `d = k/d` hone se ek akela bachta hai, to odd ginti."*
4. *"Isliye on bulbs perfect squares hain, aur unki ginti `floor(sqrt(n))`."*
5. *"Time O(1). Precision ka dar ho to integer binary search se O(log n)."*
6. *"Pehle `n = 1..10` pe simulate karke pattern dekha, phir proof kiya."*

---

## ✅ 12. Final Revision Checklist

- [ ] Toggle count = divisors ki ginti
- [ ] Odd divisors ⟺ perfect square (jode ka argument)
- [ ] Answer = `floor(sqrt(n))`
- [ ] Brute force kyun fail (`n = 10⁹`)
- [ ] `sqrt` precision aur integer binary search alternative
- [ ] `floor`, `round` nahi
- [ ] Dry run `n = 10` divisor table bina dekhe kar sakta hu

> **Memory hook:** 💡 *"Divisors jode me aate hain. Akela sirf `√k`. To on bulbs = perfect squares = `sqrt(n)`."*
