## Stack Implementation using Lists

Can be implemented with lists or linked lists.

Stack must contain the following function:
* `push(element)`
* `pop()`
* `peek()`
* `is_empty()`
* `size()`

All these functions are constant time - O(1)

## Queue Implementation using Doubly Linked List

Lists can be used to implement. However, dequeuing is O(n) time complexity, because the addresses of all other elements must be shifted.

Functions:

* `is_empty()`
* `front()`
* `rear()`
* `size()`
* `enqueue(element)`
* `dequeue()`

All above functions are constant time - O(1)

## Implement Queue using Stacks

Use two stacks - main and temp stack. Only need to use temp stack in either enqueue or dequeue function. If in enqueue, before adding to main stack, put everything in temp stack, then add the new element. Then move everything from temp stack back to main stack.

The main thing for queue, you want the oldest elements to be the most accessible. So, in this case, we want the oldest elements at the top of the stack (most accessible using stacks). 

Time complexity for enqueue would be O(n), but dequeue would be O(1)




