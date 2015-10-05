#Introduction

In this section we will go over pathfinding for our robot, and in particular how Dstar Lite works. In order to do this, for those who have yet to have taken Algorithms, we will have to introduce other algorithms and concepts first.

#Dijkstra’s Algorithm

Dijkstra’s Algorithm is a **SSSP** algorithm, or Single Source Shortest Path, an algorithm which finds the shortest path from one vertex to all other vertices in a **graph** ( a collection of connected points called vertices (V) related by connections known as edges (E)) Dijkstras algorithm, with out any major modifications will run in O(V^2) time, not horrible for finding the shortest path from one point to every other.  The psuedo code for Dijkstras is as follows:

     function Dijkstra(Graph[], source):

        dist[source] = 0                  // Distance from source to source
        parents[v] = undefined            
        PQ.add(v, dist)

        while PQ is not empty:
          u = PQ.pop()  // Source node in first case
           
          for each neighbor v of u:           // where v is still in Q.
              path_cost = dist[u] + cost(u, v)      // determined by edge length and weight
              if path_cost < dist[v]:               // A shorter path to v has been found
                  dist[v] = path_cost 
                  parents[v] = u
                  PQ.remove(v)
                  PQ.add(v, path_cost)
              end if
          end for
        end while

        return dist[], parents[]

    end function
  
Slightly modified from wikipedia https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm.  The algorithm essentially works like this:

step 1: initialize distance for source node in graph, initialize a [priority queue](https://en.wikipedia.org/wiki/Priority_queue) (PQ) and add the source node to it

step 2: take the pop off the item with the minimum distance in the priority queue, if empty return the set of distances calculated, and parents

step 3: for each of the connected nodes still inside in the priority queue, calculate the path cost (cost so far and the cost from the parent node u to child v), if no more children return to step 2

step 4: if the new cost calculated is smaller than the cost currently logged, remove that item from the priority queue if it exists, and add the node with the new key (path cost) and return to step 3

Dijkstra's however, is not great for real time path-finding, IE path-finding required to be calculated continuously over the course of the runtime of a program with the possibility of new information given (such as autonomous navigation).  In order to be useful for real time applications, we will need to add more parameters to our function, adding a "destination" parameter and stopping computation will help, however the run time complexity remains the same, if your destination is far enough away, for example, if your source and destination are on opposite corners on a uniform weighted square grid, the above function would end up taking the same amount of time as the destination modified function. To significantly reduce the cost for real time applications, we can add another variable for the priority queue key, called a heuristic. 

#A*

A* is a modification of Dijkstra’s algorithm that in addition to the distance so far from previous nodes, takes into consideration something called a heuristic to determine which node to select for a path.  A hueristic is a 






   