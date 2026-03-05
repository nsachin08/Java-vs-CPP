# 19. Math & Number Theory 🔢

[⬅ Back to Main](../README.md) | [Next: STL/Collections Cheat Sheet ➡](../20-STL-Collections-CheatSheet/README.md)

---

## Why Math for Interviews?

Math problems test **logical reasoning** and are common in:
- Online assessments (OA) — easy to auto-grade
- Google, Amazon, Microsoft interviews
- Competitive programming rounds

---

## 1. GCD & LCM

### Euclidean Algorithm — O(log(min(a,b)))

```java
// Java
int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}
// OR recursive:
int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }

int lcm(int a, int b) { return a / gcd(a, b) * b; }  // divide first to avoid overflow!
```
```cpp
// C++ — Built-in! (C++17)
#include <numeric>
int g = __gcd(a, b);         // works in all versions
int g = gcd(a, b);           // C++17
int l = lcm(a, b);           // C++17

// Manual
int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }
```

### ⚠️ Java vs C++
- **C++17** has built-in `gcd()` and `lcm()` in `<numeric>`
- **Java** has `BigInteger.gcd()` but no direct int version until you write your own

---

## 2. Prime Numbers

### Check if Prime — O(√n)
```java
// Java
boolean isPrime(int n) {
    if (n <= 1) return false;
    if (n <= 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (int i = 5; i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0) return false;
    }
    return true;
}
```
```cpp
// C++
bool isPrime(int n) {
    if (n <= 1) return false;
    if (n <= 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (int i = 5; (long long)i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0) return false;
    }
    return true;
}
```

### Sieve of Eratosthenes — O(n log log n)
> Find ALL primes up to n

```java
// Java
boolean[] sieve(int n) {
    boolean[] isPrime = new boolean[n + 1];
    Arrays.fill(isPrime, true);
    isPrime[0] = isPrime[1] = false;
    for (int i = 2; i * i <= n; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j <= n; j += i) {
                isPrime[j] = false;
            }
        }
    }
    return isPrime;
}
```
```cpp
// C++
vector<bool> sieve(int n) {
    vector<bool> isPrime(n + 1, true);
    isPrime[0] = isPrime[1] = false;
    for (int i = 2; i * i <= n; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j <= n; j += i) {
                isPrime[j] = false;
            }
        }
    }
    return isPrime;
}
```

### Prime Factorization — O(√n)
```java
// Java
List<int[]> primeFactors(int n) {
    List<int[]> factors = new ArrayList<>(); // {prime, count}
    for (int i = 2; i * i <= n; i++) {
        int count = 0;
        while (n % i == 0) {
            n /= i;
            count++;
        }
        if (count > 0) factors.add(new int[]{i, count});
    }
    if (n > 1) factors.add(new int[]{n, 1});
    return factors;
}
```
```cpp
// C++
vector<pair<int,int>> primeFactors(int n) {
    vector<pair<int,int>> factors;
    for (int i = 2; i * i <= n; i++) {
        int count = 0;
        while (n % i == 0) { n /= i; count++; }
        if (count > 0) factors.push_back({i, count});
    }
    if (n > 1) factors.push_back({n, 1});
    return factors;
}
```

---

## 3. Modular Arithmetic (Critical for Competitive Programming)

### Why Modulo?
Many problems say "return answer modulo 10⁹+7" because answers can be astronomically large.

```java
static final int MOD = 1_000_000_007;

// Addition
(a + b) % MOD

// Subtraction (avoid negative!)
((a - b) % MOD + MOD) % MOD

// Multiplication
(1L * a * b) % MOD   // use long to avoid overflow!
```
```cpp
const int MOD = 1e9 + 7;

// Addition
(a + b) % MOD

// Subtraction
((a - b) % MOD + MOD) % MOD

// Multiplication
(1LL * a * b) % MOD
```

### Fast Power (Modular Exponentiation) — O(log n)
```java
// Java
long power(long base, long exp, long mod) {
    long result = 1;
    base %= mod;
    while (exp > 0) {
        if ((exp & 1) == 1) {
            result = result * base % mod;
        }
        exp >>= 1;
        base = base * base % mod;
    }
    return result;
}
```
```cpp
// C++
long long power(long long base, long long exp, long long mod) {
    long long result = 1;
    base %= mod;
    while (exp > 0) {
        if (exp & 1) result = result * base % mod;
        exp >>= 1;
        base = base * base % mod;
    }
    return result;
}
```

### Modular Inverse (Fermat's Little Theorem)
> `a⁻¹ ≡ a^(p-2) mod p` (when p is prime)

```java
long modInverse(long a, long mod) {
    return power(a, mod - 2, mod);
}

// Modular division: (a / b) % MOD = (a * modInverse(b)) % MOD
```

---

## 4. Combinatorics (nCr)

### Pascal's Triangle Method — O(n²)
```java
// Java
long[][] C = new long[n + 1][n + 1];
for (int i = 0; i <= n; i++) {
    C[i][0] = 1;
    for (int j = 1; j <= i; j++) {
        C[i][j] = (C[i-1][j-1] + C[i-1][j]) % MOD;
    }
}
// C[n][r] gives nCr
```

### Using Factorials + Mod Inverse (for large n)
```java
// Java — Precompute factorials
long[] fact = new long[n + 1];
long[] invFact = new long[n + 1];
fact[0] = 1;
for (int i = 1; i <= n; i++) fact[i] = fact[i-1] * i % MOD;
invFact[n] = power(fact[n], MOD - 2, MOD);
for (int i = n - 1; i >= 0; i--) invFact[i] = invFact[i+1] * (i+1) % MOD;

long nCr(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fact[n] % MOD * invFact[r] % MOD * invFact[n-r] % MOD;
}
```

---

## 5. Power of Two / Three / Four

```java
// Power of 2
boolean isPow2 = (n > 0) && (n & (n - 1)) == 0;

// Power of 3
boolean isPow3 = (n > 0) && (1162261467 % n == 0); // 3^19 is largest int pow of 3

// Power of 4
boolean isPow4 = (n > 0) && (n & (n - 1)) == 0 && (n & 0xAAAAAAAA) == 0;
```

---

## 6. Square Root (Integer)

### Binary Search — O(log n)
```java
// Java
int mySqrt(int x) {
    if (x < 2) return x;
    long lo = 1, hi = x / 2;
    while (lo <= hi) {
        long mid = lo + (hi - lo) / 2;
        if (mid * mid == x) return (int)mid;
        else if (mid * mid < x) lo = mid + 1;
        else hi = mid - 1;
    }
    return (int)hi;
}
```

### Newton's Method — O(log n)
```java
int mySqrt(int x) {
    long r = x;
    while (r * r > x) {
        r = (r + x / r) / 2;
    }
    return (int)r;
}
```

---

## 7. Common Math Patterns

### Arithmetic Progression Sum
```
Sum = n * (first + last) / 2
Sum of 1..n = n * (n + 1) / 2
```

### Geometric Series
```
Sum = a * (rⁿ - 1) / (r - 1)
```

### Fibonacci
```java
// Java — O(n) iterative
int fib(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        int c = a + b;
        a = b;
        b = c;
    }
    return b;
}
```

### Catalan Numbers
```
C(n) = (2n)! / ((n+1)! * n!)
C(0)=1, C(1)=1, C(2)=2, C(3)=5, C(4)=14, C(5)=42
```
**Applications:** Number of BSTs with n nodes, valid parentheses, paths in grid

---

## 8. Interview Problems

### Problem 1: Happy Number (LC 202)
```java
public boolean isHappy(int n) {
    Set<Integer> seen = new HashSet<>();
    while (n != 1 && !seen.contains(n)) {
        seen.add(n);
        int sum = 0;
        while (n > 0) {
            int d = n % 10;
            sum += d * d;
            n /= 10;
        }
        n = sum;
    }
    return n == 1;
}
```

### Problem 2: Count Primes (LC 204)
```java
public int countPrimes(int n) {
    if (n < 3) return 0;
    boolean[] notPrime = new boolean[n];
    int count = 0;
    for (int i = 2; i < n; i++) {
        if (!notPrime[i]) {
            count++;
            if ((long)i * i < n) {
                for (int j = i * i; j < n; j += i) {
                    notPrime[j] = true;
                }
            }
        }
    }
    return count;
}
```

### Problem 3: Pow(x, n) (LC 50)
```java
public double myPow(double x, int n) {
    long N = n;
    if (N < 0) { x = 1 / x; N = -N; }
    double result = 1;
    while (N > 0) {
        if ((N & 1) == 1) result *= x;
        x *= x;
        N >>= 1;
    }
    return result;
}
```

### Problem 4: Excel Sheet Column Number (LC 171)
```java
public int titleToNumber(String s) {
    int result = 0;
    for (char c : s.toCharArray()) {
        result = result * 26 + (c - 'A' + 1);
    }
    return result;
}
```

### Problem 5: Roman to Integer (LC 13)
```java
public int romanToInt(String s) {
    Map<Character, Integer> map = Map.of(
        'I', 1, 'V', 5, 'X', 10, 'L', 50,
        'C', 100, 'D', 500, 'M', 1000
    );
    int result = 0;
    for (int i = 0; i < s.length(); i++) {
        if (i + 1 < s.length() && map.get(s.charAt(i)) < map.get(s.charAt(i+1))) {
            result -= map.get(s.charAt(i));
        } else {
            result += map.get(s.charAt(i));
        }
    }
    return result;
}
```

---

## Must-Practice Problems ✅

| # | Problem | Difficulty | Key Concept |
|---|---------|-----------|-------------|
| 1 | Count Primes (204) | Medium | Sieve |
| 2 | Pow(x, n) (50) | Medium | Fast power |
| 3 | Happy Number (202) | Easy | Cycle detection |
| 4 | Excel Column Number (171) | Easy | Base conversion |
| 5 | Roman to Integer (13) | Easy | Map / Greedy |
| 6 | Integer to Roman (12) | Medium | Greedy |
| 7 | Sqrt(x) (69) | Easy | Binary search |
| 8 | Trailing Zeroes (172) | Medium | Factor counting |
| 9 | Ugly Number II (264) | Medium | DP / Heap |
| 10 | Perfect Squares (279) | Medium | DP / BFS |
| 11 | Super Pow (372) | Medium | Modular exponentiation |
| 12 | Nth Digit (400) | Medium | Math pattern |
| 13 | Valid Perfect Square (367) | Easy | Binary search |
| 14 | Unique Paths (62) | Medium | nCr / DP |

---

[⬅ Back to Main](../README.md) | [Next: STL/Collections Cheat Sheet ➡](../20-STL-Collections-CheatSheet/README.md)
