## 01. N-Queen Problem | Backtracking (Brute Force and Optimized Approach)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/n-queen-problem0315/1)

### Problem Description

**Task:** The N-Queens puzzle is the problem of placing n queens on an n × n chessboard so that no two queens attack each other. Two queens attack each other if they are in the same row, the same column or the same diagonal.Given an integer n, find all distinct solutions to the puzzle. Each solution is an array of size n, where the i-th element (1-based) is the column of the queen in the i-th row.Note: You may return the solutions in any order.Examples:Input: n = 1

#### Examples

##### Example 1

- **Output:**
```text
[]
```
- **Explanation:** There are no possible solutions for n = 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n!)
- **Expected Auxiliary Space Complexity:** O(n^2)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 22:25:00
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    bool canPlace(int row,int col, vector<int>& board){
        for(int i=0;i<row;i++){
            if(board[i] == col || abs(board[i] - col) == abs(i - row))
                return false;
        }
        return true;
    }
    
    void queens(int row ,vector<int>& board, vector<vector<int>>& ans){
        int n = board.size();

        if(row == n){
            ans.push_back(board);
            return;
        }

        for(int col=1;col<=n;col++){
            if (canPlace(row,col,board)){
                board[row] = col;
                queens(row+1,board,ans);
                board[row] = 0; // backtracking
            }
        }
    }
    
    vector<vector<int>> nQueen(int n) {
        vector<int> board(n);
        vector<vector<int>> ans;
        queens(0,board,ans);
        return ans;
    }
};
```

*Generated on: 25/12/2026, 10:25:36 pm*