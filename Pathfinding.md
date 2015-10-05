#Introduction

In this section we will go over pathfinding for our robot, and in particular how Dstar Lite works. In order to do this, for those who have yet to have taken Algorithms, we will have to introduce other algorithms and concepts first.

#Dijkstra’s Algorithm

Dijkstra’s Algorithm is a **SSSP** algorithm, or Single Source Shortest Path, an algorithm which finds the shortest path from one vertex to all other vertices in a **graph** ( a collection of connected points called vertices (V) related by connections known as edges (E)) Dijkstras algorithm, with out any major modifications will run in O(V^2) time, not horrible for finding the shortest path from one point to every other.  The psuedo code for Dijkstras is as follows:

     function Dijkstra(Graph[], source):

        dist[source] = 0                       // Distance from source to source
        parents[source] = undefined               // Previous node in optimal path initialization
        PQ.add(source, dist[source])
        for each vertex v in Graph:  // Initialization
           if v ≠ source:           // Where v has not yet been removed from Q (unvisited nodes)
              dist[v] = infinity             // Unknown distance function from source to v
              parents[v] = undefined            // Previous node in optimal path from source
          end if 
          add PQ.add(v, dist[v])               // All nodes initially in Q (unvisited nodes)
        end for
      
        while PQ is not empty:
          u = PQ.pop()  // Source node in first case
           
          for each neighbor v of u:           // where v is still in Q.
              path_cost = dist[u] + cost(u, v)      // determined by edge length and weight
              if path_cost < dist[v]:               // A shorter path to v has been found
                  dist[v] = path_cost 
                  prev[v] = u 
              end if
          end for
        end while

        return dist[], prev[]

    end function
  


   