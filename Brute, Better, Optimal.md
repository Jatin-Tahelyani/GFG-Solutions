## 01. Brute, Better, Optimal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/power-of-four/1)

### Problem Description

**Task:** Given a number n, check if n is power of 4 or not.Examples:Input: n = 64

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** 75 is not a power of 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 15:21:08
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    boolean isPowerOfTwo(int n) {
        // code here
        return (n&(n-1)) == 0;
    }
    boolean isSquare(int n) {
        int root = (int)Math.sqrt(n);
        return root*root == n;
    }
    boolean isPowerOfFour(int n) {
        return isPowerOfTwo(n) & isSquare(n);
    }
}
```

*Generated on: 01/01/2027, 15:26:50*