# 📈 Dynamic Programming — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is Dynamic Programming?

**Dynamic Programming (DP)** solves problems by breaking them into **overlapping subproblems** and storing results to avoid recomputation.

### When to Use DP?
1. **Optimal substructure** — Optimal solution contains optimal solutions to subproblems
2. **Overlapping subproblems** — Same subproblems are solved repeatedly

### Two Approaches
| Approach | Description | Direction |
|----------|-------------|-----------|
| **Top-Down (Memoization)** | Recursive + cache | Start from original problem → break down |
| **Bottom-Up (Tabulation)** | Iterative + table | Start from base cases → build up |

---

## ⚡ DP Template

### Top-Down (Memoization)
```java
// Java
int[] memo;
int solve(int n) {
    if (n <= base) return baseValue;
    if (memo[n] != -1) return memo[n];
    memo[n] = /* recurrence relation */;
    return memo[n];
}
```
```cpp
// C++
vector<int> memo;
int solve(int n) {
    if (n <= base) return baseValue;
    if (memo[n] != -1) return memo[n];
    return memo[n] = /* recurrence relation */;
}
```

### Bottom-Up (Tabulation)
```java
// Java
int solve(int n) {
    int[] dp = new int[n + 1];
    dp[0] = baseValue;
    for (int i = 1; i <= n; i++) {
        dp[i] = /* recurrence relation using dp[i-1], dp[i-2], etc. */;
    }
    return dp[n];
}
```

---

## 🔥 Classic DP Problems

### 1. Fibonacci (The Hello World of DP)
```java
// Java — Bottom-Up
int fib(int n) {
    if (n <= 1) return n;
    int[] dp = new int[n + 1];
    dp[0] = 0; dp[1] = 1;
    for (int i = 2; i <= n; i++)
        dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}

// Space-optimized O(1)
int fib(int n) {
    if (n <= 1) return n;
    int prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```
```cpp
// C++ — Bottom-Up with space optimization
int fib(int n) {
    if (n <= 1) return n;
    int prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

### 2. Climbing Stairs
```java
// Java — "How many ways to reach step n? (1 or 2 steps at a time)"
int climbStairs(int n) {
    if (n <= 2) return n;
    int prev2 = 1, prev1 = 2;
    for (int i = 3; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```
```cpp
// C++
int climbStairs(int n) {
    if (n <= 2) return n;
    int prev2 = 1, prev1 = 2;
    for (int i = 3; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

### 3. 0/1 Knapsack
```java
// Java
int knapsack(int[] weights, int[] values, int capacity) {
    int n = weights.length;
    int[][] dp = new int[n + 1][capacity + 1];
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= capacity; w++) {
            dp[i][w] = dp[i-1][w]; // don't take item i
            if (weights[i-1] <= w)
                dp[i][w] = Math.max(dp[i][w], dp[i-1][w - weights[i-1]] + values[i-1]);
        }
    }
    return dp[n][capacity];
}
```
```cpp
// C++
int knapsack(vector<int>& weights, vector<int>& values, int capacity) {
    int n = weights.size();
    vector<vector<int>> dp(n + 1, vector<int>(capacity + 1, 0));
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= capacity; w++) {
            dp[i][w] = dp[i-1][w];
            if (weights[i-1] <= w)
                dp[i][w] = max(dp[i][w], dp[i-1][w - weights[i-1]] + values[i-1]);
        }
    }
    return dp[n][capacity];
}
```

### 4. Longest Common Subsequence (LCS)
```java
// Java
int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i-1) == text2.charAt(j-1))
                dp[i][j] = dp[i-1][j-1] + 1;
            else
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
        }
    }
    return dp[m][n];
}
```
```cpp
// C++
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i-1] == text2[j-1])
                dp[i][j] = dp[i-1][j-1] + 1;
            else
                dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
        }
    }
    return dp[m][n];
}
```

### 5. Coin Change (Minimum coins)
```java
// Java
int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);  // "infinity"
    dp[0] = 0;
    
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i)
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}
```
```cpp
// C++
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, amount + 1);
    dp[0] = 0;
    
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i)
                dp[i] = min(dp[i], dp[i - coin] + 1);
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}
```

### 6. Longest Increasing Subsequence (LIS)
```java
// Java — O(n²)
int lengthOfLIS(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n];
    Arrays.fill(dp, 1);
    int maxLen = 1;
    
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i])
                dp[i] = Math.max(dp[i], dp[j] + 1);
        }
        maxLen = Math.max(maxLen, dp[i]);
    }
    return maxLen;
}

// O(n log n) using binary search
int lengthOfLIS(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    for (int num : nums) {
        int pos = Collections.binarySearch(tails, num);
        if (pos < 0) pos = -(pos + 1);
        if (pos == tails.size()) tails.add(num);
        else tails.set(pos, num);
    }
    return tails.size();
}
```
```cpp
// C++ — O(n log n)
int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;
    for (int num : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), num);
        if (it == tails.end()) tails.push_back(num);
        else *it = num;
    }
    return tails.size();
}
```

### 7. House Robber
```java
// Java
int rob(int[] nums) {
    int prev2 = 0, prev1 = 0;
    for (int num : nums) {
        int curr = Math.max(prev1, prev2 + num);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```
```cpp
// C++
int rob(vector<int>& nums) {
    int prev2 = 0, prev1 = 0;
    for (int num : nums) {
        int curr = max(prev1, prev2 + num);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

### 8. Edit Distance
```java
// Java
int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i-1) == word2.charAt(j-1))
                dp[i][j] = dp[i-1][j-1];
            else
                dp[i][j] = 1 + Math.min(dp[i-1][j-1], Math.min(dp[i-1][j], dp[i][j-1]));
        }
    }
    return dp[m][n];
}
```
```cpp
// C++
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));
    
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i-1] == word2[j-1])
                dp[i][j] = dp[i-1][j-1];
            else
                dp[i][j] = 1 + min({dp[i-1][j-1], dp[i-1][j], dp[i][j-1]});
        }
    }
    return dp[m][n];
}
```

---

## 📊 DP Patterns Cheat Sheet

| Pattern | Examples | Key Idea |
|---------|----------|----------|
| **1D DP** | Fibonacci, Climbing Stairs, House Robber | `dp[i]` depends on previous states |
| **2D DP** | LCS, Edit Distance, Knapsack | `dp[i][j]` for two sequences |
| **Interval DP** | Matrix Chain, Burst Balloons | `dp[i][j]` for range [i, j] |
| **Knapsack** | 0/1 Knapsack, Coin Change, Subset Sum | Include/exclude items |
| **LIS type** | LIS, Russian Doll | Patience sorting / binary search |
| **String DP** | LCS, Edit Distance, Palindrome | Two string comparison |
| **Grid DP** | Unique Paths, Min Path Sum | `dp[i][j]` for grid position |
| **State Machine** | Best Time to Buy/Sell Stock | States: hold, sold, cooldown |
| **Bitmask DP** | TSP, Assign Tasks | `dp[mask]` for subset of items |

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Start with **recursion**, add **memoization**, then convert to **tabulation**. |
| 2 | **Both**: Draw the **recurrence relation** before coding! |
| 3 | **Both**: Look for **space optimization** (do you really need the full table?). |
| 4 | **Java**: Use `Integer.MAX_VALUE` carefully — adding 1 causes overflow! Use `amount+1` instead. |
| 5 | **C++**: Initialize dp arrays explicitly. `vector<int>(n, 0)` or `memset`. |
| 6 | **Both**: If you see "minimum/maximum/count ways/is it possible" → think DP. |
| 7 | **Both**: Top-down is easier to write; bottom-up is usually faster (no recursion overhead). |

---

## 🎯 Must-Practice Interview Questions

1. Climbing Stairs
2. Coin Change
3. Longest Common Subsequence
4. Longest Increasing Subsequence
5. 0/1 Knapsack
6. House Robber / House Robber II
7. Edit Distance
8. Word Break
9. Unique Paths
10. Palindromic Substrings / Longest Palindromic Substring
11. Target Sum
12. Partition Equal Subset Sum
13. Best Time to Buy and Sell Stock (all variants)
14. Decode Ways
15. Matrix Chain Multiplication

---

[← Prev: Recursion](../13-Recursion-Backtracking/README.md) | [Back to Main](../README.md) | [Next: Graph Algorithms →](../15-Graph-Algorithms/README.md)
