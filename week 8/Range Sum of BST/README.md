 LeetCode 938 - Range Sum of BST

 Problem
Given a Binary Search Tree and two integers low and high, find the sum of all node values within the inclusive range [low, high].

 Approach
I used recursion to traverse the Binary Search Tree.

- If the current node is null, return 0.
- If the node value is within the range, add it to the sum.
- If the node value is greater than low, search the left subtree.
- If the node value is smaller than high, search the right subtree.
- Return the total sum.

 Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(h)

Where n is the number of nodes and h is the height of the tree.

 Language
Java
