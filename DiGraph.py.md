# DiGraph classes methods:

We Have used three dictionaries that represent the graph. nodes: This dict represents the nodes on the graph by key and value(NodeData). out_edges: This dict represents the outgoing edges from each node (by key) to all of it's neighbors. in_edges: This dict represents the incoming edges from each node (by key) to all of it's neighbors.

### `Initialization of a DiGraph (Directed, Weighted Graph)`

A DiGraph object has a few properties such as: A few dictionaries (mentioned above), Sizes of Vertices(NodeData) and Edges(EdgeData) and 
a Meta-Changes counter (mc) that counts how many changes have been done on a given DiGraph.

### `def add_edge(src: int, dest: int, w: float) -> bool`

First need to ask if those nodes exist on this graph, no--> do nothing. Second, need to ask if the edge's weight is greater than or equal to 0 (due to the requirement of the interface), no--> do nothing. Next need to ask if those two nodes are the same nodes, yes --> break this function , else continue connecting those node. Next we'll connect those nodes on both dictionaries(in/out_edges). Note: If this node is already connected their weight will be updated according to the last connection (If it is not the same as last weight)

### `def remove_edge(src: int, dest: int) -> bool`

First we check if there is an edge between src and dest, and src != dest. If so --> remove from both incoming and outgoing edge dicts. Otherwise --> return None.

### `def add_node(node_id: int, pos: tuple) -> bool`
First we check if the given node_id already exists on the graph, if so do nothing and return False. Otherwise, adds the node to the nodes dictionary
and updates the relevant class fields.

### `def remove_node(key: int) -> bool`

First we need to ask if our graph contains this key node, no--> return None. Second, we delete all out going edges from the key node, and then all incoming edges into key node with an iterator. We delete the node from the nodes dictionary and return True if succeed. False otherwise.

