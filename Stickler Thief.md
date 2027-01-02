## 01. Stickler Thief

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/stickler-theif-1587115621/1)

### Problem Description

**Task:** Stickler the thief wants to loot money from the houses arranged in a line. He cannot loot two consecutive houses and aims to maximize his total loot. Given an array, arr[] where arr[i] represents the amount of money in the i-th house. Find the maximum amount he can loot.Examples:Input: arr[] = [6, 7, 1, 3, 8, 2, 4]

#### Examples

##### Example 1

- **Output:**
```text
16
```
- **Explanation:** Maximum amount he can get by looting 1st and 4th house, which is 5 + 11 = 16.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-02 16:44:00
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static int[] dp;
    public int findMaxSum(int arr[]) {
        // code here
        dp = new int[arr.length+1];
        return loot(0, arr);
    }
    public int loot(int i, int[] arr){
        if(i>=arr.length) return 0;
        if(dp[i] != 0) return dp[i];
        int pick = arr[i] + loot(i+2, arr);
        int skip = loot(i+1, arr);
        int ans = Math.max(pick,skip);
        dp[i] = ans;
        return ans;
    }
}
```

*Generated on: 02/01/2027, 16:46:09*