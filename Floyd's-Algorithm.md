## Floyd's Cycle-Finding Algorithm

Given a linked list, check if the linked list has loop(cycle) or not. Below diagram shows a linked list with a loop.

![](https://www.geeksforgeeks.org/wp-content/uploads/2009/04/Linked-List-Loop.gif)

The fastest method to do so is by using Floyd's algorithm:
- Traverse linked list using two pointers. 
- Move one pointer(slow_p) by one and another pointer(fast_p) by two. 
- If these pointers meet at the same node then there is a loop. If pointers do not meet then linked list doesn’t have a loop

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20190621160855/Detect-loop-in-a-linked-list.png)