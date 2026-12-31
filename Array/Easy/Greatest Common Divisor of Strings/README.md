# Greatest Common Divisor of Strings

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | java |
| **Solved On** | December 31, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/greatest-common-divisor-of-strings/) |
| **Runtime** | 1 ms |
| **Memory** | 43.3 MB |

## Problem Description

<p>For two strings <code>s</code> and <code>t</code>, we say "<code>t</code> divides <code>s</code>" if and only if <code>s = t + t + t + ... + t + t</code> (i.e., <code>t</code> is concatenated with itself one or more times).</p>

<p>Given two strings <code>str1</code> and <code>str2</code>, return <em>the largest string </em><code>x</code><em> such that </em><code>x</code><em> divides both </em><code>str1</code><em> and </em><code>str2</code>.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">Java</button></span></span><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">str1 = "ABCABC", str2 = "ABC"</span></p>

<p><strong>Output:</strong> <span class="example-io">"ABC"</span></p>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">str1 = "ABABAB", str2 = "ABAB"</span></p>

<p><strong>Output:</strong> <span class="example-io">"AB"</span></p>
</div>

<p><strong class="example">Example 3:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">str1 = "LEET", str2 = "CODE"</span></p>

<p><strong>Output:</strong> <span class="example-io">""</span></p>
</div>

<p><strong class="example">Example 4:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">str1 = "AAAAAB", str2 = "AAA"</span></p>

<p><strong>Output:</strong> <span class="example-io">""</span>​​​​​​​</p>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= str1.length, str2.length &lt;= 1000</code></li>
	<li><code>str1</code> and <code>str2</code> consist of English uppercase letters.</li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: 🚀Super Easy Solution🚀||🔥Fully Explained🔥|| C++ || Python3 || Java
**Author**: [@Naman_Ag](https://leetcode.com/Naman_Ag/)
**Upvotes**: 1041 👍
**Link**: [View Original Post](https://leetcode.com/problems/greatest-common-divisor-of-strings/solutions/3124997/)

---

# Consider\uD83D\uDC4D
```
                    Please Upvote If You Find It Helpful
```
# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
    First we check if str1 + str2 == str2 + str1
    If it is equal than if find the longest common substring.
    Otherwise we return "".
# Approach
<!-- Describe your approach to solving the problem. -->
    Suppose str1 = "ABCABC" and str2 = "ABC"
    str1 + str2 = ABCABCABC
    str2 + str1 = ABCABCABC
    str1 + str2 == str2 + str1
    return str.substr(0, gcd(size(str1), gcd(size(str2))))
    where gcd(3, 6) = 3
    So, answer is "ABC"

    Also str1 = "LEET", str2 = "CODE"
    str1 + str2 = "LEETCODE"
    str2 + str1 = "CODELEET"
    So, return ""
# Complexity
- Time complexity: O(n)
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: O(n)
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```C++ []
class Solution {
public:
    string gcdOfStrings(string str1, string str2) {
        // Check if concatenated strings are equal or not, if not return ""
        if(str1 + str2 != str2 + str1)
            return "";
        // If strings are equal than return the substring from 0 to gcd of size(str1), size(str2)
        return str1.substr(0, gcd(str1.size(), str2.size()));
    }
};
```
```python []
class Solution:
    def gcdOfStrings(self, str1: str, str2: str) -> str:
        # Check if concatenated strings are equal or not, if not return ""
        if str1 + str2 != str2 + str1:
            return ""
        # If strings are equal than return the substring from 0 to gcd of size(str1), size(str2)
        from math import gcd
        return str1[:gcd(len(str1), len(str2))]

```
```Java []
class Solution {
    public String gcdOfStrings(String str1, String str2) {
        // Check if concatenated strings are equal or not, if not return ""
        if (!(str1 + str2).equals(str2 + str1))
            return "";
        // If strings are equal than return the substring from 0 to gcd of size(str1), size(str2)
        int gcd = gcd(str1.length(), str2.length());
        return str1.substring(0, gcd);
    }

    private int gcd(int a, int b) {
        return b == 0 ? a : gcd(b, a % b);
    }
}

```
```
                            Give a \uD83D\uDC4D. It motivates me alot
```
Let\'s Connect On [Linkedin](https://www.linkedin.com/in/naman-agarwal-0551aa1aa/)

</details>
