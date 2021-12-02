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