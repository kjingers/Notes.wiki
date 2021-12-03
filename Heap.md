# Introduction

Heaps must be complete Binary Trees:

1. All leaves are either at depth d or depth d-1.
2. The leaves at depth d are to the left of the leaves at depth d−1
3. There is at most one node with just one child
4. If the singular child exists, it is the left child of its parent
5. If the singular child exists, it is the right most leaf at depth d.

Max Heap Property:

All the parent node keys must be greater than or equal to their child node keys in max-heaps. So the root node will always contain the largest element in the Heap.

Min Heap Property:

In Min-Heaps, all the parent node keys are less than or equal to their child node keys. So the root node, in this case, will always contain the smallest element present in the Heap. If Node A has a child node B, then:

## Where are Heaps Used?

To return the Min or Max element, since it can do it in O(1) time.

This way, algorithms that require retrieving the maximum/minimum value can be optimized. Heaps are also used to design Priority Queues. Some of the famous algorithms which are implemented using Heaps are Prim’s Algorithm, Dijkstra’s algorithm and the famous Heap Sort algorithm which is entirely based on the Heap data structure.

## Heap Representation in List

Heaps can be implemented using arrays or lists in python. The node values are stored such that all the parent nodes occur in the first half of the list (where `index <= floor((n-1)/2))` where n is the last index) and the leaves exist in the rest. So the last parent will be at the `floor((n-1)/2))` index. The left child of the node at the `kth` index will be at the `2k+1` index and the right child will be at `2k+2`. To put it simply, the index of each node is how much you’d count if you started from 0 at the root and went left to right level wise in a tree. 

* Left Child is at: `2k + 1`
* Right Child is at: `2k + 2`
* Parent is at: `(k-1)//2)`

# Max Heap Implementation

* After inserting, must "percolate up" to restore Heap Property. This run in O(log(n)), since that is the maximum number of nodes that would have to be traversed / swapped.
* getMax() runs in O(1) time
* removeMax(): Runs in O(log(n)) Time. Swaps Parent with last child. Deletes last child poition. Then runs heapify.

```
class MaxHeap:
    def __init__(self):
        self.heap = []

    def insert(self, val):
        self.heap.append(val)
        self.__percolateUp(len(self.heap)-1)

    def getMax(self):
        if self.heap:
            return self.heap[0]
        return None

    def removeMax(self):
        if len(self.heap) > 1:
            max = self.heap[0]
            self.heap[0] = self.heap[-1]
            del self.heap[-1]
            self.__maxHeapify(0)
            return max
        elif len(self.heap) == 1:
            max = self.heap[0]
            del self.heap[0]
            return max
        else:
            return None

    def __percolateUp(self, index):
        parent = (index-1)//2
        if index <= 0:
            return
        elif self.heap[parent] < self.heap[index]:
            tmp = self.heap[parent]
            self.heap[parent] = self.heap[index]
            self.heap[index] = tmp
            self.__percolateUp(parent)

    def __maxHeapify(self, index):
        left = (index * 2) + 1
        right = (index * 2) + 2
        largest = index
        if len(self.heap) > left and self.heap[largest] < self.heap[left]:
            largest = left
        if len(self.heap) > right and self.heap[largest] < self.heap[right]:
            largest = right
        if largest != index:
            tmp = self.heap[largest]
            self.heap[largest] = self.heap[index]
            self.heap[index] = tmp
            self.__maxHeapify(largest)

    def buildHeap(self, arr):
        self.heap = arr
        for i in range(len(arr)-1, -1, -1):
            self.__maxHeapify(i)


heap = MaxHeap()
heap.insert(12)
heap.insert(10)
heap.insert(-10)
heap.insert(100)

print(heap.getMax())
```
# Min Heap Implementation
```
class MinHeap:
    def __init__(self):
        self.heap = []

    def insert(self, val):
        self.heap.append(val)
        self.__percolateUp(len(self.heap)-1)

    def getMin(self):
        if self.heap:
            return self.heap[0]
        return None

    def removeMin(self):
        if len(self.heap) > 1:
            min = self.heap[0]
            self.heap[0] = self.heap[-1]
            del self.heap[-1]
            self.__minHeapify(0)
            return min
        elif len(self.heap) == 1:
            min = self.heap[0]
            del self.heap[0]
            return min
        else:
            return None

    def __percolateUp(self, index):
        parent = (index-1)//2
        if index <= 0:
            return
        elif self.heap[parent] > self.heap[index]:
            tmp = self.heap[parent]
            self.heap[parent] = self.heap[index]
            self.heap[index] = tmp
            self.__percolateUp(parent)

    def __minHeapify(self, index):
        left = (index * 2) + 1
        right = (index * 2) + 2
        smallest = index
        if len(self.heap) > left and self.heap[smallest] > self.heap[left]:
            smallest = left
        if len(self.heap) > right and self.heap[smallest] > self.heap[right]:
            smallest = right
        if smallest != index:
            tmp = self.heap[smallest]
            self.heap[smallest] = self.heap[index]
            self.heap[index] = tmp
            self.__minHeapify(smallest)

    def buildHeap(self, arr):
        self.heap = arr
        for i in range(len(arr)-1, -1, -1):
            self.__minHeapify(i)


heap = MinHeap()
heap.insert(12)
heap.insert(10)
heap.insert(-10)
heap.insert(100)

print(heap.getMin())
print(heap.removeMin())
print(heap.getMin())
heap.insert(-100)
print(heap.getMin())

```
