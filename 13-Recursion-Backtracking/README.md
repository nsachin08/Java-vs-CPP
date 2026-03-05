# 🔄 Recursion & Backtracking — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is Recursion?

**Recursion** is when a function calls itself to solve smaller subproblems. Every recursive function needs:
1. **Base case** — When to stop
2. **Recursive case** — Break problem into smaller pieces

### What is Backtracking?
**Backtracking** is recursion + **undo/revert** choices. You explore all possibilities, and when a path doesn't work, you "backtrack" (undo the last choice) and try another.

```
Recursion:     Solve by breaking into subproblems
Backtracking:  Recursion + explore choices + undo bad choices
```

---

## ⚡ Recursion Template

```java
// Java
returnType solve(params) {
    // 1. Base case
    if (baseCondition) return baseValue;
    
    // 2. Recursive case
    // Process current + recurse on smaller problem
    return solve(smallerParams);
}
```
```cpp
// C++
returnType solve(params) {
    if (baseCondition) return baseValue;
    return solve(smallerParams);
}
```

## ⚡ Backtracking Template

```java
// Java
void backtrack(result, currentState, choices) {
    // 1. Base case: found a valid solution
    if (isComplete(currentState)) {
        result.add(copy of currentState);
        return;
    }
    
    // 2. Try each choice
    for (choice in choices) {
        if (isValid(choice)) {
            make(choice);                   // DO
            backtrack(result, currentState, remaining);  // RECURSE
            undo(choice);                   // UNDO (backtrack!)
        }
    }
}
```

---

## 📝 Classic Recursion Examples

### 1. Factorial
```java
// Java
int factorial(int n) {
    if (n <= 1) return 1;        // base case
    return n * factorial(n - 1); // recursive case
}
```
```cpp
// C++
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

### 2. Fibonacci
```java
// Java — Naive O(2^n)
int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}

// With memoization — O(n)
int fib(int n, int[] memo) {
    if (n <= 1) return n;
    if (memo[n] != 0) return memo[n];
    memo[n] = fib(n - 1, memo) + fib(n - 2, memo);
    return memo[n];
}
```
```cpp
// C++
int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}

// With memoization
int fib(int n, vector<int>& memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    return memo[n] = fib(n - 1, memo) + fib(n - 2, memo);
}
```

### 3. Power (Fast Exponentiation)
```java
// Java — O(log n)
double myPow(double x, int n) {
    if (n == 0) return 1;
    if (n < 0) { x = 1 / x; n = -n; }
    if (n % 2 == 0) return myPow(x * x, n / 2);
    return x * myPow(x * x, n / 2);
}
```
```cpp
// C++
double myPow(double x, long n) {
    if (n == 0) return 1;
    if (n < 0) { x = 1 / x; n = -n; }
    if (n % 2 == 0) return myPow(x * x, n / 2);
    return x * myPow(x * x, n / 2);
}
```

---

## 🔥 Backtracking Problems

### 1. Subsets (Generate all subsets)
```java
// Java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}

void backtrack(int[] nums, int start, List<Integer> current, List<List<Integer>> result) {
    result.add(new ArrayList<>(current));  // add copy!
    for (int i = start; i < nums.length; i++) {
        current.add(nums[i]);             // CHOOSE
        backtrack(nums, i + 1, current, result); // EXPLORE
        current.remove(current.size() - 1); // UNCHOOSE (backtrack)
    }
}
```
```cpp
// C++
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result;
    vector<int> current;
    backtrack(nums, 0, current, result);
    return result;
}

void backtrack(vector<int>& nums, int start, vector<int>& current, vector<vector<int>>& result) {
    result.push_back(current);
    for (int i = start; i < nums.size(); i++) {
        current.push_back(nums[i]);
        backtrack(nums, i + 1, current, result);
        current.pop_back();
    }
}
```

### 2. Permutations
```java
// Java
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, new boolean[nums.length], new ArrayList<>(), result);
    return result;
}

void backtrack(int[] nums, boolean[] used, List<Integer> current, List<List<Integer>> result) {
    if (current.size() == nums.length) {
        result.add(new ArrayList<>(current));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true;
        current.add(nums[i]);
        backtrack(nums, used, current, result);
        current.remove(current.size() - 1);
        used[i] = false;
    }
}
```
```cpp
// C++
vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> result;
    vector<int> current;
    vector<bool> used(nums.size(), false);
    backtrack(nums, used, current, result);
    return result;
}

void backtrack(vector<int>& nums, vector<bool>& used, vector<int>& current, vector<vector<int>>& result) {
    if (current.size() == nums.size()) {
        result.push_back(current);
        return;
    }
    for (int i = 0; i < nums.size(); i++) {
        if (used[i]) continue;
        used[i] = true;
        current.push_back(nums[i]);
        backtrack(nums, used, current, result);
        current.pop_back();
        used[i] = false;
    }
}
```

### 3. Combination Sum
```java
// Java — elements can be reused
public List<List<Integer>> combinationSum(int[] candidates, int target) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(candidates, target, 0, new ArrayList<>(), result);
    return result;
}

void backtrack(int[] candidates, int remaining, int start, List<Integer> current, List<List<Integer>> result) {
    if (remaining == 0) { result.add(new ArrayList<>(current)); return; }
    if (remaining < 0) return;
    for (int i = start; i < candidates.length; i++) {
        current.add(candidates[i]);
        backtrack(candidates, remaining - candidates[i], i, current, result); // i, not i+1 (reuse!)
        current.remove(current.size() - 1);
    }
}
```
```cpp
// C++
vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    vector<vector<int>> result;
    vector<int> current;
    backtrack(candidates, target, 0, current, result);
    return result;
}

void backtrack(vector<int>& candidates, int remaining, int start, vector<int>& current, vector<vector<int>>& result) {
    if (remaining == 0) { result.push_back(current); return; }
    if (remaining < 0) return;
    for (int i = start; i < candidates.size(); i++) {
        current.push_back(candidates[i]);
        backtrack(candidates, remaining - candidates[i], i, current, result);
        current.pop_back();
    }
}
```

### 4. N-Queens
```java
// Java
public List<List<String>> solveNQueens(int n) {
    List<List<String>> result = new ArrayList<>();
    char[][] board = new char[n][n];
    for (char[] row : board) Arrays.fill(row, '.');
    backtrack(board, 0, result);
    return result;
}

void backtrack(char[][] board, int row, List<List<String>> result) {
    if (row == board.length) {
        List<String> solution = new ArrayList<>();
        for (char[] r : board) solution.add(new String(r));
        result.add(solution);
        return;
    }
    for (int col = 0; col < board.length; col++) {
        if (isValid(board, row, col)) {
            board[row][col] = 'Q';
            backtrack(board, row + 1, result);
            board[row][col] = '.';  // backtrack
        }
    }
}

boolean isValid(char[][] board, int row, int col) {
    for (int i = 0; i < row; i++) {
        if (board[i][col] == 'Q') return false;
        if (col - (row - i) >= 0 && board[i][col - (row - i)] == 'Q') return false;
        if (col + (row - i) < board.length && board[i][col + (row - i)] == 'Q') return false;
    }
    return true;
}
```
```cpp
// C++
vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> result;
    vector<string> board(n, string(n, '.'));
    backtrack(board, 0, result);
    return result;
}

void backtrack(vector<string>& board, int row, vector<vector<string>>& result) {
    if (row == board.size()) { result.push_back(board); return; }
    for (int col = 0; col < board.size(); col++) {
        if (isValid(board, row, col)) {
            board[row][col] = 'Q';
            backtrack(board, row + 1, result);
            board[row][col] = '.';
        }
    }
}

bool isValid(vector<string>& board, int row, int col) {
    for (int i = 0; i < row; i++) {
        if (board[i][col] == 'Q') return false;
        if (col - (row - i) >= 0 && board[i][col - (row - i)] == 'Q') return false;
        if (col + (row - i) < board.size() && board[i][col + (row - i)] == 'Q') return false;
    }
    return true;
}
```

### 5. Word Search
```java
// Java
public boolean exist(char[][] board, String word) {
    for (int i = 0; i < board.length; i++)
        for (int j = 0; j < board[0].length; j++)
            if (dfs(board, word, i, j, 0)) return true;
    return false;
}

boolean dfs(char[][] board, String word, int i, int j, int idx) {
    if (idx == word.length()) return true;
    if (i < 0 || i >= board.length || j < 0 || j >= board[0].length || board[i][j] != word.charAt(idx)) return false;
    char temp = board[i][j];
    board[i][j] = '#';  // mark visited
    boolean found = dfs(board, word, i+1, j, idx+1) || dfs(board, word, i-1, j, idx+1) ||
                    dfs(board, word, i, j+1, idx+1) || dfs(board, word, i, j-1, idx+1);
    board[i][j] = temp;  // backtrack
    return found;
}
```
```cpp
// C++
bool exist(vector<vector<char>>& board, string word) {
    for (int i = 0; i < board.size(); i++)
        for (int j = 0; j < board[0].size(); j++)
            if (dfs(board, word, i, j, 0)) return true;
    return false;
}

bool dfs(vector<vector<char>>& board, string& word, int i, int j, int idx) {
    if (idx == word.size()) return true;
    if (i < 0 || i >= board.size() || j < 0 || j >= board[0].size() || board[i][j] != word[idx]) return false;
    char temp = board[i][j];
    board[i][j] = '#';
    bool found = dfs(board, word, i+1, j, idx+1) || dfs(board, word, i-1, j, idx+1) ||
                 dfs(board, word, i, j+1, idx+1) || dfs(board, word, i, j-1, idx+1);
    board[i][j] = temp;
    return found;
}
```

---

## 📊 Complexity Analysis

| Problem | Time | Space |
|---------|------|-------|
| Subsets | O(2ⁿ) | O(n) recursion depth |
| Permutations | O(n!) | O(n) |
| Combination Sum | O(2^target) | O(target) |
| N-Queens | O(n!) | O(n²) |
| Word Search | O(m·n·4^L) | O(L) where L = word length |

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Always add a **copy** of current state to result, not a reference! |
| 2 | **Java**: `result.add(new ArrayList<>(current))` — not `result.add(current)` |
| 3 | **Both**: Backtracking = make choice → recurse → undo choice. |
| 4 | **Both**: Use `start` index to avoid duplicates in combinations. |
| 5 | **Both**: Use `used[]` boolean array for permutations. |
| 6 | **Both**: For duplicates: sort first, then skip `if (i > start && nums[i] == nums[i-1])`. |
| 7 | **Both**: Think about recursion tree depth = stack space consumed. |

---

## 🎯 Must-Practice Interview Questions

1. Subsets / Subsets II
2. Permutations / Permutations II
3. Combination Sum / Combination Sum II
4. N-Queens
5. Word Search
6. Palindrome Partitioning
7. Generate Parentheses
8. Letter Combinations of Phone Number
9. Sudoku Solver
10. Restore IP Addresses

---

[← Prev: Binary Search](../12-Binary-Search/README.md) | [Back to Main](../README.md) | [Next: Dynamic Programming →](../14-Dynamic-Programming/README.md)
