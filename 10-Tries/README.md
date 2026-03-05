# 🔤 Tries (Prefix Trees) — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Trie?

A **Trie** (pronounced "try") is a tree-like data structure used to store strings efficiently. Each node represents a **character**, and paths from root to nodes form **prefixes**.

### Key Features
- Fast **prefix-based** search
- All strings with a common prefix share the same path
- Used for autocomplete, spell checkers, IP routing, etc.

### Example
Inserting "cat", "car", "card", "dog":
```
        root
       /    \
      c      d
      |      |
      a      o
     / \     |
    t   r    g*
    *   |
        d*
(* = end of word)
```

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Node storage | `HashMap<Character, TrieNode>` or `TrieNode[26]` | `unordered_map<char, TrieNode*>` or `TrieNode*[26]` |
| Memory | GC manages | Manual `delete` or smart pointers |
| No built-in Trie | Implement manually | Implement manually |

---

## 📝 Trie Implementation

### Using Array (26 lowercase letters — faster, more common in interviews)

```java
// Java
class Trie {
    private TrieNode root;
    
    class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEndOfWord = false;
    }
    
    public Trie() {
        root = new TrieNode();
    }
    
    // INSERT — O(m) where m = word length
    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null)
                node.children[idx] = new TrieNode();
            node = node.children[idx];
        }
        node.isEndOfWord = true;
    }
    
    // SEARCH — O(m)
    public boolean search(String word) {
        TrieNode node = find(word);
        return node != null && node.isEndOfWord;
    }
    
    // PREFIX SEARCH — O(m)
    public boolean startsWith(String prefix) {
        return find(prefix) != null;
    }
    
    private TrieNode find(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return null;
            node = node.children[idx];
        }
        return node;
    }
}
```

```cpp
// C++
class Trie {
    struct TrieNode {
        TrieNode* children[26] = {};  // all nullptr
        bool isEndOfWord = false;
        ~TrieNode() {
            for (auto child : children) delete child;
        }
    };
    
    TrieNode* root;

public:
    Trie() : root(new TrieNode()) {}
    ~Trie() { delete root; }
    
    // INSERT — O(m)
    void insert(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx])
                node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->isEndOfWord = true;
    }
    
    // SEARCH — O(m)
    bool search(const string& word) {
        TrieNode* node = find(word);
        return node && node->isEndOfWord;
    }
    
    // PREFIX SEARCH — O(m)
    bool startsWith(const string& prefix) {
        return find(prefix) != nullptr;
    }
    
private:
    TrieNode* find(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) return nullptr;
            node = node->children[idx];
        }
        return node;
    }
};
```

### Using HashMap (supports any characters)

```java
// Java
class TrieNode {
    Map<Character, TrieNode> children = new HashMap<>();
    boolean isEndOfWord = false;
}
```
```cpp
// C++
struct TrieNode {
    unordered_map<char, TrieNode*> children;
    bool isEndOfWord = false;
};
```

---

## 📊 Time & Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Insert | O(m) | O(m) per word |
| Search | O(m) | O(1) |
| Starts With | O(m) | O(1) |
| Delete | O(m) | O(1) |

> m = length of word/prefix  
> Total space: O(N × m × alphabet_size) worst case, where N = number of words

---

## 🔥 Common Interview Patterns

### 1. Word Search II (Trie + DFS on Grid)
```java
// Java
class Solution {
    int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
    
    public List<String> findWords(char[][] board, String[] words) {
        // Build trie from words
        TrieNode root = new TrieNode();
        for (String word : words) {
            TrieNode node = root;
            for (char c : word.toCharArray()) {
                int idx = c - 'a';
                if (node.children[idx] == null) node.children[idx] = new TrieNode();
                node = node.children[idx];
            }
            node.word = word; // store complete word at end node
        }
        
        List<String> result = new ArrayList<>();
        for (int i = 0; i < board.length; i++)
            for (int j = 0; j < board[0].length; j++)
                dfs(board, i, j, root, result);
        return result;
    }
    
    void dfs(char[][] board, int i, int j, TrieNode node, List<String> result) {
        if (i < 0 || i >= board.length || j < 0 || j >= board[0].length) return;
        char c = board[i][j];
        if (c == '#' || node.children[c - 'a'] == null) return;
        node = node.children[c - 'a'];
        if (node.word != null) { result.add(node.word); node.word = null; }
        board[i][j] = '#'; // mark visited
        for (int[] d : dirs) dfs(board, i + d[0], j + d[1], node, result);
        board[i][j] = c;   // restore
    }
}
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    String word = null;
}
```

### 2. Design Add and Search Words (with wildcard '.')
```java
// Java
class WordDictionary {
    TrieNode root = new TrieNode();
    
    public void addWord(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            if (node.children[c - 'a'] == null)
                node.children[c - 'a'] = new TrieNode();
            node = node.children[c - 'a'];
        }
        node.isEnd = true;
    }
    
    public boolean search(String word) {
        return dfs(word, 0, root);
    }
    
    private boolean dfs(String word, int idx, TrieNode node) {
        if (idx == word.length()) return node.isEnd;
        char c = word.charAt(idx);
        if (c == '.') {
            for (TrieNode child : node.children)
                if (child != null && dfs(word, idx + 1, child)) return true;
            return false;
        } else {
            if (node.children[c - 'a'] == null) return false;
            return dfs(word, idx + 1, node.children[c - 'a']);
        }
    }
}
```
```cpp
// C++
class WordDictionary {
    struct TrieNode {
        TrieNode* children[26] = {};
        bool isEnd = false;
    };
    TrieNode* root = new TrieNode();
    
public:
    void addWord(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children[c - 'a'])
                node->children[c - 'a'] = new TrieNode();
            node = node->children[c - 'a'];
        }
        node->isEnd = true;
    }
    
    bool search(const string& word) {
        return dfs(word, 0, root);
    }
    
    bool dfs(const string& word, int idx, TrieNode* node) {
        if (idx == word.size()) return node->isEnd;
        char c = word[idx];
        if (c == '.') {
            for (auto child : node->children)
                if (child && dfs(word, idx + 1, child)) return true;
            return false;
        } else {
            if (!node->children[c - 'a']) return false;
            return dfs(word, idx + 1, node->children[c - 'a']);
        }
    }
};
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Array-based trie (26 children) is faster but uses more memory. HashMap-based is flexible. |
| 2 | **C++**: Don't forget to delete nodes to avoid memory leaks! Use destructor. |
| 3 | **Both**: Store the complete **word** at the end node to easily retrieve it. |
| 4 | **Both**: Trie + DFS is a powerful combo for grid/word problems. |
| 5 | **Both**: Trie is best when you need **prefix operations** — otherwise HashMap is simpler. |

---

## 🎯 Must-Practice Interview Questions

1. Implement Trie (Prefix Tree)
2. Design Add and Search Words Data Structure
3. Word Search II
4. Replace Words
5. Longest Word in Dictionary
6. Map Sum Pairs
7. Maximum XOR of Two Numbers (XOR Trie)
8. Palindrome Pairs
9. Search Suggestions System
10. Word Break (can be solved with Trie)

---

[← Prev: Graphs](../09-Graphs/README.md) | [Back to Main](../README.md) | [Next: Sorting Algorithms →](../11-Sorting-Algorithms/README.md)
