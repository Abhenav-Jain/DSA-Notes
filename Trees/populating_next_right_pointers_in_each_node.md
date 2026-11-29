# 🔗 LeetCode 116 — Populating Next Right Pointers in Each Node

> **Difficulty:** Medium  |  **Pattern:** BFS Level Linking / O(1) Space using Existing `next` Pointers  |  **Time:** O(n)  |  **Space:** O(w) BFS, **O(1)** optimal

---

## 🏷️ Tags

`Tree` · `Binary Tree` · `Perfect Binary Tree` · `BFS` · `Linked List Pointers` · `O(1) Space` · `Level Order`

---

## ⚡ 30-Second Recap

| Cheez | Yaad rakhne wali baat |
|---|---|
| Tree type | **Perfect binary tree** (saare leaves same level pe, har internal node ke 2 children) |
| Goal | Har node ka `next` pointer apne **right neighbour** (same level) ko point kare. Level ke last node ka `next = NULL` |
| BFS approach | Level order me, har node ko **agle node** se jodo (aapka version: NULL marker; ya `size` snapshot) |
| ⭐ O(1) space | **Pehle se bane `next` pointers** ko hi level traversal ke liye use karo |
| Same parent link | `node->left->next = node->right` |
| Cross parent link | `node->right->next = node->next->left` (agar `node->next` hai) |
| Follow-up | Constant extra space (recursion stack gina nahi jaata) |

**One-liner:** *"Upar wali level ke `next` pointers se chalte hue neeche wali level ke `next` pointers bana do."*

---

## 📝 1. Problem Statement

**Perfect binary tree** diya hai (saare leaves ek hi level pe, har parent ke dono children). Node ki definition:

```cpp
class Node {
public:
    int val;
    Node* left;
    Node* right;
    Node* next;
};
```

Har `next` pointer ko **apne next right node** pe point karao. Agar next right node nahi hai to `next = NULL` rakho. Shuru me saare `next` pointers `NULL` hote hain.

**Constraints:** nodes `[0, 2¹² − 1]`, `-1000 <= Node.val <= 1000`

**Follow-up:** Sirf constant extra space use karo. (Recursion ka implicit stack extra space nahi gina jaata.)

### Example

```
Input:            1                 Output (next pointers):
                /   \
               2     3              1 → NULL
              / \   / \             2 → 3 → NULL
             4   5 6   7            4 → 5 → 6 → 7 → NULL
```

LeetCode format me output: `[1,#,2,3,#,4,5,6,7,#]` (`#` = level ka end).

---

## 🧠 2. Core Intuition

### Level order = Neighbours ka order

BFS me ek level ke nodes queue se **left to right** nikalte hain. Matlab queue me **ek node ke baad jo aata hai wahi uska right neighbour** hai. Bas use `next` bana do.

### Level boundary kaise pata chale?

Last node ko **agle level ke first node se nahi** jodna. Iske liye do tarike:

| Tarika | Idea |
|---|---|
| **NULL marker** (aapka) | Queue me har level ke baad ek `NULL` daalo |
| **Size snapshot** | Level ke shuru me `size = q.size()`, aur `i < size - 1` tak hi link |

### ⭐ O(1) space ka idea (perfect tree ka fayda)

Perfect tree me **har node ke dono children hote hain**. Maan lo level `L` ke saare `next` pointers pehle se ban chuke hain. Ab level `L+1` ke `next` pointers **L ki `next` chain pe chalte hue** bana sakte ho:

```
Level L:      A  →  B  →  C          (next pointers bane hue)
             / \   / \   / \
Level L+1:  a1 a2 b1 b2 c1 c2

Same parent:   a1 → a2,   b1 → b2,   c1 → c2      (node->left->next = node->right)
Cross parent:  a2 → b1,   b2 → c1                 (node->right->next = node->next->left)
```

Queue ki zarurat hi nahi, kyunki **`next` chain khud hi level ki linked list hai**.

---

## 💻 3. Solution 1: BFS with NULL Marker (aapka version)

```cpp
class Solution {
public:
    Node* connect(Node* root) {
        queue<Node*> q;
        q.push(root);
        q.push(NULL);                                   // level 0 ka end-marker
        Node* prev = NULL;
        if (root == NULL || root->left == NULL) {
            return root;                                // perfect tree: left nahi = leaf
        }
        while (q.size() > 0) {
            Node* curr = q.front();
            q.pop();
            if (curr == NULL) {                         // level khatam
                if (q.size() == 0) {
                    break;                              // koi level bachi nahi
                }
                q.push(NULL);                           // agle level ka end-marker
            } else {
                if (curr->left != NULL) {
                    q.push(curr->left);
                }
                if (curr->right != NULL) {
                    q.push(curr->right);
                }
                if (prev != NULL) {
                    prev->next = curr;                  // pichhle node ko jodo
                }
            }
            prev = curr;                                // marker pe prev = NULL, to level cross link nahi banta
        }
        return root;
    }
};
```

### 🧠 Kaise kaam karta hai

- `prev` pichhla node hai. Same level me hai to `prev->next = curr`.
- Jab `curr == NULL` (marker) aata hai to `prev = NULL` ho jaata hai. Isse **next level ka pehla node** pichhli level ke last node se **link nahi hota**. 
- Last node ka `next` `NULL` hi rehta hai (kyunki constructor me `NULL` hai aur kabhi assign nahi hota).
- **Marker re-push** (`q.push(NULL)`) tabhi jab queue khaali na ho. Warna **infinite loop**.

### ✅ Kya achha hai

- Marker approach sahi hai, aur `prev` reset logic bilkul theek.
- `root->left == NULL` early return perfect tree me valid hai (left nahi to leaf hi hai, ya single node).

### ⚠️ Dhyan rakhne wali baat

Yeh early return `root->left == NULL` **sirf LC 116 (perfect tree)** ke liye sahi hai. **LC 117 (any binary tree)** me agar root ke sirf **right child** ho, to `root->left == NULL` hoga par tree single-node nahi hai. Wahan yeh code galat result dega.

---

## 🔍 4. Dry Run (Solution 1): tree `[1,2,3,4,5,6,7]`

Queue me `N` = NULL marker.

| Step | `curr` | Action | Queue (baad me) | `prev` |
|---|---|---|---|---|
| init | | push 1, push N | `[1, N]` | NULL |
| 1 | 1 | push 2, 3. `prev` NULL, link nahi | `[N, 2, 3]` | 1 |
| 2 | N | queue khaali nahi, push N | `[2, 3, N]` | NULL |
| 3 | 2 | push 4, 5. `prev` NULL, link nahi | `[3, N, 4, 5]` | 2 |
| 4 | 3 | push 6, 7. **`2->next = 3`** | `[N, 4, 5, 6, 7]` | 3 |
| 5 | N | push N | `[4, 5, 6, 7, N]` | NULL |
| 6 | 4 | leaf, `prev` NULL | `[5, 6, 7, N]` | 4 |
| 7 | 5 | **`4->next = 5`** | `[6, 7, N]` | 5 |
| 8 | 6 | **`5->next = 6`** | `[7, N]` | 6 |
| 9 | 7 | **`6->next = 7`** | `[N]` | 7 |
| 10 | N | queue khaali → **break** | `[]` | |

Result: `2→3`, `4→5→6→7`, aur `1`, `3`, `7` ka `next = NULL` ✅

---

## 💻 5. Solution 2: BFS with Size Snapshot (Marker ke bina)

```cpp
Node* connect(Node* root) {
    if (!root) return root;
    queue<Node*> q;
    q.push(root);
    while (!q.empty()) {
        int size = q.size();                          // level ke nodes
        for (int i = 0; i < size; i++) {
            Node* node = q.front();
            q.pop();
            if (i < size - 1) {
                node->next = q.front();               // same level ka agla node
            }
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    return root;
}
```

**Kyun `q.front()` sahi hai?** Pop ke baad queue ke aage abhi bhi **isi level ke bache nodes** hain (children baad me push hote hain, peeche). To `q.front()` hi right neighbour hai. Last node (`i == size-1`) ko link nahi karte, uska `next` NULL rehta hai.

> 📌 Yeh version **LC 117 me bhi** chalta hai (kyunki koi perfect-tree assumption nahi).

---

## 💻 6. Solution 3: O(1) Space, Iterative ⭐ (Follow-up)

```cpp
Node* connect(Node* root) {
    Node* leftmost = root;                              // har level ka pehla node
    while (leftmost && leftmost->left) {                // jab tak bachche (agli level) hain
        Node* head = leftmost;
        while (head) {                                  // current level ki `next` chain pe chalo
            head->left->next = head->right;             // same parent ke bachche
            if (head->next) {
                head->right->next = head->next->left;   // alag parent ke bachche
            }
            head = head->next;
        }
        leftmost = leftmost->left;                      // agli level ka pehla node
    }
    return root;
}
```

### 🧠 Kaise kaam karta hai

| Variable | Matlab |
|---|---|
| `leftmost` | Jis level ke `next` pointers **pehle se bane** hain, uska pehla node |
| `head` | Us level pe chalta hua pointer (`next` chain se) |

- **Level 0:** Sirf root. `root->left->next = root->right`.
- **Level 1:** `next` pointers pichhle step me ban chuke hain (2→3). Ab `head = 2`: `4→5`, `2->next` (3) hai, to `5→6` (`5->next = 3->left`). Phir `head = 3`: `6→7`, `3->next` NULL hai, to cross link nahi.
- Phir `leftmost = leftmost->left` se agli level.

### 🔍 Dry Run (`[1,2,3,4,5,6,7]`)

| `leftmost` | `head` | Action |
|---|---|---|
| 1 | 1 | `2->next = 3`. `1->next` NULL, cross nahi |
| 2 | 2 | `4->next = 5`. `2->next = 3` hai, to `5->next = 3->left = 6` |
| 2 | 3 | `6->next = 7`. `3->next` NULL, cross nahi |
| 4 | | `4->left` NULL, loop khatam |

Result ✅

---

## 💻 7. Solution 4: Recursive (O(h) stack, koi queue nahi)

```cpp
Node* connect(Node* root) {
    if (!root || !root->left) return root;
    root->left->next = root->right;                          // same parent
    if (root->next) {
        root->right->next = root->next->left;                // cross parent
    }
    connect(root->left);
    connect(root->right);
    return root;
}
```

**Order important hai:** Pehle current node ke bachchon ko link karo, **phir** recurse. Isse jab hum kisi node `X` pe pahunchte hain, uska `X->next` **pehle se set** hota hai (parent ne set kiya), aur cross-link (`X->right->next = X->next->left`) kaam kar jaata hai.

---

## ⏱️ 8. Complexity

| Approach | Time | Space |
|---|---|---|
| BFS + NULL marker (aapka) | O(n) | O(w) ≈ O(n/2) last level |
| BFS + size snapshot | O(n) | O(w) |
| **Iterative using `next` pointers** | O(n) | **O(1)** ⭐ |
| Recursive (preorder) | O(n) | O(h) call stack (extra space gina nahi jaata) |

---

## ⚠️ 9. Common Mistakes

1. **Marker ke baad `q.push(NULL)` ke liye empty check na karna.** Queue me sirf NULL bacha to infinite loop.
2. **`prev` ko marker pe reset na karna.** Pichhli level ka last node agli level ke first se link ho jaata hai.
3. **Last node ko NULL se explicitly jodna.** Zarurat nahi, default `NULL` hai (par jodna harmful bhi nahi).
4. **O(1) solution me `head->next` check bhoolna** (cross-link pe NULL deref crash).
5. **O(1) solution me `leftmost->left` check bhoolna** (leaf level pe crash).
6. **Recursive me pehle recurse, baad me link karna.** Cross-link ke liye `root->next` ready nahi hoga.
7. **LC 116 ka `root->left == NULL` shortcut LC 117 me use karna.** Wahan galat.
8. **Perfect tree ka assumption general tree pe lagana** (O(1) solution 117 me alag chalta hai).

---

## 🧪 10. Edge Cases Checklist

- [ ] Empty tree → `NULL`
- [ ] Single node → `next = NULL`
- [ ] Do levels (root + 2 children) → `2→3`
- [ ] Perfect tree depth 3 (Example)
- [ ] Deep perfect tree (depth 12, 4095 nodes)
- [ ] Har level ke last node ka `next` `NULL`
- [ ] Cross-parent links (`5→6` jaisa)

---

## 🔗 11. Related Problems

| Problem | Link in concept |
|---|---|
| **117. Populating Next Right Pointers II** | **Kisi bhi** binary tree ke liye (perfect nahi). O(1) space me **dummy head** + tail pointer se |
| **102. Level Order Traversal** | Base BFS template |
| **199. Right Side View** | Level ka last node |
| **103. Zigzag Level Order** | Alternate direction |
| **662. Maximum Width of Binary Tree** | Level-wise indexing |
| **429. N-ary Tree Level Order** | N children |
| **114. Flatten Binary Tree to Linked List** | Tree pointers ko list jaisa banana |

### 🔁 LC 117 ka O(1) idea (short)

Perfect nahi hone par `left` ya `right` missing ho sakta hai. Tab **agli level ke liye ek dummy head** rakho aur ek `tail` pointer jo bachchon ko ek ke baad ek jodta jaaye. Level ki `next` chain pe chalte hue (`curr = curr->next`), jo bacha mile use `tail->next` se jodo.

---

## 🎯 12. Interview Talking Points

1. *"Perfect binary tree hai, to har node ke dono children hote hain."*
2. *"BFS se level order me har node ko apne right neighbour se jodta hu. Level boundary ke liye NULL marker ya size snapshot."*
3. *"Follow-up O(1) space ke liye: pichhli level ke already-set `next` pointers ko linked list ki tarah use karta hu. Same parent: `left->next = right`. Alag parent: `right->next = next->left`."*
4. *"Time O(n), space O(1)."*
5. *"Agar tree perfect na ho (LC 117), to missing children ke liye dummy head approach lagti hai."*

---

## ✅ 13. Final Revision Checklist

- [ ] Perfect tree ka matlab aur uska fayda
- [ ] BFS me level boundary: NULL marker / size snapshot
- [ ] Marker pe `prev = NULL` reset kyun
- [ ] O(1) solution: same-parent link + cross-parent link
- [ ] Recursive me **pehle link, phir recurse**
- [ ] LC 116 vs 117 ka farak (shortcut perfect tree ke liye hi)
- [ ] Dry run `[1,2,3,4,5,6,7]` → `4→5→6→7` bina dekhe kar sakta hu

> **Memory hook:** 🔗 *"Upar ki next-chain pe chalo, neeche ke links banao: bhai-bhai direct, cousin `next->left` se."*
