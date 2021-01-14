# *********_GraphAlgo.py class methods:_*********

### >`def connected_component(id: int) -> list`
* This method returns a list represents the Strongly Connected Component (SCC) that node 'id'
belongs to. This method uses the Kosaraju's algorithm (Which traverses the graph, transposes all of the graph's edges and traverses it again).

### >`def connected_components() -> List[list]`
* This method returns a List of lists of all SCC's on the graph. This method uses the connected_component(id) method, 
and keeps track of all visited nodes within a certain SCC, and returns all SCC's of unvisited nodes.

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

### >`def plot_graph(self) -> None` 
This method "plots" the graph, meaning if a node has a position (x, y, z) - it will be displayed on a GUI window 
at the specified location, otherwise - we have written a private method called >`def get_random_location()` 
which is in our GraphAlgo.py file, and it computes a random location based on all other nodes from the same graph,
which already have a location. If ALL nodes don't have a position - Randomly calculate positions of x=[32,33],y=[35,36],z=0.
Finally the method then shows the graph on a GUI window.


### >`def load/save_from_json(file_name: str) -> bool`
* Save or load the graph into / from a file located in the path that 'file_name' represents
This is done by reading or writing into a file using a json format.