### Challenge 10 - Rearrange Sorted List in Max/Min Form

Using Modulus operator to store additional info in list to edit in place and reduce space complexity. Since we know the max element, if we multiple elements by `(max + 1)`, then we do `lst[i] % (max + 1)` to get the original value, and do `lst[i] / (max + 1)` to get the multiplying value. So we are storing two values in one index.

Only works for non-negative numbers!

### Challenge 11 - Maximum Sum Sublist



