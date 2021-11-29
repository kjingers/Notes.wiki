# Linked Lists

```
class Node:
    def __init__(self, data):
        self.data = data
        self.next_element = None
```

## Challenge #1 - Insertion at Tail

Easy, but got on first try :). Traverse through the list and add to the last element. This works in O(n) time. 

## Challenge #2 - Search in a Singly Linked List

Must search through the linked list one element at a time. So O(n) time. Recursive is trivial.

Both have O(n) time complexity. Iterative has O(1) space complexity. Recursive has O(n) space complexity.

Recursive:
```
def search(node, value):

    # Base case
    if(not node):
        return False  # value not found

    # check if the node's data matches our value
    if(node.data is value):
        return True  # value found

    # Recursive call to next node in the list
    return search(node.next_element, value)
```

## Challenge #5 - Reverse a Linked List

Pretty Straightforward. Just traverse through  the list and keep track of prev, curr, and next. Make sure to set `lst.head_node` at the end

## Challenge #7 - Find middle node

Most efficient is using fast and slow pointers. The fast moves two steps, slow moves one. When fast reaches end, the slow pointer will be at the middle.

## Intersection

If one list is longer, calculate the difference. Then move forward "difference" positions forward in the longer list. Then, compare each element one by one in each list to see if equal

## Happy Number

Don't have to use linked Lists. But use the cycle checking by having a fast and slow pointer. All unhappy numbers eventually get stuck in the same cycle.

