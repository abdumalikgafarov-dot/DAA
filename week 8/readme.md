 LeetCode 700 - Search in a Binary Search Tree

 Problem
Find a node with the given value in a Binary Search Tree and return the subtree rooted at that node.

If the value does not exist, return null.

 Approach
I used recursion to search in the BST.

- If the current node is null or its value equals the target, return it.
- If the target is smaller, search in the left subtree.
- If the target is greater, search in the right subtree.

 Complexity Analysis
- Time Complexity: O(h)
- Space Complexity: O(h)

Where h is the height of the tree.

 Language
Java
