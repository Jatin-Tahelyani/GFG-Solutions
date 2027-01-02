## 01. Nth Fibonacci Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-fibonacci-number1335/1)

### Problem Description

**Task:** Find the n-th Fibonacci number for a given non-negative integer n. The Fibonacci sequence is defined as:F(0) = 0F(1) = 1F(n) = F(n - 1) + F(n - 2) for n ≥ 2Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** The 0th Fibonacci number is 0.

##### Example 2

- **Input:**
```text
n = 1
```
- **Output:**
```text
1
```
- **Explanation:** The 1st Fibonacci number is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(log n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-02 15:42:59
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    // Using Dynamic Programming
    static int[] dp;
    static int fibo(int n){
        if(n<=1) return n;
        if(dp[n] != 0) return dp[n];
        int ans = fibo(n-1) + fibo(n-2);
        dp[n] = ans;
        return ans;
    }
    static int nthFibonacci(int n) {
        dp = new int[n+1]; // Idx 0 to n
        return fibo(n);
    }
}
```

*Generated on: 02/01/2027, 15:45:14*
