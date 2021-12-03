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

Run in O(log(n)) Time. When we find the node, if it has a right child, then the left most child of the right child is the successor. If not, then the minimum parent node is the successor (which we track as we go down from the root.
```
def find_min(root):
  if root is None:
    return None

  while root.left is not None:
    root = root.left

  return root

def inorder_successor_bst(root, d):
  if root is None:
    return None
    
  successor = None
  while root is not None:

    if d < root.data:
      successor = root
      root = root.left
    elif d > root.data:
      root = root.right
    else:
      if root.right is not None:
        successor = find_min(root.right)
      break

  return successor
```
## Level Order Traversal of Binary Tree

```
def level_order_traversal(root):
  result = ""
  if root is None:
    return

  queue = deque()
  queue.append(root)

  while queue:
    currentSize = len(queue)
    for _ in range(currentSize):
      temp = queue.popleft()
      print(str(temp.data), end= " ")
      result += str(temp.data) + " "

      if temp.left:
        queue.append(temp.left)

      if temp.right:
        queue.append(temp.right)

    print()

  return result
```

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

## Convert Binary Tree to Doubly Linked List (In-Place)
This solution confuses me a lot.

For this one, the node's left is the previous node and the node's right is the successor of the traversal. In `concatenate_lists()`, the node pointed to by each list's `head.left` is its tail. So, when we concatenate the lists, there are four connections we must update. head1.left, head2.left, tail1.right, tail2.right. If a single node, the right and left point to itself.

Note: if an in-place solution is not required, we can construct a separate doubly linked list through an in-order traversal. The memory complexity will become O(n)O(n) and the time complexity will remain O(n)O(n).

```
# merge(fuse) two sorted linked lists
def concatenate_lists(head1, head2):
  if head1 is None:
    return head2
  if head2 is None:
    return head1


  # Each linked list is a circle
  # Need to change 4 links to concatenate

  # use left for previous.
  # use right for next.
  tail1 = head1.left # right most element
  tail2 = head2.left # 


  tail1.right = head2
  head2.left = tail1

  head1.left = tail2 # 
  tail2.right = head1 # 
  return head1

def convert_to_linked_list_rec(root):
  if root is None:
    return None

  list1 = convert_to_linked_list_rec(root.left)
  list2 = convert_to_linked_list_rec(root.right)

  root.left = root.right = root
  result = concatenate_lists(list1, root)
  result = concatenate_lists(result, list2)

  return result

def convert_to_linked_list(root):
  head = convert_to_linked_list_rec(root)
  if head.left is not None:
    head.left.right = None
    head.left = None
  return head
  
def get_list(head):
  r = []
  if head is None:
    return r

  temp = head
  while True:
    r.append(temp.data)
    temp = temp.right
    if temp is None:
      break

  return r

data = [100,50,200,25,75,350, 30, 60]
root = create_BST(data)
head = convert_to_linked_list(root)
v = get_list(head)
print_list(v)
```