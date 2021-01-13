this is the class for build the graph pase and this have afunction that can ramove or add nodes and edges in the graph that we build and i will write hear afunction that i havein this class 
*this class have adictionary data structure that can seved aparentc and children for any node 

addNode() - we need to give this method a key we want to add to the graph if there is such key will do nothing , add it otherwise.

add edge() - we need to give 2 keys and weight and than it will make an edge between this keys and the weight of this edge will be the weight we put in. if one of the keys not in the graph will do nothing.

removeNode() - we need to give this method a key and it will delete the node from the graph including all his edges ,come out from him and come to him.

removeEdge() - we need to give this method 2 keys and it will remove the specific edge between them if there is no edge like this it will do noting.

5.get_all_v() - we give nothing to this method and it will return to us a dictionary named vertices_of_graph that holds all the vertices of the graph the key is the id of the node and the value is the node itself.

6.all_in_edges_of_node() - we need to give this method a key and it will return dictionary of all the edges come to him in the key we will have the src node in the value we will hold the weight of the edge.

7.all_out_edges_of_node() - we need to give this method a key and it will return dictionary of all the edges come from him. in the key we will have the dest node in the value we will hold the weight of the edge.

v_size() - this method will return the number of the vertices in the graph .

e_size() - this method will return the number of the edges in the graph .

get_mc() - this method will return the number of the changes in the graph .


and this class have between another tow classes for node and edge that help to build the graph they have ageters and seters for the key or for wited or position ant tag 

get_key() - This function return us the unique key of this node.

get_pos() - This function return the exact position of the node.null if none.

set_pos() - sets a new position for the node.

get_info() - This function returns the information of this node.

set_info() - This function sets new information to our node.

repr() - This function return us the graph nicely(like tostring in java)