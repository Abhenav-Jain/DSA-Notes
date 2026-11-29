# 📏 LeetCode 662 — Maximum Width of Binary Tree

> **Difficulty:** Medium  |  **Pattern:** BFS Level Order + Heap-Style Indexing (Normalize to Avoid Overflow)  |  **Time:** O(n)  |  **Space:** O(w)

---

## 🏷️ Tags

`Tree` · `Binary Tree` · `BFS` · `DFS` · `Level Order` · `Indexing` · `Integer Overflow`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Width kya hai | Level ke **leftmost aur rightmost NON-NULL nodes ke beech ki doori** (beech ke NULL bhi gine jaate hain) |
| Idea | Har node ko **heap jaisa index** do: root `0`, left `2i+1`, right `2i+2` |
| Width formula | `last index - first index + 1` (har level pe) |
| ⚠️ Trap 1 | Sirf non-null nodes ginna **galat** hai, beech ke gaps count hote hain |
| ⚠️ Trap 2 | Index bahut jaldi bade ho jaate hain (`2^depth`) → **overflow** |
| Fix | Har level me **first index minus karke normalize** karo |
| Type | `unsigned long long` (intermediate `2*idx+2` 32-bit se bada ho sakta hai) |

**One-liner:** *"Tree ko complete binary tree maan ke har node ko position number do. Har level ka width = last − first + 1. Overflow se bachne ke liye har level me first index minus karte jao."*

---

## 📝 1. Problem Statement

Binary tree ka `root` diya hai. Tree ki **maximum width** return karo.

Ek level ki **width** = us level ke **sabse left aur sabse right non-null nodes ke beech ki length**. Beech me jo NULL nodes aate hain (jaise tree **complete binary tree** ho) wo bhi **length me gine jaate hain**.

Answer 32-bit signed integer me fit hone ki guarantee hai.

**Constraints:** nodes `[1, 3000]`, `-100 <= Node.val <= 100`

### Examples

```
Example 1: answer = 4                  Example 2: answer = 7

        1                                      1
       / \                                    / \
      3   2                                  3   2
     / \   \                                /     \
    5   3   9                              5       9
                                          /       /
Level 3: [5, 3, null, 9] → 4             6       7

                                       Level 4: [6, null, null, 7] → 7
```

| Input (level order) | Output | Explanation |
|---|---|---|
| `[1,3,2,5,3,null,9]` | 4 | Level 3: `5, 3, null, 9` (beech me ek NULL ginta hai) |
| `[1,3,2,5,null,null,9,6,null,7]` | 7 | Level 4: `6, null, null, 7` → 4 nahi, 7 |
| `[1,3,2,5]` | 2 | Level 2: `3, 2` |

> 📌 **Level numbering:** Is examples section me levels **1-indexed** hain (root = Level 1). Neeche dry run tables me levels **0-indexed** hain (root = Level 0), kyunki code me index `0` se shuru hota hai.

---

## 🧠 2. Core Intuition

### Nulls ko count karna hai, to?

Level me sirf non-null nodes ginoge to galat. Hume pata hona chahiye ki **har node apni level me kis "position" pe hai**, jaise wo ek **perfect/complete binary tree** ka hissa ho.

### Heap-Style Indexing

Complete binary tree me nodes ko array jaisa number do (0-indexed):

```
Index:        0
            /   \
           1     2
          / \   / \
         3   4 5   6
```

| Relation | Formula (0-indexed) |
|---|---|
| Left child of `i` | `2i + 1` |
| Right child of `i` | `2i + 2` |

(1-indexed me: left `2i`, right `2i + 1`. Dono chalte hain.)

**Width of level** = `(rightmost idx) − (leftmost idx) + 1`.

### 🚨 Problem: Index bahut bade ho jaate hain

Skewed tree me depth 3000 ho sakti hai. Tab index `2^3000` jaisa bada ho jaayega, jo kisi bhi integer type me nahi aata → **overflow**.

### ✅ Fix: Har level me Normalize karo

Har level ke **pehle (leftmost) node ka index** `base` maan ke, saare indices me se `base` **minus** kar do. Width sirf **differences** pe depend karti hai, to isse answer nahi badalta, par numbers chhote rehte hain.

```
idx_normalized = node_index − base       (base = us level ka pehla index)
```

Ab level ke leftmost ka normalized index hamesha `0`, aur values sirf width ke hisaab se bade hote hain (jo guarantee ke hisaab se 32-bit ke andar hai).

---

## 💻 3. Solution 1: BFS + Normalized Indexing (aapka version)

```cpp
class Solution {
public:
    int widthOfBinaryTree(TreeNode* root) {
        if (root == NULL)
            return 0;

        unsigned long long max_width = 0;
        queue<pair<TreeNode*, unsigned long long>> q;
        q.push({root, 0});

        while (!q.empty()) {
            int size = q.size();

            unsigned long long st_idx = q.front().second;     // level ka pehla index
            unsigned long long end_idx = q.back().second;     // level ka aakhri index

            max_width = max(max_width, end_idx - st_idx + 1); // is level ki width

            unsigned long long base = q.front().second;       // normalize ke liye

            for (int i = 0; i < size; i++) {
                auto node = q.front();
                q.pop();

                unsigned long long idx = node.second - base;  // normalized index

                if (node.first->left) {
                    q.push({node.first->left, 2 * idx + 1});
                }
                if (node.first->right) {
                    q.push({node.first->right, 2 * idx + 2});
                }
            }
        }
        return (int)max_width;
    }
};
```

### ✅ Kya achha hai

- **Normalization** (`node.second - base`) overflow rokta hai.
- `unsigned long long`: normalized `idx` max ~`2^31` ho sakta hai, to `2*idx + 2` **32-bit signed `int` se bada** ho jaata hai. `int` use karte to intermediate overflow hota, bhale answer fit hota. Aapne bilkul sahi type chuna.
- `q.back()` se last index seedha mil jaata hai (queue me level ke baad ke nodes abhi daale nahi gaye, to `back()` isi level ka aakhri hai).
- Width ko **level ke shuru me** nikala (children push hone se pehle), jo sahi hai.

### 📝 Chhoti cleanup

`st_idx` aur `base` dono **same value** hain (`q.front().second`). Ek variable kaafi hai:

```cpp
unsigned long long base = q.front().second;
max_width = max(max_width, q.back().second - base + 1);
```

---

## 🔍 4. Dry Runs

### Example 1: `[1,3,2,5,3,null,9]` → `4`

```
        1
       / \
      3   2
     / \   \
    5   3   9
```

| Level | Queue (node, index) | `st` | `end` | Width | `base` | Bachchon ke naye indices |
|---|---|---|---|---|---|---|
| 0 | `(1,0)` | 0 | 0 | 1 | 0 | 1: idx 0 → `(3,1)`, `(2,2)` |
| 1 | `(3,1)`, `(2,2)` | 1 | 2 | 2 | 1 | 3: idx `1-1=0` → `(5,1)`, `(3,2)`. 2: idx `2-1=1` → right 9: `2·1+2=4` → `(9,4)` |
| 2 | `(5,1)`, `(3,2)`, `(9,4)` | 1 | 4 | **4** | 1 | koi child nahi |

`max_width = max(1, 2, 4)` = **4** ✅

### Example 2: `[1,3,2,5,null,null,9,6,null,7]` → `7`

```
          1
         / \
        3   2
       /     \
      5       9
     /       /
    6       7
```

| Level | Queue (node, index) | Width | Bachchon ke naye indices |
|---|---|---|---|
| 0 | `(1,0)` | 1 | `(3,1)`, `(2,2)` |
| 1 | `(3,1)`, `(2,2)` | 2 | `base=1`: 3 → idx 0 → left 5: `(5,1)`. 2 → idx 1 → right 9: `(9,4)` |
| 2 | `(5,1)`, `(9,4)` | `4-1+1` = 4 | `base=1`: 5 → idx 0 → left 6: `(6,1)`. 9 → idx 3 → left 7: `2·3+1=7` → `(7,7)` |
| 3 | `(6,1)`, `(7,7)` | `7-1+1` = **7** | |

`max_width` = **7** ✅ (beech ke 5 NULL positions bhi gine gaye)

> 💡 Level 2 me `5` aur `9` ke beech 2 NULL hain, aur level 3 me inke children `6` aur `7` ke beech 5 NULL gap hai. Index ka difference hi gaps ko automatically count kar leta hai.

---

## 💻 4B. Alternative: DFS + First Index per Depth

Left-first DFS karte hue har depth ka **pehla visited index** store karo (wo leftmost hoga). Phir `idx − first[depth] + 1` se width nikalo.

```cpp
class Solution {
public:
    int widthOfBinaryTree(TreeNode* root) {
        vector<unsigned long long> first;             // first[d] = depth d ka leftmost index
        unsigned long long best = 0;
        dfs(root, 0, 0, first, best);
        return (int)best;
    }
private:
    void dfs(TreeNode* node, int depth, unsigned long long idx,
             vector<unsigned long long>& first, unsigned long long& best) {
        if (!node) return;
        if (depth == first.size()) first.push_back(idx);     // pehli baar yeh depth mili
        best = max(best, idx - first[depth] + 1);
        dfs(node->left,  depth + 1, 2 * idx + 1, first, best);
        dfs(node->right, depth + 1, 2 * idx + 2, first, best);
    }
};
```

### ⚠️ Overflow note (DFS version)

Yahan indices normalize nahi hote, to deep tree me `idx` `2^64` se bhi bahar jaa sakta hai. Par `unsigned long long` ka overflow **modulo `2^64` defined** hai, aur ek hi level ke do indices ka **difference** wrap-around ke baad bhi sahi rehta hai (kyunki true difference chhota hai). To `idx - first[depth]` sahi aata hai. (Signed type me yeh **undefined behaviour** hota.)

| | BFS (aapka) | DFS |
|---|---|---|
| Normalization | ✅ Haan, explicit | ❌ Nahi, unsigned wraparound pe depend |
| Space | O(w) | O(h) |
| Safety | Zyada clear | Subtle (unsigned zaroori) |

---

## ⏱️ 5. Complexity

| Approach | Time | Space |
|---|---|---|
| BFS + normalized index | O(n) | O(w) queue |
| DFS + first index | O(n) | O(h) call stack |

Har node ek baar visit hota hai.

---

## ⚠️ 6. Common Mistakes

1. **Sirf non-null nodes ginna** (`q.size()` ko width maan lena). Beech ke NULL gaps count hote hain.
2. **Normalize na karna.** Deep skewed tree (depth ~3000) me index `2^3000` jaisa ho jaata hai, overflow.
3. **`int` ya `long long` (signed) use karna.** Normalized hone par bhi `2*idx + 2` `int` se bada ho sakta hai. `unsigned long long` safe hai.
4. **Width me `+ 1` bhoolna** (`end - st` likhna).
5. **`base` ko loop ke andar update hone dena.** `base` level ke **shuru me ek baar** `q.front()` se lena hai, pop karne ke baad nahi.
6. **Width nikalte waqt `q.back()` ko bachchon ke push ke baad lena.** Tab `back()` agle level ka node hoga. Width children push hone se **pehle** nikalo.
7. **Child index galat formula** (`2i`, `2i+1` ke saath 0-indexed root mix karna). Ek hi convention pakdo.
8. **DFS me signed type** lena aur overflow ka UB.

---

## 🧪 7. Edge Cases Checklist

- [ ] Single node → `1`
- [ ] Skewed chain (har level me 1 node) → `1`
- [ ] Perfect binary tree → last level ke `2^(h-1)`
- [ ] Level ke beech me NULL gaps (Example 2)
- [ ] **Deep skewed tree (depth 3000)** (overflow test)
- [ ] Left-heavy tree
- [ ] Right-heavy tree
- [ ] Width kisi beech wale level pe maximum, last level pe nahi

---

## 🔗 8. Related Problems

| Problem | Link in concept |
|---|---|
| **102. Binary Tree Level Order Traversal** | Base BFS template |
| **103. Zigzag Level Order Traversal** | Level ki alternate direction |
| **199. Binary Tree Right Side View** | Level ka rightmost node |
| **958. Check Completeness of a Binary Tree** | Heap-style index ka hi use (`index == position`) |
| **222. Count Complete Tree Nodes** | Complete tree ke structure ka fayda |
| **987. Vertical Order Traversal** | (row, col) positions track karna |
| **116 / 117. Populating Next Right Pointers** | Level ke nodes ko link karna |

---

## 🎯 9. Interview Talking Points

1. *"Width ginte waqt beech ke NULL bhi count hote hain, to har node ko complete binary tree jaisa index deta hu: left `2i+1`, right `2i+2`."*
2. *"BFS se level-by-level, width = last index − first index + 1."*
3. *"Index exponentially bade hote hain, to har level me first index minus karke normalize karta hu."*
4. *"`unsigned long long` use karta hu kyunki `2*idx + 2` intermediate me 32-bit se bada ho sakta hai."*
5. *"Time O(n), space O(w)."*
6. *"DFS se bhi kar sakta hu, har depth ka first index store karke."*

---

## ✅ 10. Final Revision Checklist

- [ ] Width me NULL gaps bhi gine jaate hain
- [ ] Heap indexing: left `2i+1`, right `2i+2`
- [ ] Width = `last − first + 1`
- [ ] **Normalize** (`idx - base`) kyun zaroori hai, aur type `unsigned long long` kyun
- [ ] Width children push hone se **pehle** nikalna
- [ ] DFS alternative (first index per depth) pata hai
- [ ] Dry run Example 2 (`7`) bina dekhe kar sakta hu

> **Memory hook:** 📏 *"Position number do (2i+1, 2i+2). Width = last − first + 1. Overflow se bacho: har level me base minus karo."*
