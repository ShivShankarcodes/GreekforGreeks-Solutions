## 01. Generate Permutations of an array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/generate-permutations-of-an-array/1)

### Problem Description

**Task:** Given an array arr[] of unique elements. Generate all possible permutations of the elements in the array.Note: You can return the permutations in any order, the driver code will print them in sorted order.Examples:Input: arr[] = [1, 2, 3]

#### Examples

##### Example 1

- **Output:**
```text
[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```
- **Explanation:** There are 6 possible permutations (3! = 6) of the array.

##### Example 2

- **Input:**
```text
arr[] = [1, 3]
```
- **Output:**
```text
[[1, 3], [3, 1]]Explanation: There are 2 possible permutations (2! = 2) of the array.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n! * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 00:02:53
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    void permutations(int idx,vector<int>& arr,vector<vector<int>>& ans){
      int n = arr.size();
      if(idx == n){
          ans.push_back(arr);
          return;
      }
      for(int i=idx;i<n;i++){
          swap(arr[i],arr[idx]);
          permutations(idx+1,arr,ans);
          swap(arr[i],arr[idx]);
      }
    }
    vector<vector<int>> permuteDist(vector<int>& arr) {
        vector<vector<int>> ans;
        permutations(0,arr,ans);
        return ans;
    }   
};
```

*Generated on: 26/12/2026, 12:03:19 am*