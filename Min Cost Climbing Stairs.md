## 01. Min Cost Climbing Stairs

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/min-cost-climbing-stairs/1)

### Problem Description

**Task:** Given an array of integers cost[] where cost[i] is the cost of the i^th step on a staircase. Once the cost is paid, you can either climb one or two steps. Return the minimum cost to reach the top of the floor.Assume 0-based Indexing. You can either start from the step with index 0, or the step with index 1.

#### Examples

##### Example 1

- **Input:**
```text
cost[] = [10, 15, 20]
```
- **Output:**
```text
15
```
- **Explanation:** Cheapest option is to start at cost[1], pay that cost, and go to the top.

##### Example 2

- **Input:**
```text
cost[] = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]
```
- **Output:**
```text
6
```
- **Explanation:** Cheapest option is to start on cost[0], and only step on 1s, skipping cost[3].

#### Constraints

- **1.** `2 ≤ cost.size() ≤ 10⁵⁰ ≤ cost[i] ≤ 999`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-02 17:21:33
- **Status:** Correct
- **Marks:** 4

```java
// Back-end complete function Template for Java

class Solution {
    static int[] dp;
  static int minCostClimbingStairs(int[] arr) {
      dp = new int[arr.length];
    return Math.min(climb(0, arr), climb(1, arr));
  }
  static int climb(int i, int[] arr) {
    if (i >= arr.length)
      return 0;
    if(dp[i] != 0) return dp[i];
    int one = arr[i] + climb(i + 1, arr);
    int two = arr[i] + climb(i + 2, arr);
    int ans = Math.min(one, two);
    dp[i] = ans;
    return ans;
  }
};
```

*Generated on: 02/01/2027, 17:23:36*