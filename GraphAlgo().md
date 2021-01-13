this is the second step and the last that have aalgoritms and adraw the graph that we build in the first digraph and they can give you many operation for example short path for tow nodes they have afunction that i well give you her to see . all function have awork for take this graph to the super directed wheighted graph

init - this method initialize the graph, which this set algorithms operates on.

getGraph - this method will return the DWGraph of which this class works on.

shortestPath - we need to give 2 keys of nodes and this method will reurns a List of nodes of the shortest path between them and the weight of the path if no such path it will returns (inf , []). Use in Dijkstra algorithm we will explain about this algorithm below.

save - saves this DIGraph to the given file name save it in Json file.

load - This method load a graph to this graph algorithm.need to give this method Json file.

connected_component - there is 2 method with that name one of them return a list of lists that contains all the scc (strongly connected component) in the graph and the other will return only the scc of particular node we will give the method the id. 7.plot graph - this method will open a window that draw the graph this object holds

_sconnect - this method can give you if the graph is connected or not and hoe many connected commponents have 
and they help the other function to return short path cr connected for node or if allthe graph is connected 
