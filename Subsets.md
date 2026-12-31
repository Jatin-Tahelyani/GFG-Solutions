## 01. Subsets

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/subsets-1613027340/1)

### Problem Description

**Task:** Given an array arr[] of distinct positive integers, your task is to find all its subsets.

> **Note:** You can return the subsets in any order, the driver code will print them in sorted order.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 3]
```
- **Output:**
```text
[[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
```
- **Explanation:** The subsets of [1, 2, 3] in lexicographical order are: [], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]

##### Example 2

- **Input:**
```text
arr[] = [2, 4]
```
- **Output:**
```text
[[], [2], [2, 4], [4]] The subsets of [2, 4] in lexicographical order are: [], [2], [2, 4], [4]
```

#### Constraints

- **1.** `1 ≤ arr.size() ≤ 10 1 ≤ arr[i] ≤ 10³`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(2^n * n^2)
- **Expected Auxiliary Space Complexity:** O(n * 2^n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 14:44:52
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<ArrayList<Integer>> subsets(int arr[]) {
        // code here
        int n = arr.length;
        int m = 1<<n; // 2 power n
        ArrayList<ArrayList<Integer>> ans = new ArrayList<>();
        for(int i = 0;i<m;i++){
            ArrayList<Integer> a = new ArrayList<>();
            for(int j = 0;j<n;j++){
                if((i>>j)%2 == 1) a.add(arr[j]);
            }
            ans.add(a);
        }
        return ans;
    }
}
```

*Generated on: 31/12/2026, 14:46:47*
