# DSA Practice in C++

This repository is a record of my practice with **10 Data Structures and Algorithms problems** from LeetCode and GeeksforGeeks. The focus is on learning common problem-solving patterns, understanding why an approach works, and analysing its efficiency.

**Language:** C++  
**Total problems:** 10  
**Topics:** Arrays, Two Pointers, Hashing, Binary Search, Linked Lists, and Stacks

---

## Problems

| No. | Problem | Platform | Main Topic |
|---:|---|---|---|
| 1 | [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array) | LeetCode | Two Pointers |
| 2 | [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number) | LeetCode | Floyd's Cycle Detection |
| 3 | [Two Sum](https://leetcode.com/problems/two-sum) | LeetCode | Hash Map |
| 4 | [Binary Search](https://leetcode.com/problems/binary-search) | LeetCode | Binary Search |
| 5 | [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list) | LeetCode | Fast and Slow Pointers |
| 6 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle) | LeetCode | Cycle Detection |
| 7 | [Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list) | LeetCode | Pointer Manipulation |
| 8 | [Min Stack](https://leetcode.com/problems/min-stack) | LeetCode | Stack |
| 9 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses) | LeetCode | Stack |
| 10 | [Next Larger Element](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1) | GeeksforGeeks | Monotonic Stack |

---

## Problem-Solving Notes

### 1. Remove Duplicates from Sorted Array
Use two pointers to keep a compact prefix of unique values in the original array. Because the array is sorted, duplicates are adjacent, so each value only needs to be compared with the last retained value.

- **Time:** `O(n)`
- **Auxiliary space:** `O(1)`

### 2. Find the Duplicate Number
Use Floyd's Tortoise and Hare algorithm. Interpret each value as the next index, find a meeting point inside the resulting cycle, then locate the cycle entrance. Under the problem's constraints, that entrance is the repeated number.

- **Time:** `O(n)`
- **Auxiliary space:** `O(1)`
- **Constraint to remember:** This technique depends on the array having `n + 1` values in the range `1` through `n`, with one repeated value.

### 3. Two Sum
Store previously visited values and their indices in an `unordered_map`. For each element, look for `target - nums[i]`. Search before inserting the current element so that one index cannot be used twice.

- **Time:** `O(n)` expected
- **Auxiliary space:** `O(n)`

### 4. Binary Search
Maintain a left and right boundary over the sorted array. Check the middle element and discard the half that cannot contain the target. Continue until the target is found or the search interval is empty.

- **Time:** `O(log n)`
- **Auxiliary space:** `O(1)` with an iterative solution
- **Constraint to remember:** Binary search requires sorted input.

### 5. Middle of the Linked List
Move a slow pointer one node at a time and a fast pointer two nodes at a time. When the fast pointer reaches the end, the slow pointer is at the middle. For an even-length list, this returns the second middle node.

- **Time:** `O(n)`
- **Auxiliary space:** `O(1)`

### 6. Linked List Cycle
Use slow and fast pointers. If they meet, the list contains a cycle. If the fast pointer or its next pointer becomes null, the list ends and no cycle exists.

- **Time:** `O(n)`
- **Auxiliary space:** `O(1)`
- **Important:** Compare node pointers, not node values.

### 7. Remove Duplicates from Sorted List
Traverse the sorted list and compare each node with its next node. If their values match, bypass the next node. Otherwise, advance the current pointer. Do not advance after a deletion because another duplicate may immediately follow.

- **Time:** `O(n)`
- **Auxiliary space:** `O(1)`

### 8. Min Stack
Use a main stack for values and a second stack to track minimum values. Update the minimum stack when a value is less than or equal to its current top. Keep the two stacks synchronised during pop operations.

- **Time:** `O(1)` per operation
- **Auxiliary space:** `O(n)` worst case
- **Important:** The less-than-or-equal comparison preserves duplicate minimum values.

### 9. Valid Parentheses
Push opening brackets onto a stack. For every closing bracket, check that the stack is not empty and that its top is the matching opening bracket. The string is valid only if the stack is empty after processing all characters.

- **Time:** `O(n)`
- **Auxiliary space:** `O(n)` worst case

### 10. Next Larger Element
Scan the array from right to left using a monotonic stack. Remove values less than or equal to the current element. The remaining stack top is the next strictly greater value; if the stack is empty, the answer is `-1`.

- **Time:** `O(n)` amortized
- **Auxiliary space:** `O(n)`

---

## Concepts Covered

| Concept | Problems |
|---|---|
| Two Pointers | Remove Duplicates from Sorted Array |
| Fast and Slow Pointers | Find the Duplicate Number, Middle of the Linked List, Linked List Cycle |
| Hashing | Two Sum |
| Binary Search | Binary Search |
| Linked List Pointer Updates | Remove Duplicates from Sorted List |
| Stack | Min Stack, Valid Parentheses |
| Monotonic Stack | Next Larger Element |

---

## Suggested Repository Layout

```text
DSA-Practice/
├── README.md
└── solutions/
    ├── 01-remove-duplicates-from-sorted-array.cpp
    ├── 02-find-the-duplicate-number.cpp
    ├── 03-two-sum.cpp
    ├── 04-binary-search.cpp
    ├── 05-middle-of-the-linked-list.cpp
    ├── 06-linked-list-cycle.cpp
    ├── 07-remove-duplicates-from-sorted-list.cpp
    ├── 08-min-stack.cpp
    ├── 09-valid-parentheses.cpp
    └── 10-next-larger-element.cpp
```

The `solutions` directory is where the individual C++ implementations can be added. Each file should contain a tested solution for its corresponding problem.

---

## How to Practise

1. Read the original problem and understand its constraints.
2. Try to solve it independently before checking notes or solutions.
3. Identify the key observation that makes the chosen algorithm work.
4. Test normal cases, edge cases, and boundary conditions.
5. State the time and auxiliary-space complexity.
6. Revisit the problem later and implement it again without copying.

---

## Conclusion

This set of ten problems gives practice with several core DSA techniques: two pointers, hashing, binary search, linked-list traversal, cycle detection, and stack-based processing. These patterns are useful because they can be applied to many problems beyond the exact examples listed here.

The main takeaway is to understand the reason behind each approach rather than memorising code. Sorted data makes certain pointer techniques and binary search possible; a hash map provides efficient expected-time lookups; fast and slow pointers help analyse linked structures; and stacks maintain the order needed for bracket matching, minimum tracking, and next-greater-element problems.

Correctness also depends on understanding the constraints. Floyd's duplicate-number method relies on a specific value range, binary search requires sorted input, and hash-map performance is expected rather than guaranteed in the worst case. Recognising these conditions is part of choosing the right algorithm.

My aim with this practice set is to improve at breaking a problem down, selecting a suitable data structure, explaining why the solution works, and writing the implementation independently. Being able to explain and reproduce a solution is more valuable than simply remembering that it was accepted.

---

## Revision Questions

1. Why does the two-pointer method work for removing duplicates from a sorted array?
2. Which constraints make Floyd's cycle-detection method valid for finding the duplicate number?
3. Why should Two Sum search for the complement before inserting the current value?
4. Why does binary search require sorted input?
5. Why does the fast-and-slow pointer method return the second middle node in an even-length list?
6. Why should cycle detection compare node pointers instead of node values?
7. Why should the current pointer remain in place after removing a duplicate linked-list node?
8. Why must Min Stack preserve repeated minimum values?
9. Why can a string with equal counts of opening and closing brackets still be invalid?
10. Why does the monotonic-stack approach for Next Larger Element run in `O(n)` amortized time?

---

## References

- [LeetCode](https://leetcode.com/)
- [GeeksforGeeks](https://www.geeksforgeeks.org/)

The linked problem pages are the authoritative sources for their statements, examples, and constraints. The notes in this README are concise study summaries written in my own words.
