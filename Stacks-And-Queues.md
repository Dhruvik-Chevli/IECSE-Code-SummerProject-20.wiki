# Stacks
![](https://camo.githubusercontent.com/ed8db1baa4b62e314c66cdbbdcd8debf75edbf1c/68747470733a2f2f7777772e7475746f7269616c73706f696e742e636f6d2f646174615f737472756374757265735f616c676f726974686d732f696d616765732f737461636b5f726570726573656e746174696f6e2e6a7067).  
**Stack** is a linear data structure that follows a particular order in which operations are performed: **LIFO** (Last in First Out) or **FILO** (First in Last Out). What this means is that the _element that is added first to the list will be deleted the last_. The main operations performed on a stack are:

* **Push**: Adds an item to the stack.
* **Pop**: Deletes an item from the stack.
![](https://camo.githubusercontent.com/74ef9854b9420b3ff784b277d377cfed0ee8cb2e/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f7468756d622f622f62342f4c69666f5f737461636b2e706e672f33353070782d4c69666f5f737461636b2e706e67)   
Fig: Push and Pop

Real-life example of stack includes a stack of plates where the bottommost plate (which was added to stack first) is used at the end.

## Implementation

Stack can be implemented in two different ways:

* Arrays
* Linked List
# Array

***

In this format, an array is used to maintain the order of stack. The main components of such a stack are:

* topmost position, **top**
* Length of the array, **MAX**
* array itself, **stack**   
**Push:**
Following is the algorithm to implement stack (initialize top as -1):
```
begin procedure push: stack, data

    if stack is full //if top equals to MAX - 1
       return null
    endif

    top ← top + 1
    stack[top] ← data

end procedure
```
**Pop:**
```
begin procedure pop: stack

   if stack is empty //if top equals to -1
      return null
   endif

   data ← stack[top]
   top ← top - 1
   return data

end procedure
```
**Example:**
![](https://camo.githubusercontent.com/6c4dc79f6d4839b9f1ea45013aa4f7e53f512831/68747470733a2f2f6c68362e676f6f676c6575736572636f6e74656e742e636f6d2f363245764a355f6965444e304448465931586a586d36393466534a3578713064344667777856523532397a7841634464386f50307142566d6a64374b61556e4b62464e32473573635044724430314536347a506f7950523979615275744c51467742626461786c7079687748546a53426a626a596f56462d44486b62696f5f59586a724e6c6573)  
The major problem of using an array is that the size of the array is fixed. Therefore, we can easily have stack overflow (i.e the stack is full, and no more elements can be pushed).

# Linked Lists
***
The logic remains the same, the only change is that the top technically is our head pointer now instead of it having a fixed indexed. Try implementing this yourself using what we learned about linked lists in the last task.

**Let's look at an example:**
![](https://camo.githubusercontent.com/5ec5a32c6d62a569fa14a6c2660097afc46f5cdb/687474703a2f2f736c696465706c617965722e636f6d2f31303339333833372f33352f696d616765732f31392f537461636b2b61732b4c696e6b65642b4c6973742b6578616d706c652e6a7067)    
The main advantage of using a linked list is that the stack can grow and shrink according to the needs at runtime i.e the stack built will be dynamic.

## Time Complexity Analysis:

***

If either of the above methods are used to implement the stack both insertion and deletion will take O(1) time. However linked list works faster when the stack size is relatively high (>1000).

Important Resourcses:    
       
https://www.geeksforgeeks.org/stack-data-structure/ (For Stacks)    
https://www.geeksforgeeks.org/data-structures/linked-list/ (For Linked Lists)  
https://www.tutorialspoint.com/data_structures_algorithms/linked_list_algorithms.htm (For Linked Lists) 
