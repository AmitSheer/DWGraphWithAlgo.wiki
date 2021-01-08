Welcome to the DWGraphWithAlgo wiki!

This Project has three parts:
 1. [Directed-Weighted Graph](https://en.wikipedia.org/wiki/Directed_graph)
 2. Algorithms and Visuals
 3. Comparative results

## __Directed-Weighted Graph__
This class and function represent give the user an interface to work with create a Directed-Weighted Graph, or DiGraph for short.
It contains two main classes:
* __[[DiGraph]]__\
Represents a Directed-Weighted Graph
* __[[NodeData]]__\
Represents a node in the graph

## __Algorithms and Visuals__
This section is dedicated to the [[GraphAlgo]] class. Its is used in order to run four main methods.
1. __connected_component__ and __connected_conmponents__\
Finds and returns the strongly connected component of a specific node and all strongly connected components, respectively, in a given graph.
In order to achieve that it uses [Tarjan's strongly connected components algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm)\
![Tarjan's_Algorithm_Animation](https://user-images.githubusercontent.com/26150015/104006689-7fc9f280-51af-11eb-8ed0-85d8c7c79bde.gif)
2. __shortest_path__\
Finds the shortest path from source node to the dest node, while taking into account the problem of weighted edges between nodes.
To solve that issue, [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) was implemented\
![Dijkstra_Animation](https://user-images.githubusercontent.com/26150015/104007154-2d3d0600-51b0-11eb-8810-f781918ff473.gif)\
3. __Visualize the Graph__\
Responsible of Drawing the graph in the, using [matplotlib](https://matplotlib.org/index.html) to do that.\

## __Comparative results__\
In this part i compared the results of my implementation of the algorithms against [NetworkX](https://networkx.org/) library and my implementation of the algorithms in Java(to view implementation view [here](https://github.com/AmitSheer/Pokemon_game))\
The comparison was made using runtimes and accuracy of results(please refer to [this link](https://github.com/AmitSheer/DWGraphWithAlgo/tree/master/Graphs_no_pos) to view the graphs used)
