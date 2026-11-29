# 🔀 LeetCode 103 — Binary Tree Zigzag Level Order Traversal

> **Difficulty:** Medium  |  **Pattern:** BFS Level Order + Alternate Direction  |  **Time:** O(n)  |  **Space:** O(w)

---

## 🏷️ Tags

`Tree` · `Binary Tree` · `BFS` · `Queue` · `Level Order` · `Zigzag` · `Direction Toggle`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Base | **Level Order Traversal (LC 102)** ka hi template |
| Zigzag | Level 1: **left → right**, Level 2: **right → left**, Level 3: left → right, ... |
| Trick | Queue me children hamesha **left, phir right** daalo. Bas **output row ko reverse** karo (alternate levels) |
| ⚠️ Trap | **Queue ka order mat badlo.** Sirf level ki output row ulti karo |
| Toggle | `leftToRight` flag ya `level % 2` |
| Time | O(n) (har level ek baar reverse, total O(n)) |
| Space | O(w) queue + output |

**One-liner:** *"Level order karo, aur har doosre level ki row ko ulta kar do."*

---

## 📝 1. Problem Statement

Binary tree ka `root` diya hai. Uske nodes ki values ka **zigzag level order traversal** return karo: pehle left se right, phir right se left, phir left se right, aur aise hi alternate.

**Constraints:** nodes `[0, 2000]`, `-100 <= Node.val <= 100`

### Examples

```
        3
       / \
      9   20
         /  \
        15   7

Level 1 (L → R): [3]
Level 2 (R → L): [20, 9]
Level 3 (L → R): [15, 7]
```

| Input (level order) | Output |
|---|---|
| `[3,9,20,null,null,15,7]` | `[[3],[20,9],[15,7]]` |
| `[1]` | `[[1]]` |
| `[]` | `[]` |

---

## 🧠 2. Core Intuition

### Zigzag = Level Order + Alternate Reverse

LC 102 me hum har level ko left → right collect karte hain. Zigzag me **har doosri level ki row ulti** chahiye.

### 🚨 Sabse badi trap: Queue ko ulta mat karo

Galat soch: *"Even level me children ko pehle right, phir left push karte hain."*

**Problem:** Queue FIFO hai. Agar tum children ka push order badloge, to **agle level me nodes ka order hi bigad jaayega** aur levels ka grouping galat ho jaayega. Queue ko **hamesha left → right** order me rakho.

✅ Sahi: Queue normal (L → R) rakho, **sirf `temp` (us level ki output row) ko reverse karo.**

```
Queue order        : hamesha  L → R
Output row (level) : odd level → as it is,  even level → reverse
```

### Reverse ka cost?

Har level ek hi baar reverse hota hai. Sab levels ka total size `n`, to total reverse cost **O(n)**. Overall O(n) hi rehta hai.

---

## 💻 3. Solution 1: BFS + Reverse (aapka version)

```cpp
class Solution {
public:
    vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
        queue<TreeNode*> q;
        vector<vector<int>> result;
        q.push(root);
        int level = 1;
        if (root == NULL) {
            return result;
        }
        while (!q.empty()) {
            vector<int> temp;
            int size = q.size();                         // level snapshot
            for (int i = 0; i < size; i++) {
                TreeNode* node = q.front();
                q.pop();
                temp.push_back(node->val);
                if (node->left) {
                    q.push(node->left);                  // hamesha L → R
                }
                if (node->right) {
                    q.push(node->right);
                }
            }
            if (level % 2 == 0) {
                reverse(temp.begin(), temp.end());       // even level (1-indexed) ulta
            }
            result.push_back(temp);
            level += 1;
        }
        return result;
    }
};
```

### ✅ Kya achha hai

- Queue ka order **normal** rakha, sirf row reverse ki. Bilkul sahi approach.
- `size` snapshot se levels alag-alag rehte hain.
- `level` 1-indexed hai, to **even** level reverse hota hai (Level 2, 4, ...).

### 📌 Chhoti cleanup

`q.push(root)` aapne `root == NULL` check se **pehle** kiya hai. Yahan harmless hai (NULL push hua par turant return ho gaya, queue use hi nahi hui), par cleaner order:

```cpp
if (root == NULL) return result;
q.push(root);
```

---

## 🔍 4. Dry Run: `[3,9,20,null,null,15,7]`

| Level | Queue (shuru me) | `size` | Pop order | `temp` (collect) | Reverse? | Row added | Queue (baad me) |
|---|---|---|---|---|---|---|---|
| 1 | `[3]` | 1 | 3 | `[3]` | Nahi (odd) | `[3]` | `[9, 20]` |
| 2 | `[9, 20]` | 2 | 9, 20 | `[9, 20]` | **Haan (even)** | `[20, 9]` | `[15, 7]` |
| 3 | `[15, 7]` | 2 | 15, 7 | `[15, 7]` | Nahi (odd) | `[15, 7]` | `[]` |

Answer = **`[[3],[20,9],[15,7]]`** ✅

> 💡 Dekho Level 2 me queue `[9, 20]` hi rahi (L → R), reverse sirf `temp` pe hua. Isliye Level 3 me `15, 7` (left wala pehle) sahi order me aaya.

---

## 💻 5. Solution 2: Direct Index Fill (Reverse ke bina)

Row ko pehle se `size` ke barabar bana lo aur har node ko **seedha sahi index pe** daalo.

```cpp
vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;
    queue<TreeNode*> q;
    q.push(root);
    bool leftToRight = true;
    while (!q.empty()) {
        int size = q.size();
        vector<int> row(size);                            // pehle se size ki row
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front();
            q.pop();
            int idx = leftToRight ? i : size - 1 - i;     // direction ke hisaab se jagah
            row[idx] = node->val;
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
        result.push_back(row);
        leftToRight = !leftToRight;                       // direction toggle
    }
    return result;
}
```

| | Reverse (Sol 1) | Index fill (Sol 2) |
|---|---|---|
| Extra pass | Haan (`reverse`) | Nahi |
| Code | Chhota | Thoda lamba |
| Flag | `level % 2` | `bool leftToRight` |

(Dono O(n) hain. Sol 2 me flag cleaner lagta hai kyunki 1-indexed/0-indexed ka confusion nahi.)

---

## 💻 6. Solution 3: DFS + Level Index + Reverse at End

Level order ka DFS version (jo LC 102 ke notes me tha), phir **odd (0-indexed) levels** reverse kar do.

```cpp
class Solution {
public:
    void dfs(TreeNode* node, int level, vector<vector<int>>& ans) {
        if (!node) return;
        if (level == ans.size()) ans.push_back({});       // naya level
        ans[level].push_back(node->val);
        dfs(node->left,  level + 1, ans);                 // left pehle: har row L → R
        dfs(node->right, level + 1, ans);
    }
    vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
        vector<vector<int>> ans;
        dfs(root, 0, ans);
        for (int i = 1; i < ans.size(); i += 2) {         // 0-indexed odd levels
            reverse(ans[i].begin(), ans[i].end());
        }
        return ans;
    }
};
```

---

## 💻 7. Solution 4: Two Stacks (Classic Interview Approach)

Queue ki jagah **do stacks**. Stack ka LIFO order khud hi reversal kar deta hai, to alag se reverse nahi karna.

```cpp
vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
    vector<vector<int>> res;
    if (!root) return res;
    stack<TreeNode*> cur, nxt;
    cur.push(root);
    bool leftToRight = true;
    while (!cur.empty()) {
        vector<int> row;
        while (!cur.empty()) {
            TreeNode* node = cur.top();
            cur.pop();
            row.push_back(node->val);
            if (leftToRight) {                     // is level L → R padhi, agle level R → L padhna hai
                if (node->left)  nxt.push(node->left);
                if (node->right) nxt.push(node->right);
            } else {                               // is level R → L padhi, agle level L → R padhna hai
                if (node->right) nxt.push(node->right);
                if (node->left)  nxt.push(node->left);
            }
        }
        res.push_back(row);
        swap(cur, nxt);
        leftToRight = !leftToRight;
    }
    return res;
}
```

**Kyun kaam karta hai?** Stack me jo **last** push hota hai wo **pehle** pop hota hai. Agar is level ko L → R padh rahe ho, to agle level ko R → L padhna hai, isliye children ko **left phir right** push karo (right top pe, pehle pop). Agli level me ulta.

---

## ⏱️ 8. Complexity

| Approach | Time | Space |
|---|---|---|
| BFS + reverse (aapka) | O(n) | O(w) |
| BFS + index fill | O(n) | O(w) |
| DFS + reverse at end | O(n) | O(h) call stack + output |
| Two stacks | O(n) | O(w) |

`w` = tree ki max width, `h` = height. Output ka O(n) alag.

---

## ⚠️ 9. Common Mistakes

1. **Queue ke children ka push order badalna** even levels me. Next level ka grouping bigad jaata hai (upar wali trap).
2. **Level indexing me off-by-one.** 1-indexed me **even** reverse, 0-indexed me **odd** reverse.
3. **Reverse karna bhool jaana ya galat levels reverse karna.**
4. **Direction flag toggle karna bhool jaana** (Sol 2 / Sol 4).
5. **Level snapshot (`size`) na lena.** Levels mix ho jaate hain.
6. **`root == NULL` check na karna.** Empty tree pe crash (ya queue me NULL deref).
7. **`reverse` ke liye `<algorithm>`** include karna (LeetCode pe already hota hai).

---

## 🧪 10. Edge Cases Checklist

- [ ] Empty tree → `[]`
- [ ] Single node → `[[val]]`
- [ ] Sirf left chain (har level me 1 node, reverse ka asar nahi)
- [ ] Sirf right chain
- [ ] Perfect binary tree (3-4 levels, zigzag clearly dikhe)
- [ ] Level me ek hi node (reverse no-op)
- [ ] Missing children beech me
- [ ] Duplicate values

---

## 🔗 11. Related Problems

| Problem | Variation |
|---|---|
| **102. Binary Tree Level Order Traversal** | Base problem, bina zigzag |
| **107. Level Order Traversal II** | Poora result reverse (bottom-up) |
| **199. Right Side View** | Har level ka last node |
| **515. Find Largest Value in Each Tree Row** | Har level ka max |
| **637. Average of Levels in Binary Tree** | Har level ka average |
| **429. N-ary Tree Level Order Traversal** | Same, N children |
| **987. Vertical Order Traversal** | Level + column dono |
| **116 / 117. Populating Next Right Pointers** | Level ke nodes ko link karna |

---

## 🎯 12. Interview Talking Points

1. *"Yeh level order traversal hai, bas alternate levels ulte chahiye."*
2. *"Queue ka order L → R hi rakhta hu, kyunki badal diya to agle level ka order bigad jaata hai. Sirf output row ko reverse karta hu."*
3. *"Ya row ko pehle se size ki banake direction ke hisaab se sahi index pe fill kar sakta hu, reverse ke bina."*
4. *"Time O(n), space O(w)."*
5. *"Do stacks se bhi ho sakta hai, jisme LIFO order khud direction handle karta hai."*

---

## ✅ 13. Final Revision Checklist

- [ ] Zigzag = Level Order + alternate reverse
- [ ] **Queue order mat badlo**, sirf row reverse karo
- [ ] Level 1-indexed: even reverse. 0-indexed: odd reverse
- [ ] Direction flag toggle yaad hai
- [ ] Index-fill alternative samajh aaya
- [ ] Two-stack approach ka idea pata hai
- [ ] Dry run `[3,9,20,null,null,15,7]` → `[[3],[20,9],[15,7]]` bina dekhe kar sakta hu

> **Memory hook:** 🔀 *"Queue seedhi, row ulti (har doosre level). Queue ko ulta kiya to level bigda."*
