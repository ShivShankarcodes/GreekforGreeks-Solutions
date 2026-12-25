## 01. Rat in Maze

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1)

### Problem Description

**Task:** Given a square binary matrix maze[][] containing values 0 and 1, find all possible paths for a rat to travel from the top-left cell to the bottom-right cell. The rat can move in four directions: up(U), down(D), left(L), and right(R).1 represents an open cell through which the rat can move.0 represents a blocked cell that cannot be traversed.The rat can move only through open cells and cannot visit the same cell more than once in a path. Return all valid paths as strings consisting of 'U', 'D', 'L', and 'R', representing the sequence of moves taken by the rat.Note: Return the paths in lexicographically increasing order. If no valid path exists, return an empty list.Examples:Input: maze[][] = [[1, 0, 0, 0], [1, 1, 0, 1], [1, 1, 0, 0], [0, 1, 1, 1]]

#### Examples

##### Example 1

- **Output:**
```text
[]
```
- **Explanation:** No path exists as the destination cell (1, 1) is blocked.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(4 ^ (n * n))
- **Expected Auxiliary Space Complexity:** O(n * n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 14:04:44
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    void paths(int row,int col,int& m,int& n,string s,vector<string>& arr,vector<vector<int>>& maze){
        if(row >= m || col >= n || row < 0 || col < 0 || maze[row][col] == 0) return;
        
        if(row == m-1 && col == n-1){
            arr.push_back(s);
            return;
        }
        
        maze[row][col] = 0;
        paths(row+1,col,m,n,s+"D",arr,maze);
        paths(row,col-1,m,n,s+"L",arr,maze);
        paths(row,col+1,m,n,s+"R",arr,maze);
        paths(row-1,col,m,n,s+"U",arr,maze);
        maze[row][col] = 1;
    }
    
    vector<string> ratInMaze(vector<vector<int>>& maze) {
        int m = maze.size();
        int n = maze[0].size();
        vector<string> arr;
        paths(0,0,m,n,"",arr,maze);
        return arr;
    }
};
```

*Generated on: 25/12/2026, 2:06:10 pm*