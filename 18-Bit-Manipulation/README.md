# 18. Bit Manipulation 🔢

[⬅ Back to Main](../README.md) | [Next: Math & Number Theory ➡](../19-Math-Number-Theory/README.md)

---

## Why Bit Manipulation for Interviews?

Bit manipulation is a **favourite** topic of interviewers because:
- Tests low-level understanding of how computers work
- Leads to O(1) space and O(n) time solutions for tricky problems
- Every FAANG company has at least 1-2 bit questions in their pool

---

## Essential Bit Operations

| Operation | Java | C++ | What it does |
|-----------|------|-----|-------------|
| AND | `a & b` | `a & b` | 1 only if both bits are 1 |
| OR | `a \| b` | `a \| b` | 1 if either bit is 1 |
| XOR | `a ^ b` | `a ^ b` | 1 if bits are different |
| NOT | `~a` | `~a` | Flips all bits |
| Left Shift | `a << n` | `a << n` | Multiply by 2ⁿ |
| Right Shift | `a >> n` | `a >> n` | Divide by 2ⁿ (arithmetic) |
| Unsigned Right Shift | `a >>> n` | ❌ N/A | Java only! Fills with 0s |

### ⚠️ Java vs C++ Key Difference
- **Java** has `>>>` (unsigned right shift) — C++ does NOT
- **C++** has unsigned types (`unsigned int`) — Java does NOT (all ints are signed)
- **Java** `int` is always 32-bit; **C++** `int` size is platform-dependent (use `int32_t`)

---

## Must-Know Bit Tricks (Interview Gold ⭐)

### 1. Check if number is even/odd
```java
// Java
if ((n & 1) == 0) System.out.println("Even");
else System.out.println("Odd");
```
```cpp
// C++
if ((n & 1) == 0) cout << "Even";
else cout << "Odd";
```

### 2. Check if number is power of 2
```java
// Java
boolean isPowerOfTwo = (n > 0) && ((n & (n - 1)) == 0);
```
```cpp
// C++
bool isPowerOfTwo = (n > 0) && ((n & (n - 1)) == 0);
```
**Why it works:** Power of 2 has exactly one '1' bit. `n-1` flips all bits after that '1'. AND gives 0.

### 3. Count set bits (Number of 1s / Hamming Weight)
```java
// Java — Built-in
int count = Integer.bitCount(n);

// Java — Manual (Brian Kernighan's)
int count = 0;
while (n != 0) {
    n = n & (n - 1);  // removes lowest set bit
    count++;
}
```
```cpp
// C++ — Built-in
int count = __builtin_popcount(n);      // for int
int count = __builtin_popcountll(n);    // for long long

// C++ — Manual (Brian Kernighan's)
int count = 0;
while (n) {
    n = n & (n - 1);
    count++;
}
```

### 4. Get / Set / Clear / Toggle a specific bit
```java
// Java
int getBit    = (n >> i) & 1;           // Get ith bit
int setBit    = n | (1 << i);           // Set ith bit to 1
int clearBit  = n & ~(1 << i);         // Clear ith bit to 0
int toggleBit = n ^ (1 << i);          // Flip ith bit
```
```cpp
// C++ (identical syntax)
int getBit    = (n >> i) & 1;
int setBit    = n | (1 << i);
int clearBit  = n & ~(1 << i);
int toggleBit = n ^ (1 << i);
```

### 5. Get lowest set bit
```java
int lowestBit = n & (-n);  // isolates the rightmost 1-bit
```

### 6. Clear lowest set bit
```java
n = n & (n - 1);  // removes the rightmost 1-bit
```

### 7. Check if two numbers have opposite signs
```java
boolean oppositeSigns = ((a ^ b) < 0);
```

### 8. Swap two numbers without temp variable
```java
a = a ^ b;
b = a ^ b;
a = a ^ b;
```

---

## XOR Properties (Extremely Important!)

| Property | Formula | Use Case |
|----------|---------|----------|
| Self-inverse | `a ^ a = 0` | Find single number |
| Identity | `a ^ 0 = a` | No change |
| Commutative | `a ^ b = b ^ a` | Order doesn't matter |
| Associative | `(a^b)^c = a^(b^c)` | Group freely |

---

## Top Interview Problems

### Problem 1: Single Number (LC 136) — **Must Know**
> Given array where every element appears **twice** except one. Find that one.

```java
// Java — O(n) time, O(1) space
public int singleNumber(int[] nums) {
    int result = 0;
    for (int num : nums) {
        result ^= num;  // pairs cancel out!
    }
    return result;
}
```
```cpp
// C++
int singleNumber(vector<int>& nums) {
    int result = 0;
    for (int num : nums) {
        result ^= num;
    }
    return result;
}
```

### Problem 2: Single Number II (LC 137)
> Every element appears **three** times except one. Find that one.

```java
// Java — Bit counting approach
public int singleNumber(int[] nums) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        int sum = 0;
        for (int num : nums) {
            sum += (num >> i) & 1;
        }
        if (sum % 3 != 0) {
            result |= (1 << i);
        }
    }
    return result;
}
```
```cpp
// C++
int singleNumber(vector<int>& nums) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        int sum = 0;
        for (int num : nums) {
            sum += (num >> i) & 1;
        }
        if (sum % 3 != 0) {
            result |= (1 << i);
        }
    }
    return result;
}
```

### Problem 3: Single Number III (LC 260)
> Two elements appear once, rest appear twice. Find both.

```java
// Java
public int[] singleNumber(int[] nums) {
    int xor = 0;
    for (int n : nums) xor ^= n;

    int diffBit = xor & (-xor);  // lowest set bit (differentiates the two numbers)

    int a = 0, b = 0;
    for (int n : nums) {
        if ((n & diffBit) == 0) a ^= n;
        else b ^= n;
    }
    return new int[]{a, b};
}
```
```cpp
// C++
vector<int> singleNumber(vector<int>& nums) {
    int xorAll = 0;
    for (int n : nums) xorAll ^= n;

    int diffBit = xorAll & (-xorAll);

    int a = 0, b = 0;
    for (int n : nums) {
        if ((n & diffBit) == 0) a ^= n;
        else b ^= n;
    }
    return {a, b};
}
```

### Problem 4: Counting Bits (LC 338)
> Return array where `ans[i]` = number of 1's in binary of `i`, for `0 <= i <= n`.

```java
// Java — DP approach O(n)
public int[] countBits(int n) {
    int[] dp = new int[n + 1];
    for (int i = 1; i <= n; i++) {
        dp[i] = dp[i >> 1] + (i & 1);  // dp[i/2] + last bit
    }
    return dp;
}
```
```cpp
// C++
vector<int> countBits(int n) {
    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        dp[i] = dp[i >> 1] + (i & 1);
    }
    return dp;
}
```

### Problem 5: Reverse Bits (LC 190)
```java
// Java
public int reverseBits(int n) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }
    return result;
}
```
```cpp
// C++
uint32_t reverseBits(uint32_t n) {
    uint32_t result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }
    return result;
}
```

### Problem 6: Subsets using Bitmask (LC 78)
> Generate all subsets of `[1,2,3]` using bits

```java
// Java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    int n = nums.length;

    for (int mask = 0; mask < (1 << n); mask++) {
        List<Integer> subset = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if ((mask & (1 << i)) != 0) {
                subset.add(nums[i]);
            }
        }
        result.add(subset);
    }
    return result;
}
```
```cpp
// C++
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result;
    int n = nums.size();

    for (int mask = 0; mask < (1 << n); mask++) {
        vector<int> subset;
        for (int i = 0; i < n; i++) {
            if (mask & (1 << i)) {
                subset.push_back(nums[i]);
            }
        }
        result.push_back(subset);
    }
    return result;
}
```

### Problem 7: Hamming Distance (LC 461)
```java
// Java
public int hammingDistance(int x, int y) {
    return Integer.bitCount(x ^ y);
}
```
```cpp
// C++
int hammingDistance(int x, int y) {
    return __builtin_popcount(x ^ y);
}
```

---

## Bitmask DP (Advanced)

Used when state involves a **subset of items** (n ≤ 20).

### Example: Traveling Salesman Problem (TSP)
```java
// Java — O(n² * 2ⁿ)
int[][] dp = new int[1 << n][n];
// dp[mask][i] = min cost to visit cities in 'mask', ending at city 'i'
for (int[] row : dp) Arrays.fill(row, Integer.MAX_VALUE);
dp[1][0] = 0; // start at city 0

for (int mask = 1; mask < (1 << n); mask++) {
    for (int u = 0; u < n; u++) {
        if (dp[mask][u] == Integer.MAX_VALUE) continue;
        if ((mask & (1 << u)) == 0) continue;
        for (int v = 0; v < n; v++) {
            if ((mask & (1 << v)) != 0) continue; // already visited
            int newMask = mask | (1 << v);
            dp[newMask][v] = Math.min(dp[newMask][v], dp[mask][u] + dist[u][v]);
        }
    }
}
```

---

## Quick Reference Cheat Sheet

| Trick | Code | Result |
|-------|------|--------|
| Turn off rightmost 1 | `n & (n-1)` | `1010 → 1000` |
| Isolate rightmost 1 | `n & (-n)` | `1010 → 0010` |
| Turn on rightmost 0 | `n \| (n+1)` | `1010 → 1011` |
| Check power of 2 | `n & (n-1) == 0` | `true/false` |
| Count 1s | `bitCount(n)` / `__builtin_popcount(n)` | count |
| Get ith bit | `(n >> i) & 1` | `0 or 1` |
| Set ith bit | `n \| (1 << i)` | sets bit |
| Clear ith bit | `n & ~(1 << i)` | clears bit |

---

## Must-Practice Problems ✅

| # | Problem | Difficulty | Key Concept |
|---|---------|-----------|-------------|
| 1 | Single Number (136) | Easy | XOR |
| 2 | Number of 1 Bits (191) | Easy | Brian Kernighan |
| 3 | Counting Bits (338) | Easy | DP + bits |
| 4 | Reverse Bits (190) | Easy | Bit by bit |
| 5 | Hamming Distance (461) | Easy | XOR + popcount |
| 6 | Power of Two (231) | Easy | n & (n-1) |
| 7 | Missing Number (268) | Easy | XOR |
| 8 | Single Number II (137) | Medium | Bit counting |
| 9 | Single Number III (260) | Medium | XOR + partition |
| 10 | Subsets (78) | Medium | Bitmask |
| 11 | Maximum XOR of Two (421) | Medium | Trie + XOR |
| 12 | Total Hamming Distance (477) | Medium | Bit position counting |

---

[⬅ Back to Main](../README.md) | [Next: Math & Number Theory ➡](../19-Math-Number-Theory/README.md)
