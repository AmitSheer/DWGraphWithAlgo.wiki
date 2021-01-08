This class is responsible of running algorithms and drawing a graph.

## __Methods__
* __load_from_json(self, file_name: str) -> bool__\
Given a file location, including ending, it will load a the graph from the file into the class. If the loading was successful it will return True, otherwise False.
* __get_graph(self) -> GraphInterface__\
returns the graph used in the class
* __save_to_json(self, file_name: str) -> bool__\
saves the currently held graph with file_name, includes the path. If saved successfully returns True, otherwise False.
* __shortest_path(self, id1: int, id2: int) -> (float, list)__\
finds shortest path from id1 to id2, in given graph. It uses [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) find the distance and path, thile taking into account the weight of each edge.\
![Dijkstra_Animation](https://user-images.githubusercontent.com/26150015/104007154-2d3d0600-51b0-11eb-8810-f781918ff473.gif)\
The implementation used is the one with a priority queue where the shortest path is always taken. Afterwards it puts the path into a list, and returns it and the distance from id1 - node to id2 - node, the distance is calculated using the weight of the edges in the path.
* __connected_component(self, id1: int) -> list__\
Finds and returns the strongly connected component of a specific node , in a given graph.
In order to achieve that it uses [Tarjan's strongly connected components algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm)\
![Tarjan's_Algorithm_Animation](https://user-images.githubusercontent.com/26150015/104006689-7fc9f280-51af-11eb-8ed0-85d8c7c79bde.gif)\
To solve recursion problems in bigger graphs the DFS algorithm used to travel in the was flattened, to work as as a loop instead of recursion.
In the File [Tarjan](https://github.com/AmitSheer/DWGraphWithAlgo/blob/master/src/algorithms/Trajan.py) you can view other algorithms implemented but not used due to longer runtimes.\
After it found the SCC's that can be reached from node it will go over them and extract the one containing the given node.
* __connected_components(self) -> List[list]__\
Finds and returns the strongly connected components, SCC, in a given graph. Similarly to connected_component method it uses [Tarjan's strongly connected components algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm) to find all of the SCC, and returns them to the user.
* __plot_graph(self) -> None__\
Uses the [[Plotter]] module to draw the graph, in an aesthetic way. If  graph doesn't have position to any of the nodes in the graph it will use [Force-Directed graph drawing](https://en.wikipedia.org/wiki/Force-directed_graph_drawing) method - [[Fruchterman-Reingold]]\
(http://citeseer.ist.psu.edu/viewdoc/download;jsessionid=19A8857540E8C9C26397650BBACD5311?doi=10.1.1.13.8444&rep=rep1&type=pdf). It uses forces of attraction and repulsion between nodes, to calculate the pos of a node in regard to those forces.



