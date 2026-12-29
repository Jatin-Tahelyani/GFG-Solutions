## 01. Set Rightmost Unset Bit

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/set-the-rightmost-unset-bit4436/1)

### Problem Description

**Task:** Given a non-negative number n . The problem is to set the rightmost unset bit in the binary representation of n.

#### Examples

##### Example 1

- **Input:**
```text
n = 6
```
- **Output:**
```text
7
```
- **Explanation:** The binary representation of 6 is 110. After setting right most bit it becomes 111 which is 7.

##### Example 2

- **Input:**
```text
n = 15
```
- **Output:**
```text
31
```
- **Explanation:** The binary representation of 15 is 01111. After setting right most bit it becomes 11111 which is 31.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 16:46:05
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int setBit(int n) {
        // code here
        if(n % 2 == 0) return n+1;
        // 1011 = 1111
        int temp = n, count = 1;
        while(temp % 2 != 0) {
            temp = temp>>1;
            count++;
        }
        int mask = 1<<(count-1);
        
        return n+mask;
    }
}
```

*Generated on: 29/12/2026, 16:47:59*