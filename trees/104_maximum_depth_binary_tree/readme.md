# 104. Maximum Depth of Binary Tree

## Problem
Given the root of a binary tree, find its maximum depth.

The maximum depth is the number of nodes along the longest path from the root to a leaf.

## Approach: Recursive DFS

1. If the current node is null, return 0.
2. Find the maximum depth of the left subtree.
3. Find the maximum depth of the right subtree.
4. Return 1 plus the larger depth.

## Key Concept
The depth of a tree is determined by its deepest subtree.

Formula:
Depth = 1 + max(left depth, right depth)

## Complexity
Time Complexity: O(n)
Space Complexity: O(h) recursion stack

n = number of nodes
h = height of tree

## Topic
Trees, DFS, Recursion, Tree Height