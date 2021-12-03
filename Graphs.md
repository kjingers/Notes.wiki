## Intro

There are n(n-2) / 2 maximum possible edges in an undirected graph.

There are n(n-2) maximum possible edges in a directed graph

## Implementing Graph class for directional Graph using array of Linked Lists

```
class Graph:
    def __init__(self, vertices):
        # Total number of vertices
        self.vertices = vertices
        # Defining a list which can hold multiple LinkedLists
        # equal to the number of vertices in the graph
        self.array = []
        # Creating a new LinkedList for each vertex/index of the list
        for i in range(vertices):
            # Appending a new LinkedList on each array index
            self.array.append(LinkedList())
```
```
Operation	          Adjacency List	Adjacency Matrix
Add Vertex	               O(1)	           O(V^2)
Remove Vertex	               O(V+E)	           O(V^2)
Add Edge	               O(1)	           O(1)
Remove Edge	               O(E)	           O(1)
Search	                       O(V)	           O(1)
Breadth First Search(BFS)      O(V+E)	           O(V^2)
Depth First Search(DFS)	       O(V+E)	           O(V^2)
```