# 🌳 Trees & Binary Search Trees — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Tree?

A **tree** is a hierarchical data structure with a **root** node and child nodes forming a connected acyclic graph.

### Key Terms
- **Root** — Top node (no parent)
- **Leaf** — Node with no children
- **Height** — Longest path from root to leaf
- **Depth** — Distance from root to a node
- **Binary Tree** — Each node has at most 2 children
- **Binary Search Tree (BST)** — Left < Root < Right

### Types of Trees
| Type | Property |
|------|----------|
| Binary Tree | Max 2 children per node |
| BST | Left < Node < Right |
| Balanced BST | Height ≈ O(log n) |
| AVL Tree | Balance factor ≤ 1 |
| Red-Black Tree | Used in Java TreeMap, C++ map |
| Complete Binary Tree | All levels full except last (filled left→right) |
| Perfect Binary Tree | All internal nodes have 2 children, all leaves same level |
| Full Binary Tree | Every node has 0 or 2 children |

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Balanced BST (Map) | `TreeMap<K,V>` | `std::map<K,V>` |
| Balanced BST (Set) | `TreeSet<E>` | `std::set<T>` |
| Node null check | `node == null` | `node == nullptr` |
| Memory | GC handles it | Manual `delete` or smart ptrs |

---

## 📝 Tree Node Definition

```java
// Java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) {
        this.val = val;
        this.left = null;
        this.right = null;
    }
}
```
```cpp
// C++
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int val) : val(val), left(nullptr), right(nullptr) {}
};
```

---

## 🔧 Tree Traversals (Most Important!)

### 1. Inorder (Left → Root → Right) — gives **sorted order** for BST
```java
// Java - Recursive
public void inorder(TreeNode root) {
    if (root == null) return;
    inorder(root.left);
    System.out.print(root.val + " ");
    inorder(root.right);
}

// Java - Iterative (using stack)
public List<Integer> inorderIterative(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;
    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;
        }
        curr = stack.pop();
        result.add(curr.val);
        curr = curr.right;
    }
    return result;
}
```
```cpp
// C++ - Recursive
void inorder(TreeNode* root) {
    if (!root) return;
    inorder(root->left);
    cout << root->val << " ";
    inorder(root->right);
}

// C++ - Iterative
vector<int> inorderIterative(TreeNode* root) {
    vector<int> result;
    stack<TreeNode*> stk;
    TreeNode* curr = root;
    while (curr || !stk.empty()) {
        while (curr) {
            stk.push(curr);
            curr = curr->left;
        }
        curr = stk.top(); stk.pop();
        result.push_back(curr->val);
        curr = curr->right;
    }
    return result;
}
```

### 2. Preorder (Root → Left → Right) — used for **serialization**
```java
// Java
public void preorder(TreeNode root) {
    if (root == null) return;
    System.out.print(root.val + " ");
    preorder(root.left);
    preorder(root.right);
}
```
```cpp
// C++
void preorder(TreeNode* root) {
    if (!root) return;
    cout << root->val << " ";
    preorder(root->left);
    preorder(root->right);
}
```

### 3. Postorder (Left → Right → Root) — used for **deletion**
```java
// Java
public void postorder(TreeNode root) {
    if (root == null) return;
    postorder(root.left);
    postorder(root.right);
    System.out.print(root.val + " ");
}
```
```cpp
// C++
void postorder(TreeNode* root) {
    if (!root) return;
    postorder(root->left);
    postorder(root->right);
    cout << root->val << " ";
}
```

### 4. Level Order (BFS)
```java
// Java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```
```cpp
// C++
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int size = q.size();
        vector<int> level;
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front(); q.pop();
            level.push_back(node->val);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        result.push_back(level);
    }
    return result;
}
```

---

## 🛠️ BST Operations

### Search
```java
// Java
public TreeNode search(TreeNode root, int val) {
    if (root == null || root.val == val) return root;
    return val < root.val ? search(root.left, val) : search(root.right, val);
}
```
```cpp
// C++
TreeNode* search(TreeNode* root, int val) {
    if (!root || root->val == val) return root;
    return val < root->val ? search(root->left, val) : search(root->right, val);
}
```

### Insert
```java
// Java
public TreeNode insert(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);
    if (val < root.val) root.left = insert(root.left, val);
    else root.right = insert(root.right, val);
    return root;
}
```
```cpp
// C++
TreeNode* insert(TreeNode* root, int val) {
    if (!root) return new TreeNode(val);
    if (val < root->val) root->left = insert(root->left, val);
    else root->right = insert(root->right, val);
    return root;
}
```

### Delete
```java
// Java
public TreeNode delete(TreeNode root, int key) {
    if (root == null) return null;
    if (key < root.val) root.left = delete(root.left, key);
    else if (key > root.val) root.right = delete(root.right, key);
    else {
        // Node found
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;
        // Two children: find inorder successor (smallest in right subtree)
        TreeNode successor = root.right;
        while (successor.left != null) successor = successor.left;
        root.val = successor.val;
        root.right = delete(root.right, successor.val);
    }
    return root;
}
```
```cpp
// C++
TreeNode* deleteNode(TreeNode* root, int key) {
    if (!root) return nullptr;
    if (key < root->val) root->left = deleteNode(root->left, key);
    else if (key > root->val) root->right = deleteNode(root->right, key);
    else {
        if (!root->left) return root->right;
        if (!root->right) return root->left;
        TreeNode* successor = root->right;
        while (successor->left) successor = successor->left;
        root->val = successor->val;
        root->right = deleteNode(root->right, successor->val);
    }
    return root;
}
```

---

## 📊 Time Complexity

| Operation | BST (avg) | BST (worst - skewed) | Balanced BST |
|-----------|-----------|---------------------|-------------|
| Search | O(log n) | O(n) | O(log n) |
| Insert | O(log n) | O(n) | O(log n) |
| Delete | O(log n) | O(n) | O(log n) |
| Traversal | O(n) | O(n) | O(n) |

**Space**: O(n) for storage, O(h) for recursion stack where h = height

---

## 🔥 Common Interview Patterns

### 1. Maximum Depth of Binary Tree
```java
// Java
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```
```cpp
// C++
int maxDepth(TreeNode* root) {
    if (!root) return 0;
    return 1 + max(maxDepth(root->left), maxDepth(root->right));
}
```

### 2. Check if BST is Valid
```java
// Java
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}
private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) && validate(node.right, node.val, max);
}
```
```cpp
// C++
bool isValidBST(TreeNode* root) {
    return validate(root, LONG_MIN, LONG_MAX);
}
bool validate(TreeNode* node, long mn, long mx) {
    if (!node) return true;
    if (node->val <= mn || node->val >= mx) return false;
    return validate(node->left, mn, node->val) && validate(node->right, node->val, mx);
}
```

### 3. Lowest Common Ancestor (BST)
```java
// Java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (p.val < root.val && q.val < root.val) return lowestCommonAncestor(root.left, p, q);
    if (p.val > root.val && q.val > root.val) return lowestCommonAncestor(root.right, p, q);
    return root;
}
```
```cpp
// C++
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (p->val < root->val && q->val < root->val) return lowestCommonAncestor(root->left, p, q);
    if (p->val > root->val && q->val > root->val) return lowestCommonAncestor(root->right, p, q);
    return root;
}
```

### 4. Invert Binary Tree
```java
// Java
public TreeNode invertTree(TreeNode root) {
    if (root == null) return null;
    TreeNode temp = root.left;
    root.left = invertTree(root.right);
    root.right = invertTree(temp);
    return root;
}
```
```cpp
// C++
TreeNode* invertTree(TreeNode* root) {
    if (!root) return nullptr;
    TreeNode* temp = root->left;
    root->left = invertTree(root->right);
    root->right = invertTree(temp);
    return root;
}
```

### 5. Diameter of Binary Tree
```java
// Java
int diameter = 0;
public int diameterOfBinaryTree(TreeNode root) {
    height(root);
    return diameter;
}
private int height(TreeNode node) {
    if (node == null) return 0;
    int left = height(node.left);
    int right = height(node.right);
    diameter = Math.max(diameter, left + right);
    return 1 + Math.max(left, right);
}
```
```cpp
// C++
int diameter = 0;
int diameterOfBinaryTree(TreeNode* root) {
    height(root);
    return diameter;
}
int height(TreeNode* node) {
    if (!node) return 0;
    int left = height(node->left);
    int right = height(node->right);
    diameter = max(diameter, left + right);
    return 1 + max(left, right);
}
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Most tree problems are solved with **recursion** (DFS). |
| 2 | **Both**: Think about what info to pass **down** (params) vs **up** (return). |
| 3 | **Both**: For level-by-level processing, use **BFS** (queue). |
| 4 | **Both**: Inorder traversal of a BST gives **sorted** output. |
| 5 | **C++**: Don't forget to `delete` nodes when removing from tree. |
| 6 | **Both**: Use `Long.MIN_VALUE`/`LONG_MIN` for BST validation bounds. |
| 7 | **Both**: A skewed BST degrades to O(n). Use balanced BSTs for guarantees. |

---

## 🎯 Must-Practice Interview Questions

1. Maximum Depth of Binary Tree
2. Invert Binary Tree
3. Validate BST
4. Level Order Traversal
5. Lowest Common Ancestor
6. Diameter of Binary Tree
7. Balanced Binary Tree
8. Serialize and Deserialize Binary Tree
9. Kth Smallest Element in BST
10. Binary Tree Right Side View
11. Path Sum / Path Sum II
12. Construct BT from Preorder and Inorder

---

[← Prev: HashMaps](../06-HashMaps/README.md) | [Back to Main](../README.md) | [Next: Heaps →](../08-Heaps-PriorityQueue/README.md)
