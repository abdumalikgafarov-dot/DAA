 LeetCode 108 - Convert Sorted Array to Binary Search Tree

 Problem
Given a sorted array, convert it into a height-balanced Binary Search Tree.

Approach
I used recursion.

- Find the middle element of the array.
- Make it the root node.
- Recursively build the left subtree.
- Recursively build the right subtree.
- Return the root.

Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(log n)

Language
Java
