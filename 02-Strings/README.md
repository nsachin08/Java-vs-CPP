# 🔤 Strings — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a String?

A **string** is a sequence of characters. In Java, strings are **immutable objects**. In C++, `std::string` is a **mutable** class, and C-style strings (`char[]`) are null-terminated character arrays.

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Type | `String` (immutable) | `std::string` (mutable) / `char[]` |
| Mutable version | `StringBuilder` / `StringBuffer` | `std::string` is already mutable |
| Concatenation | `+` or `StringBuilder.append()` | `+` or `.append()` |
| Comparison | `.equals()` (NOT `==`) | `==` works on `std::string` |
| Length | `.length()` | `.length()` or `.size()` |
| Null terminator | No | `char[]` has `\0`; `std::string` handles it |
| Char access | `.charAt(i)` | `s[i]` or `.at(i)` |

---

## 📝 Declaration & Initialization

### Java
```java
String s1 = "Hello";                       // String literal (goes to pool)
String s2 = new String("Hello");           // New object on heap
String s3 = "";                            // Empty string
char[] chars = {'H', 'e', 'l', 'l', 'o'};
String s4 = new String(chars);             // From char array

// Mutable strings
StringBuilder sb = new StringBuilder("Hello");
StringBuffer sbuf = new StringBuffer("Hello"); // thread-safe
```

### C++
```cpp
#include <string>

std::string s1 = "Hello";                  // std::string
std::string s2("Hello");                   // constructor
std::string s3;                            // empty string ""
std::string s4(5, 'a');                    // "aaaaa"

// C-style string
char cstr[] = "Hello";                     // char array with '\0'
const char* cstr2 = "Hello";              // pointer to string literal
```

---

## 🔧 Common Operations

### Length
```java
// Java
s.length();                // 5
```
```cpp
// C++
s.length();                // or s.size()  → 5
strlen(cstr);              // C-style string length
```

### Accessing Characters
```java
// Java
char c = s.charAt(0);                     // 'H'
char[] arr = s.toCharArray();             // convert to char array
```
```cpp
// C++
char c = s[0];                            // 'H'
char c2 = s.at(0);                        // bounds-checked, throws out_of_range
```

### Substring
```java
// Java
String sub = s.substring(1, 4);           // "ell" (start inclusive, end exclusive)
String sub2 = s.substring(2);             // "llo" (from index 2 to end)
```
```cpp
// C++
std::string sub = s.substr(1, 3);         // "ell" (start, LENGTH)
std::string sub2 = s.substr(2);           // "llo" (from index 2 to end)
```
> ⚠️ **Key Difference**: Java `substring(start, end)` vs C++ `substr(start, length)`

### Concatenation
```java
// Java
String result = s1 + " " + s2;            // creates new String each time
// Efficient way:
StringBuilder sb = new StringBuilder();
sb.append(s1).append(" ").append(s2);
String result2 = sb.toString();
```
```cpp
// C++
std::string result = s1 + " " + s2;       // std::string is mutable, OK
s1.append(" World");                       // in-place append
s1 += " World";                            // same
```

### Comparison
```java
// Java
s1.equals(s2);                             // content comparison ✅
s1 == s2;                                  // reference comparison ❌ (DON'T use for content!)
s1.equalsIgnoreCase(s2);                   // case-insensitive
s1.compareTo(s2);                          // lexicographic: <0, 0, >0
```
```cpp
// C++
s1 == s2;                                  // content comparison ✅ (works!)
s1.compare(s2);                            // returns 0 if equal, <0 or >0
// Case-insensitive: no built-in, use transform + compare
```

### Searching
```java
// Java
s.indexOf("ell");                          // 1 (first occurrence)
s.lastIndexOf("l");                        // 3
s.contains("ell");                         // true
s.startsWith("He");                        // true
s.endsWith("lo");                          // true
```
```cpp
// C++
s.find("ell");                             // 1 (returns std::string::npos if not found)
s.rfind("l");                              // 3
s.find("xyz") != std::string::npos;        // "contains" check
s.find("He") == 0;                         // "startsWith"
// C++20: s.starts_with("He");  s.ends_with("lo");
```

### Modifying
```java
// Java — Strings are IMMUTABLE, so all return NEW strings
String upper = s.toUpperCase();
String lower = s.toLowerCase();
String trimmed = s.trim();                 // remove leading/trailing whitespace
String replaced = s.replace("l", "L");     // "HeLLo"
String[] parts = s.split(",");             // split by delimiter

// StringBuilder (mutable)
sb.insert(1, "X");
sb.delete(1, 3);
sb.reverse();
sb.setCharAt(0, 'h');
```
```cpp
// C++
// std::string IS mutable
std::transform(s.begin(), s.end(), s.begin(), ::toupper);  // in-place uppercase
std::transform(s.begin(), s.end(), s.begin(), ::tolower);  // in-place lowercase

// Replace
s.replace(s.find("ell"), 3, "ELL");        // "HELL o"

// Insert / Erase
s.insert(1, "X");
s.erase(1, 3);                             // erase 3 chars starting at index 1

// Reverse
std::reverse(s.begin(), s.end());

// Split (no built-in, use stringstream)
#include <sstream>
std::stringstream ss(s);
std::string token;
while (std::getline(ss, token, ',')) {
    // each token
}
```

### Converting
```java
// Java
// String ↔ Number
int num = Integer.parseInt("123");
String str = String.valueOf(123);          // or Integer.toString(123)

// String ↔ Char Array
char[] arr = s.toCharArray();
String s = new String(arr);
```
```cpp
// C++
// String ↔ Number
int num = std::stoi("123");                // stol, stoll, stof, stod
std::string str = std::to_string(123);

// String ↔ Char Array
const char* cstr = s.c_str();             // get C-string
std::string s(cstr);                       // from C-string
```

---

## 📊 Time Complexity

| Operation | Java `String` | Java `StringBuilder` | C++ `std::string` |
|-----------|--------------|---------------------|-------------------|
| charAt / `[]` | O(1) | O(1) | O(1) |
| Concatenation (`+`) | O(n) | O(1) amortized | O(n) for `+`, O(1) amortized for `+=` |
| substring/substr | O(n) | — | O(n) |
| find/indexOf | O(n*m) | — | O(n*m) |
| length/size | O(1) | O(1) | O(1) |
| compare/equals | O(n) | — | O(n) |

---

## 🔥 Common Interview Patterns

### 1. Reverse a String
```java
// Java
String reversed = new StringBuilder(s).reverse().toString();
```
```cpp
// C++
std::reverse(s.begin(), s.end()); // in-place
// Or: std::string rev(s.rbegin(), s.rend());
```

### 2. Check Palindrome
```java
// Java
public boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        if (s.charAt(l++) != s.charAt(r--)) return false;
    }
    return true;
}
```
```cpp
// C++
bool isPalindrome(const string& s) {
    int l = 0, r = s.size() - 1;
    while (l < r) {
        if (s[l++] != s[r--]) return false;
    }
    return true;
}
```

### 3. Anagram Check
```java
// Java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] count = new int[26];
    for (char c : s.toCharArray()) count[c - 'a']++;
    for (char c : t.toCharArray()) count[c - 'a']--;
    for (int c : count) if (c != 0) return false;
    return true;
}
```
```cpp
// C++
bool isAnagram(string s, string t) {
    if (s.size() != t.size()) return false;
    int count[26] = {0};
    for (char c : s) count[c - 'a']++;
    for (char c : t) count[c - 'a']--;
    for (int i = 0; i < 26; i++) if (count[i] != 0) return false;
    return true;
}
```

### 4. Longest Substring Without Repeating Characters
```java
// Java
public int lengthOfLongestSubstring(String s) {
    Set<Character> set = new HashSet<>();
    int l = 0, maxLen = 0;
    for (int r = 0; r < s.length(); r++) {
        while (set.contains(s.charAt(r)))
            set.remove(s.charAt(l++));
        set.add(s.charAt(r));
        maxLen = Math.max(maxLen, r - l + 1);
    }
    return maxLen;
}
```
```cpp
// C++
int lengthOfLongestSubstring(string s) {
    unordered_set<char> st;
    int l = 0, maxLen = 0;
    for (int r = 0; r < s.size(); r++) {
        while (st.count(s[r]))
            st.erase(s[l++]);
        st.insert(s[r]);
        maxLen = max(maxLen, r - l + 1);
    }
    return maxLen;
}
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Java**: NEVER use `==` to compare strings! Use `.equals()`. |
| 2 | **Java**: String `+` in a loop creates O(n²) strings. Use `StringBuilder`. |
| 3 | **C++**: `==` works correctly for `std::string` comparison. |
| 4 | **C++**: `substr(start, length)` not `substr(start, end)`. |
| 5 | **Java**: `substring()` is O(n) — it copies characters (since Java 7u6). |
| 6 | **C++**: `s.find()` returns `std::string::npos` (not -1) when not found. |
| 7 | **Both**: For frequency counting, use `int[26]` for lowercase English letters. |

---

## 🎯 Must-Practice Interview Questions

1. Reverse String
2. Valid Palindrome
3. Valid Anagram
4. Longest Substring Without Repeating Characters
5. Longest Palindromic Substring
6. String to Integer (atoi)
7. Group Anagrams
8. Longest Common Prefix
9. Minimum Window Substring
10. Rabin-Karp / KMP String Matching

---

[← Prev: Arrays](../01-Arrays/README.md) | [Back to Main](../README.md) | [Next: Linked Lists →](../03-Linked-Lists/README.md)
