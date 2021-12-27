### shortest_path:
Goes through all the pathes that are from the source to the destination. And returns the path with the lowest weight. Use dijkstra algorithm. (https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) 
### Tsp: 
The function checks which route is the shortest (with the least weight) according to the given list.
The function works by checking the shortest route in each of the order options of the list and updating the variable of the minimum route.
### Center:
Each of the vertices is sent to shortest_Path.
There is a variable that maintains the maximum distance from one vertex to another. Whenever a smaller maximum distance is found with a different vertex we will replace, and set it in the variable.
The vertex that is in the variable after we have checked the maximum distance from all the vertices is the center point and this is the vertex that we return.