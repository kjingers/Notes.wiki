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
