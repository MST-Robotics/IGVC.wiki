#Introduction

In this section we will go over pathfinding for our robot, and in particular how Dstar Lite works. In order to do this, for those who have yet to have taken Algorithms, we will have to introduce other algorithms and concepts first.

#Dijkstra’s Algorithm

Dijkstra’s Algorithm is a **SSSP** algorithm, or Single Source Shortest Path, an algorithm which finds the shortest path from one vertex to all other vertices in a **graph** ( a collection of connected points called vertices (V) related by connections known as edges (E)) Dijkstras algorithm, with out any major modifications will run in O(V^2) time, not horrible for finding the shortest path from one point to every other.  The psuedo code for Dijkstras is as follows:

function Dijkstra(Graph[], source)

dist[source] = 0; //distance from source to itself
parent[source] = undefined; //previous node in optimal path

for (int i = 0; i < |V| i++) //initializing all nodes not visited 
  if Graph[v] != source  
    dist[v] = infinity  
    parent[v] = undefined
  add v to Q, list of unvisted nodes (verticies)

while Q is not empty
  u = vertex    
   