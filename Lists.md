# Lists

Elements of Python list are not stored in contiguous memory locations. The objects of lists themselves are stored in random memory locations whereas the pointers that make up the list are stored in sequential locations.

### Challenge 10 - Rearrange Sorted List in Max/Min Form

Using Modulus operator to store additional info in list to edit in place and reduce space complexity. Since we know the max element, if we multiple elements by `(max + 1)`, then we do `lst[i] % (max + 1)` to get the original value, and do `lst[i] / (max + 1)` to get the multiplying value. So we are storing two values in one index.

Only works for non-negative numbers!

### Challenge 11 - Maximum Sum Sublist

***Kadane's Algorithm***

```
current_max = A[0]
global_max = A[0]
for i = 1 -> size of A
    if current_max is less than 0
        then current_max = A[i]
    otherwise 
        current_max = current_max + A[i]
    if global_max is less than current_max 
        then global_max = current_max
```

Basically, start at the beginning. As you go through, if your "current max" is negative, then start new with the next element. Always keep track of the global max for your return val/

