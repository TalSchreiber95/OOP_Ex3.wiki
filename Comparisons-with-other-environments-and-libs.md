# *********_Our Project VS. NetworkX lib_*********

### >`public directed_weighted_graph copy()` 
* This method is using a deep copy constructor that was made in the DWGraph_DS class and return a deep copy of the graph.


This is done using a `Priority-Queue` data structure that prioritizes nodes by the lowest current path by weight.
This method was implemented with inspiration from Dijkstra's algorithm.
<center> 
<h3> Illustration of Dijkstra </h3>

![alt text](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)

</center>

# *********_Our Project VS. OOP_Ex2_*********

### >`public boolean save(String file)/load(String file)`
* Save and load the graph into / from a file located in the path that 'file' represents
This is done by Serializing and Deserializing graphs into json formats.