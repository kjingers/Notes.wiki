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

## Operation Complexities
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

## Bipartite Graph

All the acyclic graphs can be bi-partite, but in the case of cyclic graphs, they must contain an even number of vertices.

## Breadth First Traversal (BFS) Implementation

```
def bfs_traversal_helper(g, source, visited):
    queue = deque()
    queue.append(source)
    visited[source] = True
    result = ""

    while queue:
        curr = queue.popleft()
        result += str(curr)
        temp = g.array[curr].head_node

        while temp:
            if not visited[temp.data]:
                visited[temp.data] = True
                queue.append(temp.data)
            temp = temp.next_element
    
    return visited, result


def bfs_traversal(g, source):
    result = ""
    num_of_vertices = g.vertices

    visited = num_of_vertices * [False]

    visited, result = bfs_traversal_helper(g, source, visited)

    # Now loop and run bfs on potential disjoint vertices
    for i in range(num_of_vertices):
        if not visited[i]:
            visited, result_new = bfs_traversal_helper(g, i, visited)
            result += result_new
```
## Depth First Traversal (DFS)
```
Pretty much the same logic as BFS, except use a Stack instead of a Queue. This way, the next name processed is guaranteed to be a level lower.
```
def dfs_traversal_helper(g, source, visited):
    result = ""
    stack = deque()

    stack.append(source)
    visited[source] = True

    while stack:
        curr = stack.pop()
        result += str(curr)
        temp = g.array[curr].head_node

        while temp:
            if not visited[temp.data]:
                stack.append(temp.data)
                visited[temp.data] = True
            temp = temp.next_element
        

    return visited, result

def dfs_traversal(g, source):
    result = ""
    num = g.vertices

    visited = num * [False]

    visited, result = dfs_traversal_helper(g, source, visited)

    # Now loop and run dfs on any potential disjoint vertices

    for i in range(num):
        if not visited[i]:
            visited, result_new = dfs_traversal_helper(g, i, visited)
            result += result_new

    return result
```

```