Welcome to the Ex2_finish wiki!
directed weighted graph:
The project was about a weighted directed graph,
our class represents a directed graph who is made of nodes and edges every edge has a source node and a destination node, which means this edge creates a path from source to destination (the opposite path may not exist). every edge has a weight filed that represents the "cost" of using this edge during a path, we would like to think about this cost as the time it takes to get from source node to destination node. that is why non positive weight is not possible.
DWGraph_DS class:
main methods:
getNode- return the node_data by the node's id- O(1)

getEdge- return the data of the edge (src,dest), null if edge does not exist- O(1)

addNode- add a new node to the graph with the given node's data.

connect- connect an edge with the given weight between node src to node dest. 

getV- This method return a pointer (shallow copy) for the collection representing all the nodes in the graph. O(1)

getE(int node_id)- This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting at the given node). O(k) time, k being the collection size.

removeNode (int key)- Delete the node (with the given key) from the graph -and removes all edges which starts or ends at this node - O(k), V.degree=k

removeEdge(int src, int dest)- delete the edge from the graph (the one from src to dest) O(1)

nodeSize- return the number of nodes O(1)

edgeSize- return the number of edges O(1)

getMC- return the number of changes of the graph O(1)

DWGraph_Algo class
main methods:
init (directed_weighted_graph g)- Init the graph on which this set of algorithms operates on.

getGraph()- Return the graph of which this class works.

copy- deep copy of this weighted graph.

isConnected- Checks whether this graph is connected or not. A connected graph means there is a valid path from EVREY node to each other node in this graph, returns true if and only if (iff) the graph is connected. if there is less than 2 nodes returns true). based on DFS algorithm.

shortestPathDist(int src, int dest)-returns the length of the shortest path between src to dest.

shortestPath(int src, int dest)-returns the the shortest path between src to dest - as an ordered List of nodes.

save(String file)- Saves this weighted (directed) graph.

load(String file)-This method load a graph to this graph algorithm.

In the first part of the task we had to implement two interfaces: DWGraph_Algo, DWGraph_DS. In the second part of the task we were asked to create a system that would allow us to run the Pokemon game.

Pokemon game: The game has Pokemon and agents.
the goal of the game is for the agents to try to eat as many Pokemon as possible in as few moves (up to 10 moves per second) with time limited.
 the task we had to create a graphics class that would allow us to see the game. We chose to implement this using the JFrame and JPanel display system. In the GraphPanel class we have put all the functions related to graphics such as: drawing the Pokemon, drawing the agents, drawing the edges.. In the GraphFrame class we created the view window and added the panel to it. In the graphical part of the task we were asked that the graphical window be resizeable and we did this by having each time a move occurs then the graphical window "repaints itself", And we also used the Range2Range class that we received along with the task.

In order to run the game through the jar, you need to enter the ID and the scenario number you want to play in the submission box.
In order to run the game in the most efficient way (get a high number of points using a low number of moves) i used the function :



Functions:
locateAgents- A function that aims to place agents as close as possible to Pokemon(with the highest score). The function that puts the agent number i on the src vertex of the edge where the Pokemon i is located.

moveAgants- A function whose purpose is to calculate where each agent should go. In this function we used the functions we wrote in the first part of the task. We used the shortestpath function, a function that checks the shortest path from one point to another. 



Result game

level move score
0 46 140

1 152 442

2 44 146 

3 187 687 

4 30 94 

5 130 403

6 28 79 

7 115 270 

8 26 52 

9 139 360 

10 30 75

11 563 1778

12 29 52

13 233 429 

14 89 179
 
15 143 297

16 60 143 

17 492 1365

18 25 40 

19 147 236

20 97 140 

21 196 238 

22 80 215 

23 508 1295
