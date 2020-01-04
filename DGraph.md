# Patamerters

**HashMap<Integer, HashMap<Integer, EdgeData>> edges:** a hashmap that contains a hashmap that contains edges to access the edge that for example connects between node 1 and 2 in o(1) complexity we save the edge in a hashmap to accsses this hashmap from the outer hashmap we use the key of the source id which is 1 and to accsses this edge from the inner hashmap we use the the dest id as the key which is 2 in this example.
 
**HashMap<Integer, NodeData> verticals** :a hashmap that contains our nodes the key to access each node is by its id.

**HashMap<Integer, EdgeData> inner:** this hashmap is just to help us write the methods and has no use for the users

**int changes:** this acts as the version of the DGraph each change we do in the graph cases this paramter to increase by 1

**int edgecount:** the number of the edges in the graph



# Methods


**public DGraph(DGraph g)** : a copy constructer

**public DGraph():** a default constructer

**node_data getNode(int key):** returns a node from the graph with the id key

**edge_data getEdge(int src, int dest):** returns the edge from the graph that connects between the node which has the id stc and the node wich has  the id dest

**void addNode(node_data n):** adds the node n to the graph but if it has and id similar to a node that is currently in the graph it returns an error

** void connect(int src, int dest, double w):**  connects between two nodes with the source nodes id src and destination node with the id dest and the edges weight will be w. if the edge already exists it  returns a message telling us that the edge already exists.

**Collection<node_data> getV():** returns all the nodes in the graph

**node_data removeNode(int key):**  removes the node with the id key from the graph and all the edges coming form in and out of it and returns this node

**edge_data removeEdge(int src, int dest):** removes an edge that connects between node src and node dest and returns this edge

**int nodeSize():** returns the number of the nodes in the graph

**int edgeSize():** returns the number of the edges in the graph

**int getMC():** returns the number of changes done in to the graph AKA the version of the graph

**Collection<edge_data> getE(int node_id):** returns all the edges that are coming out of the node with the id node_id

**String toString():** prints the nodes and the edges that are in this graph





