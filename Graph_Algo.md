# Parameters

**graph g:** the graph we operate the algorithms on
** graph g1:** for shortestpath uses


# Methods

**void init(graph g):** intiates a graph to operate the algorithms on

**Graph_Algo():** default constructer

** void save(String file_name):** saves graph to a file using serilization

** void init(String file_name):** initiates a graph from a file using serilization

**isConnected():** checks if the graph is connected

**shortestPathDist(int src, int dest):** calculates the shortest path weight between the node iwht the id src and the node with the id dest and if theres no path then it should return max integer("inifinity"

**List<node_data> shortestPath(int src, int dest)):** returns the list of nodes that the shortest path goes through to get from node src to node dest

** List<node_data> TSP(List<Integer> targets):**  builds a graph that's contained in the original graph with only the nodes in targets and only the edges that connected betweeen those nodes then it calculates the shortest path while going through all the nodes. and if the nodes are not connected strongly then we the method returns an error

**graph copy(): ** copies the graph in this class to another graph.






