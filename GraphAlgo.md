# *********_GraphAlgo.py class methods:_*********

### >`def connected_component(id: int) -> list`
* This method returns a list represents the Strongly Connected Component (SCC) that node 'id'
belongs to. This method uses the Kosaraju's algorithm (Which traverses the graph, transposes all of the graph's edges and traverses it again).

### >`def shortest_path(id1: int, id2: int) -> tuple (float, list)` 
* Traverse the current graph Breadth-First inorder to find the shortest path from node 'id1' to node 'id2'.
This is done using a `Priority-Queue` data structure that prioritizes nodes by the lowest current path by weight.
This method was implemented with inspiration from Dijkstra's algorithm.
The method returns a tuple, which at index 0 contains the total distance from id1 to id2, and at index 1 contains the list 
of nodes that are on the shortest path.
<center> 
<h3> Illustration of Dijkstra </h3>

![alt text](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)

</center>

### >`def load/save_from_json(file_name: str) -> bool`
* Save or load the graph into / from a file located in the path that 'file_name' represents
This is done by reading or writing into a file using a json format.