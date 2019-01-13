
# Pacman algorithm

 In this wiki-page we explain how the algorithm of our game works!

* for each fruit, do:
* Create a list that contains an objects called "GraphNode" (= holds the point and neighbors list of other "GraphNode") 
  for the player,the blocks points and the currnet fruit.
* Create an object calld "Target" from the current fruit that holds the path and distance.
* Call the BFS function that implements the BFS algorithem in order to find all the neighbors (= vertices that have 
  stright line between them) .
* After BFS is done, call "BuildGraph" function.
* BuildGraph function: for each vertex in the vertices list,set as a new node and it to graph,
  for each neighbor of this vertex add new edge between those vertices.
* Run dijkstra from source node (the player vertex) in order to find the shortest path to each vertex.
* retrun the path with the shortest distance to the target.



[UML Diagram](http://tinypic.com/r/263hjpj/9)