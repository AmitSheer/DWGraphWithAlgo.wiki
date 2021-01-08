This class is a representation of a Directed-Weighted Graph.
It holds the edges and nodes in a Dictionary for easy and fast access of the values held within.

## __Feilds__\
all inner fields are protected

## __Methods__\
2. e_size(self) -> int
3. get_all_v(self) -> dict
4. all_in_edges_of_node(self, id1: int) -> dict
5. all_out_edges_of_node(self, id1: int) -> dict
6. get_mc(self) -> int
7. add_edge(self, id1: int, id2: int, weight: float) -> bool
8. add_node(self, node_id: int, pos: tuple = None) -> bool
9. remove_node(self, node_id: int) -> bool
10. remove_edge(self, node_id1: int, node_id2: int) -> bool