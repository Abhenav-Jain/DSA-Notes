# 👉 LeetCode 199 — Binary Tree Right Side View

> **Difficulty:** Medium  |  **Pattern:** Right-First DFS + Level Index (or BFS Last-of-Level)  |  **Time:** O(n)  |  **Space:** O(h)

---

## 🏷️ Tags

`Tree` · `Binary Tree` · `DFS` · `BFS` · `Level Order` · `Recursion` · `Level Tracking`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Goal | Tree ko **right side se dekho**, har level ka **sabse right wala visible node** |
| ⚠️ Trap | Yeh "right child path" **nahi** hai. Right na ho to **left subtree ke nodes** bhi dikhte hain |
| DFS idea | Order: **Root → Right → Left**. Har level ka **pehla** node jo mile wahi answer |
| Level pehli baar aaya kaise pata | `level == ans.size()` |
| BFS idea | Level order me har level ka **last node** |
| Answer size | Tree ki **height** |
| Space | O(h) DFS, O(w) BFS |

**One-liner:** *"Right pehle jao. Jis level par pehli baar pahuncho, us node ko answer me daal do."*

---

## 📝 1. Problem Statement

Binary tree ka `root` diya hai. Maan lo tum tree ke **right side** me khade ho. Tumhe jo nodes dikhte hain, unki values **upar se neeche** ke order me return karo.

**Constraints:** nodes `[0, 100]`, `-100 <= Node.val <= 100`

### Examples

```
Example 1: [1,2,3,null,5,null,4]       Example 3: [1,2,3,4,null,null,null,5]

        1   ← dikhta                          1   ← dikhta
       / \                                   / \
      2   3 ← dikhta                        2   3 ← dikhta
       \   \                               /
        5   4 ← dikhta                    4        ← dikhta (right me koi nahi)
                                         /
                                        5          ← dikhta
```

| Input (level order) | Output |
|---|---|
| `[1,2,3,null,5,null,4]` | `[1,3,4]` |
| `[1,null,3]` | `[1,3]` |
| `[1,2,3,4,null,null,null,5]` | `[1,3,4,5]` |
| `[]` | `[]` |

---

## 🧠 2. Core Intuition

### 🚨 Sabse badi trap

Right view = **har level ka sabse right wala node**. Wo **hamesha right child nahi hota**.

Example 3 me level 2 aur level 3 me right side khaali hai, to `4` aur `5` (jo left subtree ke nodes hain) bhi dikhte hain. Sirf `root → right → right...` follow karoge to `[1, 3]` milega, jo **galat** hai.

### DFS ka trick: Right-First Preorder

Normal preorder: `Root → Left → Right`. Yahan **ulta**: `Root → Right → Left`.

Is order me **har level ka pehla node jo visit hota hai wahi sabse right wala hai** (kyunki right subtree pehle explore hota hai).

### Level kab pehli baar mila, kaise pata chale?

DFS me kisi bhi depth `d` tak pahunchne ke liye pehle depths `0..d-1` se guzarna padta hai. Yani jab **pehli baar depth `d`** aati hai, tab tak answer me **exactly `d` values** ja chuki hoti hain.

```
Pehli baar depth d visit  ⟺  ans.size() == d
```

Is wajah se alag se "visited levels" ka map/array nahi chahiye.

---

## 💻 3. Solution 1: Right-First DFS + `unordered_map` (aapka pehla version)

```cpp
class Solution {
public:
    unordered_map<int,bool> mark;                   // level → dikh chuka hai?
    void traverse(TreeNode* root, int level, vector<int>& traversal) {
        if (root == NULL) {
            return;
        }
        if (mark[level] == false) {
            traversal.push_back(root->val);         // is level ka pehla (rightmost) node
            mark[level] = true;
        }
        traverse(root->right, level + 1, traversal);   // pehle right
        traverse(root->left,  level + 1, traversal);   // phir left
    }
    vector<int> rightSideView(TreeNode* root) {
        vector<int> traversal;
        traverse(root, 0, traversal);
        return traversal;
    }
};
```

### ✅ Sahi kyun hai

Right-first order me har level ka pehla node rightmost hota hai. `mark` ensure karta hai ki har level me sirf ek baar push ho.

### ⚠️ Chhoti problems

1. **Member `mark`**: LeetCode har test pe naya object banata hai, to chalta hai. Par **same object pe do baar call** karoge to purane levels `true` rahenge aur answer galat aayega.
2. **`mark[level]` (operator `[]`)** missing key ko insert kar deta hai. Kaam to chalta hai, par extra hashing overhead hai.
3. **Extra space** O(h) map ka, jabki answer vector se hi kaam ho sakta hai (Solution 2).

---

## 💻 4. Solution 2: `level == traversal.size()` Trick (aapka doosra version) ⭐

```cpp
class Solution {
public:
    void traverse(TreeNode* root, int level, vector<int>& traversal) {
        if (root == NULL) {
            return;
        }
        if (level == traversal.size()) {            // yeh level pehli baar mila
            traversal.push_back(root->val);
        }
        traverse(root->right, level + 1, traversal);
        traverse(root->left,  level + 1, traversal);
    }
    vector<int> rightSideView(TreeNode* root) {
        vector<int> traversal;
        traverse(root, 0, traversal);
        return traversal;
    }
};
```

### ✅ Isme kya achha hai

- **Koi member variable ya map nahi**, state sirf `traversal` vector me. Same object reuse karna safe.
- `traversal.size()` hi "kitne levels dikh chuke" ka record hai.
- Chhota, clean, aur interview-friendly.

> 📌 `level` (`int`) ko `traversal.size()` (`size_t`) se compare karne par compiler signed/unsigned warning de sakta hai, par `level >= 0` hone se koi bug nahi. Chahe to `level == (int)traversal.size()` likh do.

---

## 🔍 5. Dry Runs (Solution 2)

### Example 1: `[1,2,3,null,5,null,4]` → `[1,3,4]`

```
      1
     / \
    2   3
     \   \
      5   4
```

| Call | `level` | `traversal.size()` | Push? | `traversal` |
|---|---|---|---|---|
| `traverse(1, 0)` | 0 | 0 | ✅ (0 == 0) | `[1]` |
| → `traverse(3, 1)` (1 ka right) | 1 | 1 | ✅ (1 == 1) | `[1,3]` |
| → → `traverse(4, 2)` (3 ka right) | 2 | 2 | ✅ (2 == 2) | `[1,3,4]` |
| → → `traverse(NULL)` (3 ka left) | | | return | |
| → `traverse(2, 1)` (1 ka left) | 1 | 3 | ❌ (3 ≠ 1) | |
| → → `traverse(5, 2)` (2 ka right) | 2 | 3 | ❌ (3 ≠ 2) | |

Answer = **`[1,3,4]`** ✅

### Example 3: `[1,2,3,4,null,null,null,5]` → `[1,3,4,5]`

```
        1
       / \
      2   3
     /
    4
   /
  5
```

| Call | `level` | `size()` | Push? | `traversal` |
|---|---|---|---|---|
| `traverse(1, 0)` | 0 | 0 | ✅ | `[1]` |
| `traverse(3, 1)` | 1 | 1 | ✅ | `[1,3]` |
| `traverse(2, 1)` | 1 | 2 | ❌ | |
| `traverse(4, 2)` (2 ka left, right NULL) | 2 | 2 | ✅ | `[1,3,4]` |
| `traverse(5, 3)` (4 ka left) | 3 | 3 | ✅ | `[1,3,4,5]` |

Answer = **`[1,3,4,5]`** ✅. Dekho `4` aur `5` left subtree ke hain, phir bhi dikhe.

---

## 💻 6. Solution 3: BFS (Har Level ka Last Node)

Level order traversal (LC 102) ka template: har level me **aakhri node** answer me.

```cpp
vector<int> rightSideView(TreeNode* root) {
    vector<int> ans;
    if (!root) return ans;
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int size = q.size();                          // level snapshot
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front();
            q.pop();
            if (i == size - 1) {
                ans.push_back(node->val);             // level ka last node = rightmost
            }
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    return ans;
}
```

### DFS vs BFS

| | DFS (right-first) | BFS |
|---|---|---|
| Time | O(n) | O(n) |
| Space | O(h) | O(w) |
| Code | Chhota, trick-based | Template-based, natural |
| Dikkat | Deep skewed tree me recursion depth | Wide tree me bada queue |

---

## ⏱️ 7. Complexity

| Approach | Time | Space |
|---|---|---|
| DFS + map | O(n) | O(h) call stack + O(h) map |
| **DFS + size trick** | **O(n)** | O(h) call stack |
| BFS | O(n) | O(w) queue |

Output ka size = tree ki height (`h`).

---

## 🔁 8. Left Side View (Variant)

Bas traversal order badal do: **pehle left, phir right.**

```cpp
traverse(root->left,  level + 1, traversal);
traverse(root->right, level + 1, traversal);
```

Ya BFS me `i == 0` (level ka pehla node). Yehi idea **LC 513 Find Bottom Left Tree Value** me bhi kaam aata hai.

---

## 🧰 9. "Level Index" DFS Pattern (Re-usable)

Yeh `level == ans.size()` trick sirf is problem tak simit nahi hai.

| Problem | Is level pe kya karna |
|---|---|
| **199. Right Side View** | Pehla (right-first) node push |
| **102. Level Order Traversal (DFS version)** | `if (level == ans.size()) ans.push_back({}); ans[level].push_back(val)` |
| **515. Largest Value in Each Row** | `ans[level] = max(ans[level], val)` |
| **637. Average of Levels** | Sum aur count alag-alag track |
| **513. Bottom Left Value** | Sabse gehra level ka pehla (left-first) node |

---

## ⚠️ 10. Common Mistakes

1. **Sirf right children follow karna.** Left subtree ke visible nodes miss ho jaate hain (Example 3).
2. **Left-first order use karna** (yeh left view dega).
3. **BFS me level snapshot (`size`) na lena.** Levels mix ho jaate hain.
4. **BFS me last node ki jagah pehla node lena.**
5. **Member `mark` map ko reset na karna** (same object reuse par).
6. **Har node pe `traversal.push_back` kar dena** (level check ke bina).
7. **`level` ko `0` ki jagah `1` se shuru karna** `size()` trick ke saath. Tab `level == size()` kabhi match nahi hoga.

---

## 🧪 11. Edge Cases Checklist

- [ ] Empty tree → `[]`
- [ ] Single node → `[val]`
- [ ] Sirf left chain → saare nodes dikhte hain
- [ ] Sirf right chain → saare nodes dikhte hain
- [ ] Left subtree right se zyada gehra (Example 3)
- [ ] Right subtree left se zyada gehra
- [ ] Perfect binary tree → har level ka last node
- [ ] Duplicate values

---

## 🔗 12. Related Problems

| Problem | Link in concept |
|---|---|
| **102. Binary Tree Level Order Traversal** | BFS template, DFS level-index version |
| **107. Level Order Traversal II** | Bottom-up result |
| **103. Zigzag Level Order Traversal** | Alternate levels reverse |
| **515. Find Largest Value in Each Tree Row** | Har level ka max |
| **637. Average of Levels in Binary Tree** | Har level ka average |
| **513. Find Bottom Left Tree Value** | Sabse neeche ka leftmost |
| **104. Maximum Depth of Binary Tree** | Levels ki ginti |
| **116 / 117. Populating Next Right Pointers** | Level ke nodes ko jodna |

---

## 🎯 13. Interview Talking Points

1. *"Right view me har level ka sabse right wala node dikhta hai. Wo right child hi ho, zaruri nahi."*
2. *"DFS me Root → Right → Left order lagata hu, to har level ka pehla visited node rightmost hota hai."*
3. *"Level pehli baar aaya ya nahi, `level == ans.size()` se pata chalta hai, alag map ki zarurat nahi."*
4. *"Time O(n), space O(h). BFS me har level ka last node lekar bhi ho sakta hai, space O(w)."*
5. *"Order badal do to left view mil jaata hai."*

---

## ✅ 14. Final Revision Checklist

- [ ] Right view = har level ka rightmost node (sirf right child path **nahi**)
- [ ] DFS order: Root → **Right** → Left
- [ ] `level == ans.size()` trick aur uska reason samajh aaya
- [ ] BFS alternative: level ka **last** node
- [ ] Left view ke liye order ulta
- [ ] Dry run Example 3 (`[1,3,4,5]`) bina dekhe kar sakta hu

> **Memory hook:** 👉 *"Right pehle jao. Naya level mila (level == size) to push."*
