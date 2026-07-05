# Monotonically Decreasing Singly-Linked List Filter

## 📝 Problem Description
This repository contains an optimized Python solution for filtering a singly-linked list. The algorithm removes every node that has a node with a strictly greater value anywhere to its right side. The final output keeps only the nodes that maintain a logically valid order based on future maximum values.

## 🚀 Algorithm Approach (Reverse Scan Method)
Instead of using a naive nested loop which would result in an inefficient $O(N^2)$ time complexity, this solution implements an elegant reverse-scanning technique:
1. **Array Conversion:** Convert the linked list into a standard Python list for flexible indexing.
2. **Reversal & Maximum Tracking:** Reverse the list and iterate through the values while tracking the `max_val` seen so far.
3. **Filtering:** A node is preserved if and only if its value is greater than or equal to the maximum value found to its right ($val \ge max\_val$).
4. **Reconstruction:** Re-reverse the filtered elements and reconstruct the final `ListNode` structure using a dummy head pointer.

## 📈 Complexity Analysis
* **Time Complexity:** $O(N)$ — The list is traversed a linear number of times, making it highly efficient for larger linked lists.
* **Space Complexity:** $O(N)$ — Utilizes extra memory space to store the array elements for the filtering process.

## 🛠️ How to Integrate
Simply include the `Solution` class into your Python environment and pass the head of a `ListNode` structure to the `removeNodes` method.
