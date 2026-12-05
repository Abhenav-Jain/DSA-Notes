# 🧹 LeetCode 3561 — Resulting String After Adjacent Removals

> **Difficulty:** Medium  |  **Pattern:** Stack (String as Stack) + Simulation  |  **Time:** O(n)  |  **Space:** O(n)

---

## 🏷️ Tags

`String` · `Stack` · `Simulation` · `Adjacent Removal` · `Circular Alphabet`

> ℹ️ Yeh **pure greedy nahi**, balki **stack/simulation** wali problem hai. Par isme "left se right chalo, naya char top se match karo" wali soch hai, jo greedy tracker ke **Phase 5 (402, 316)** ke stack template se seedha jud'ti hai. Isliye warm-up ke liye bahut kaam ki hai.

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Operation | **Sabse left** wala adjacent pair hatao jo alphabet me consecutive ho (`ab`, `ba`, ...) |
| Circular | `z` aur `a` bhi consecutive hain |
| Consecutive test | `diff = abs(a − b)` → `diff == 1` **ya** `diff == 25` |
| Approach | Left se right chalo. **Stack ke top** se naya char compare karo |
| Pair bana | `pop` (naya char push **nahi** karte) |
| Nahi bana | `push` |
| Stack | Ek `string` bhi chalega (`back`, `pop_back`, `push_back`) |
| Time | O(n), Space O(n) |

**One-liner:** *"Naya character stack ke top se consecutive hai to dono gayab, warna push. Stack ka content hi answer hai."*

---

## 📝 1. Problem Statement

Lowercase letters ki string `s` di hai. Jab tak string me kam se kam **do adjacent consecutive** characters hain, ye operation repeat karo:

- **Sabse left wala** adjacent pair hatao jo alphabet me consecutive ho (kisi bhi order me, jaise `'a','b'` ya `'b','a'`).
- Bache hue characters ko left shift kar do.

Alphabet **circular** hai, to `'a'` aur `'z'` bhi consecutive hain. Final string return karo.

**Constraints:** `1 <= s.length <= 10⁵`, `s` sirf lowercase letters.

### Examples

| `s` | Output | Explanation |
|---|---|---|
| `"abc"` | `"c"` | `ab` hata → `"c"` |
| `"adcb"` | `""` | `dc` hata → `"ab"` → `ab` hata → `""` |
| `"zadb"` | `"db"` | `za` hata (circular) → `"db"`, `d` aur `b` consecutive nahi |

---

## 🧠 2. Core Intuition

### Brute force: scan + erase

```
while (leftmost consecutive pair mila):
    string se uska erase
```

Har scan O(n), aur kam se kam n/2 removals ho sakte hain → **O(n²)**. `n = 10⁵` pe **TLE**.

### Observation: ek removal se sirf ek naya pair ban sakta hai

Jab tum ek pair hatate ho, to uske **left neighbour aur right neighbour** ab adjacent ho jaate hain. Sirf yahi ek **naya** pair ban sakta hai. Baaki sab adjacencies pehle jaisi.

```
a  c  d  b        cd hata ke → a  b   (a aur b ab adjacent, naya pair!)
```

### Stack se yeh "cascade" apne aap handle hota hai

Stack me wo characters rakho jo abhi tak **bache hue** hain (aur jinke beech koi consecutive pair nahi).

- Naya char `c` aaya.
- Stack ke **top** se compare karo (wahi uska left neighbour hai).
  - Consecutive → **pop** (dono hat gaye). Ab naya top ko agle char se compare hoga, cascade apne aap.
  - Nahi → **push**.

### 🔑 "Leftmost" rule kyun matter karta hai?

`"abc"` me do pairs hain: `ab` aur `bc`.

| Pehle kaun hata | Result |
|---|---|
| `ab` (leftmost, problem ka rule) | `"c"` |
| `bc` | `"a"` ❌ (alag answer) |

Order se answer badalta hai, isliye "leftmost" ka rule diya gaya hai.

### 🔬 Stack exactly leftmost-removal ko simulate karta hai (Proof)

Jab hum `s[i]` process kar rahe hain, current string = **(stack ka content) + (bacha hua suffix `s[i..]`)**.

- **Invariant:** Stack ke andar **koi adjacent consecutive pair nahi** hai (warna pehle hi hat chuka hota).
- To string ka **leftmost pair** ya to **stack aur `s[i]` ke boundary** pe hoga, ya `s[i]` ke aage suffix me. Stack ke andar to hai hi nahi.
- Agar boundary pair banta hai to wahi **leftmost** hai, aur hum use hatate hain (pop, `s[i]` push nahi). ✅
- Agar boundary pair nahi banta, to leftmost pair abhi **aage ke suffix** me hai ya hai hi nahi. Tab `s[i]` ko stack me push karna safe hai, kyunki ab tak ka prefix final ho chuka hai (isme koi pair nahi).

Isliye stack **bilkul wahi** karta hai jo "baar baar leftmost pair hatao" karta hai. ✅

---

## 💻 3. Solution A: Alphabet Window se Check (aapka pehla version)

```cpp
class Solution {
public:
    bool check(queue<char> q, string& temp) {        // queue by value (copy!)
        string s = "";
        while (!q.empty()) {
            s.push_back(q.front());
            q.pop();
        }
        string rev = s;
        reverse(rev.begin(), rev.end());
        if (temp == s || temp == rev) {
            return true;
        }
        return false;
    }

    bool is_consecutive(string& lower, string& temp) {
        int n = lower.length();
        int i = 0, j = 0;
        queue<char> q;
        while (j < n) {
            q.push(lower[j]);
            if (j - i + 1 == 2) {
                if (check(q, temp)) {
                    return true;
                } else {
                    q.pop();
                    i++;
                }
            }
            j++;
        }
        return false;
    }

    string resultingString(string s) {
        string ans = "";
        string lower = "abcdefghijklmnopqrstuvwxyza";   // circular ke liye aakhir me 'a'
        int j = 0, n = s.length();
        while (j < n) {
            ans.push_back(s[j]);
            while (ans.length() >= 2) {
                string temp = "";
                temp.push_back(ans[ans.length() - 2]);
                temp.push_back(ans[ans.length() - 1]);
                if (is_consecutive(lower, temp)) {
                    ans.pop_back();
                    ans.pop_back();
                } else {
                    break;
                }
            }
            j++;
        }
        return ans;
    }
};
```

### ✅ Kya sahi hai

- `ans` ko **stack ki tarah** use kiya (push, last two check, pop both). Core logic bilkul sahi hai.
- Alphabet ke aakhir me extra `'a'` jodke circular case (`z`,`a`) cover kiya. Clever hai.
- Time O(n · 26 · c), asymptotically O(n).

### ⚠️ Kahan heavy hai

1. **Har check me alphabet ki 26 windows slide hoti hain**, har window me **queue copy, string building, reverse**. Yeh sab ek simple `abs(a - b)` se ho jaata.
2. `check(queue<char> q, ...)` **queue by value** leta hai (har baar copy).
3. Andar ka `while (ans.length() >= 2)` ko `if` hona chahiye. Pair hatane ke baad `ans` ke bache hue content me **koi pair nahi** hota (invariant), to `while` dobara check karta hai aur turant `break` hota hai. Harmless par redundant.

---

## 💻 4. Solution B: `stack<char>` + Arithmetic (aapka doosra version)

```cpp
class Solution {
public:
    string resultingString(string s) {
        int n = s.length();
        stack<char> st;
        string ans = "";
        if (!s.empty()) {
            st.push(s[0]);
        }
        for (int i = 1; i < n; i++) {
            char ch = s[i];
            if (!st.empty() && (abs(st.top() - ch) == 1 || abs(st.top() - ch) == 25)) {
                st.pop();                                // pair bana, dono gaye
            } else {
                st.push(ch);
            }
        }
        while (!st.empty()) {
            char ch = st.top();
            st.pop();
            ans += ch;
        }
        reverse(ans.begin(), ans.end());                 // stack ulta nikalta hai
        return ans;
    }
};
```

### ✅ Kya achha hai

- **`abs(top - ch) == 1 || == 25`:** consecutive aur circular dono ek line me.
- Standard stack approach, O(n).
- `chars` ka subtraction automatically `int` me promote hota hai, to `abs` safe hai.

### 📌 Chhoti baat

Stack se result nikalne me **ulta order** milta hai (top se), isliye `reverse`. Agar `string` ko hi stack bana do to reverse ki zarurat nahi (Solution C).

---

## 💻 5. Solution C: `string` as Stack (aapka teesra version) ⭐

```cpp
class Solution {
public:
    string resultingString(string s) {
        string st;
        for (char& ch : s) {
            if (!st.empty()) {
                int diff = abs(st.back() - ch);
                if (diff == 1 || diff == 25) {
                    st.pop_back();                       // pair hat gaya
                    continue;
                }
            }
            st.push_back(ch);
        }
        return st;
    }
};
```

### ✅ Isme kya achha hai

- **Sabse chhota aur clean.** `string` ke `back()`, `pop_back()`, `push_back()` se stack ka kaam, aur final answer seedha `st`.
- Koi alag stack, `reverse`, ya extra loop nahi.
- Empty string pe bhi kaam karta hai (`s[0]` ki zarurat nahi).

---

## 🔍 6. Dry Runs

### Example 1: `"abc"` → `"c"`

| Char | Stack (pehle) | Check | Action | Stack (baad me) |
|---|---|---|---|---|
| `a` | `[]` | khaali | push | `[a]` |
| `b` | `[a]` | `abs('a'−'b') = 1` | **pop** | `[]` |
| `c` | `[]` | khaali | push | `[c]` |

Answer = **`"c"`** ✅

### Example 2: `"adcb"` → `""` (cascade)

| Char | Stack (pehle) | Check | Action | Stack (baad me) |
|---|---|---|---|---|
| `a` | `[]` | | push | `[a]` |
| `d` | `[a]` | `abs('a'−'d') = 3` | push | `[a, d]` |
| `c` | `[a, d]` | `abs('d'−'c') = 1` | **pop** | `[a]` |
| `b` | `[a]` | `abs('a'−'b') = 1` | **pop** | `[]` |

Answer = **`""`** ✅ (`dc` hatne ke baad `a` aur `b` adjacent ho gaye, cascade)

### Example 3: `"zadb"` → `"db"` (circular)

| Char | Stack (pehle) | Check | Action | Stack (baad me) |
|---|---|---|---|---|
| `z` | `[]` | | push | `[z]` |
| `a` | `[z]` | `abs('z'−'a') = 25` | **pop** | `[]` |
| `d` | `[]` | | push | `[d]` |
| `b` | `[d]` | `abs('d'−'b') = 2` | push | `[d, b]` |

Answer = **`"db"`** ✅

---

## ⏱️ 7. Complexity Comparison

| Approach | Time | Space | Note |
|---|---|---|---|
| Brute force (scan + erase) | O(n²) | O(1) | TLE |
| Solution A (alphabet window) | O(n · 26 · c) ≈ O(n) | O(n) | Bhaari constant |
| Solution B (`stack<char>`) | O(n) | O(n) | Reverse ka extra pass |
| **Solution C (`string` as stack)** | **O(n)** | O(n) | Sabse clean |

Har character ek baar push aur zyada se zyada ek baar pop hota hai, to amortized O(n).

---

## 🧰 8. "Adjacent Removal" Stack Template

```cpp
string st;
for (char ch : s) {
    if (!st.empty() && canRemove(st.back(), ch)) st.pop_back();
    else st.push_back(ch);
}
return st;
```

Bas `canRemove` badalta hai:

| Problem | `canRemove(top, ch)` |
|---|---|
| **3561 (yeh)** | `abs(top − ch) == 1 \|\| == 25` |
| **1047. Remove All Adjacent Duplicates** | `top == ch` |
| **1544. Make The String Great** | `abs(top − ch) == 32` (same letter, alag case) |
| **2696. Min String Length After Removing Substrings** | `top=='A' && ch=='B'` ya `top=='C' && ch=='D'` |
| **20. Valid Parentheses** | `top` aur `ch` matching brackets |
| **3174. Clear Digits** | `ch` digit ho to top letter hatao |

---

## ⚠️ 9. Common Mistakes

1. **Circular case bhoolna.** `z` aur `a` (diff 25) ko consecutive na maanna.
2. **Sirf `diff == 1` check karna.** Upar wali galti.
3. **Naya char pop ke baad bhi push kar dena.** Pair banne par **dono** hatne chahiye.
4. **Brute force erase** (`s.erase`) karke O(n²) banana.
5. **Stack se result nikalke `reverse` bhoolna** (Solution B me).
6. **Empty stack pe `top()` / `back()`.** Pehle `!empty()` check.
7. **Rightmost ya random pair hatana.** Order matter karta hai (`"abc"` → `"c"`, na ki `"a"`). Left se process karna stack ke liye natural hai.
8. **`char` difference ko unsigned me lena.** Yahan `char` promote hota hai `int` me, to safe, par `unsigned` types se bachna.

---

## 🧪 10. Edge Cases Checklist

- [ ] Ek hi char → wahi
- [ ] Do consecutive (`"ab"`) → `""`
- [ ] Circular (`"za"`, `"az"`) → `""`
- [ ] Cascade (`"acdb"`: `cd` hata → `a`,`b` pair → `""`)
- [ ] Sab same (`"aaaa"`) → `"aaaa"` (diff 0, koi nahi hat'ta)
- [ ] Koi pair nahi (`"ace"`) → same
- [ ] Order ka asar (`"abc"` → `"c"`)
- [ ] Lamba input `10⁵` (O(n) zaruri)

---

## 🔗 11. Related Problems

| Problem | Link in concept |
|---|---|
| **1047. Remove All Adjacent Duplicates in String** | Isi template ka sabse simple roop |
| **1544. Make The String Great** | Case-sensitive pair removal |
| **1209. Remove All Adjacent Duplicates in String II** | Stack me count rakhna |
| **2696. Minimum String Length After Removing Substrings** | Specific substring removal |
| **20. Valid Parentheses** | Matching pair removal |
| **3174. Clear Digits** | Digit + uska left letter hatao |
| **735. Asteroid Collision** | Stack me collisions, cascading pops |
| **402. Remove K Digits** | Greedy tracker Phase 5, stack + monotonic |

---

## 🎯 12. Interview Talking Points

1. *"Ek removal se sirf ek naya adjacent pair ban sakta hai (left aur right neighbour ka). Isliye stack use karta hu."*
2. *"Left se process karte hue naya char stack ke top se compare karta hu. Consecutive ho (diff 1 ya 25) to pop, warna push."*
3. *"Stack exactly leftmost-removal simulate karta hai, kyunki stack ke andar koi pair hota hi nahi, to leftmost pair hamesha boundary pe hota hai."*
4. *"Order matter karta hai: `abc` me `ab` hatao to `c`, `bc` hatao to `a`. Isliye leftmost ka rule diya gaya hai."*
5. *"Time O(n), space O(n). `string` ko hi stack bana liya, to extra reverse nahi."*
6. *"Alphabet circular hai, to `z` aur `a` ka diff 25 hai, wo bhi consecutive."*

---

## ✅ 13. Final Revision Checklist

- [ ] Consecutive test: `diff == 1 || diff == 25`
- [ ] Pair bana → **pop** (naya char push nahi), nahi → push
- [ ] `string` ko stack ki tarah use karna
- [ ] Stack leftmost removal ko exactly simulate karta hai, uska reason
- [ ] `"abc"` ka order wala example yaad hai
- [ ] Brute force O(n²) kyun TLE
- [ ] Dry run `"adcb"` → `""` (cascade) bina dekhe kar sakta hu

> **Memory hook:** 🧹 *"Naya char top se consecutive? Dono gayab. Nahi? Push. Z-A ka diff 25 bhi gino."*
