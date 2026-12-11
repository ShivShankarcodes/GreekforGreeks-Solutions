## 01. Top View of Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/top-view-of-binary-tree/1)

### Problem Description

**Task:** Given a binary tree, task is to return its top view. The top view of a binary tree is the set of nodes visible when the tree is viewed from the top.Return the nodes from the leftmost node to the rightmost node.If multiple nodes overlap at the same horizontal position, only the topmost (closest to the root) node is included in the view. Examples:Input: root = [1, 2, 3]Output: [2, 1, 3]Explanation: The Green colored nodes represents the top view in the below Binary tree. Input: root = [10, 20, 30, 40, 60, 90, 100]Output: [40, 20, 10, 30, 100]Explanation: The Green colored nodes represents the top view in the below Binary tree.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 22:12:08
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> topView(Node *root) {
        queue<pair<Node*,int>> q;
        unordered_map<int,int> map;
        
        if(root) q.push({root,0});
        
        int leftMost = INT_MAX , rightMost = INT_MIN;
        
        while(q.size() > 0){
            pair<Node*,int> front = q.front();
            q.pop();
            
            Node* node = front.first;
            int vLevel = front.second;
            
            leftMost = min(leftMost,vLevel);
            rightMost = max(rightMost,vLevel);
            
            if(map.find(front.second) == map.end()){
                map[vLevel] = node->data;
            }
            
            if(node->left) q.push({node->left,vLevel-1});
            if(node->right) q.push({node->right,vLevel+1});
        }
        
        vector<int> ans;
        for(int i=leftMost;i<=rightMost;i++){
            ans.push_back(map[i]);
        }
        
        return ans;
    }
};
```

*Generated on: 11/12/2026, 10:12:43 pm*