## 01. Two Unique Among Pairs

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/finding-the-numbers0215/1)

### Problem Description

**Task:** Given an array arr[] containing 2*n + 2 positive numbers, out of which 2*n numbers exist in pairs whereas only two number occur exactly once and are distinct. Find the other two numbers. Return the answer in increasing order. Examples:Input: arr[] = [1, 2, 3, 2, 1, 4]

#### Examples

##### Example 1

- **Output:**
```text
[3, 4]
```
- **Explanation:** 3 and 4 occur exactly once.

##### Example 2

- **Input:**
```text
arr[] = [2, 1, 3, 2]
```
- **Output:**
```text
[1, 2]
```
- **Explanation:** 1 and 2 occur exactly once.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 17:57:52
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int[] singleNum(int[] arr) {
        // Code here
        int xor = 0;
        for(int ele : arr){
            xor ^= ele;
        }
        int mask = (xor&(xor-1))^xor;
        int b1 = 0, b2 = 0;
        for(int ele : arr){
            int a = ele&mask;
            if(a == 0) b1 ^= ele;
            else b2 ^= ele;
        }
        int[] ans = {b2, b1};
        Arrays.sort(ans);
        return ans;
    }
}
```

*Generated on: 01/01/2027, 17:59:53*