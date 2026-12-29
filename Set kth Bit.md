## 01. Set kth Bit

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/set-kth-bit3724/1)

### Problem Description

**Task:** Given a number n and a value k. From the right, set the kth bit in the binary representation of n. The position of the Least Significant Bit(or last bit) is 0, the second last bit is 1 and so on. Examples:Input: n = 10, k = 2

#### Examples

##### Example 1

- **Output:**
```text
14
```
- **Explanation:** Binary representation of the given number 10 is: 1 0 1 0, number of bits in the binary representation is 4. Thus 2nd bit from right is 0. The number after changing this bit to 1 is: 14(1 1 1 0).

##### Example 2

- **Input:**
```text
n = 15, k = 3
```
- **Output:**
```text
15
```
- **Explanation:** The binary representation of the given number 15 is: 1 1 1 1, number of bits in the binary representation is 4. Thus 3rd bit from the right is 1. The number after changing this bit to 1 is 15(1 1 1 1).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 15:14:18
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
  static int setKthBit(int n, int k) {
    // code here
    int add = 1 << k;
    if ((n >> k) % 2 == 0) {
      return (n + add);
    } else {
      return (n);
    }
  }
}
```

*Generated on: 29/12/2026, 15:16:18*