### GraphInterface: 
This abstract class represents an interface of a graph.
-	v_size(self): Returns the number of vertices in this graph.
- e_size(self): Returns the number of edges in this graph.       
- get_all_v(self):  return a dictionary of all the nodes in the Graph, each node is represented using a pair (node_id, node_data).
- all_in_edges_of_node(self, id1: int): return a dictionary of all the nodes connected to (into) node_id , each node is represented using a pair (other_node_id, weight).
- all_out_edges_of_node(self, id1: int): return a dictionary of all the nodes connected from node_id , each node is represented using a pair (other_node_id, weight).
- get_mc(self): Returns the current version of this graph.
- add_edge(self, id1: int, id2: int, weight: float):  Adds an edge to the graph.   
(id1: The start node of the edge, id2: The end node of the edge, weight: The weight of the edge) . return true if the edge was added successfully, False o.w.
- add_node(self,  node_id: int, pos: tuple = None):   Adds a node to the graph. (node_id: The node ID, pos: The position of the node). 
return true if the node was added successfully, False o.w.
- remove_node(self, node_id: int):  Removes a node from the graph. return true if the node was removed successfully, False o.w.
- remove_edge(self, node_id1: int, node_id2: int): return true if the edge was removed successfully, False o.w.

### DiGraph:  
Implementing an Interface GraphInterface.
Data structures in digraph- node_list: dict, in_edge: dict, out_edge: dict.

### GraphAlgoInterface: 
This abstract class represents an interface of a graph.
-	get_graph(self): return the directed graph on which the algorithm works on.
-	load_from_json(self, file_name: str): Loads a graph from a json file. returns True if the loading was successful, False o.w.
-	save_to_json(self, file_name: str): Saves the graph in JSON format to a file. Return true if the save was successful, False o.w.
-	shortest_path(self, id1: int, id2: int):   Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm.  Return the distance of the path and a list of the nodes ids that the path goes through. More info:         https://en.wikipedia.org/wiki/Dijkstra's_algorithm 
-	TSP(self, node_lst: List[int]): Finds the shortest path that visits all the nodes in the list. Return a list of the nodes id's in the path, and the overall distance
-	centerPoint(self): Finds the node that has the shortest distance to it's farthest node and return this node.
-	plot_graph(self): Plots the graph. If the nodes have a position, the nodes are  placed there.  Otherwise, they are  placed in a random but elegant manner.

### GraphAlgo:
  Implementing an Interface GraphAlgoInterface.

### Main:
 use to check the names of our algorithm.    

### GraphView:  
Creates a drawing of a graph (with directional edges, vertices - with their id, weight of each edge, and a menu to the function we performed in the graph).

### TestDiGraph: 
test class DiGraph.

### TestGraphAlgo: 
test class GraphAlgo.
