## Iterative In-Order Traversal of Binary Tree

```
from collections import deque

def inorder_iterative(root):
  result = ""
  stk = deque()
  if root is None:
    return None
  
  # While root is valid or stack is populated
  while (len(stk) > 0 or root is not None):

    # If we are at valid root, go to leftmost child
    if root is not None:
      stk.append(root)
      root = root.left
      continue

    # We are at "None" Node
    # Add top of stack to result
    # Go to top of stack's right child
    # Cotinue to that root's left most child
    result += str(stk[-1].data) + " "
    root = stk[-1].right
    stk.pop()

  
  return result
```

## In-order Successor of Binary Search Tree



## Is Binary Tree Valid

For this one, we perform in order traversal recursively. Once we get to the first (left most) node, we start keeping track of the previous node. If the current node is <= the previous node, then invalid and return False.

```
prev = -1

def is_bst(root):
  # assuming all tree values are positive.
  prev = -1
  return is_bst_rec(root)

def is_bst_rec(root):
  global prev

  if root == None:
    return True

  if is_bst_rec(root.left) == False:
    return False

  if prev > root.data and prev!=-1:
    return False
  
  prev = root.data

  if is_bst_rec(root.right) == False:
    return False

  return True
```