## 
The GUI works through a pygame and thus displays the directed graph that receives its details for creating the graph.
The dots represent the nodes within each node listed the id of the node
The arrow marks the direction of the edge and where it is linked.
The small rectangles within which there are a decimal number that are on the arrow mark the weight of the edge while the rectangle farther from the point (src) marks the weight up to the point (dest that the rectangle is closer to).
### Initial run of T0.json file
**pic 1:** Initial execution of T0.json file This file does not receive pos data (the geographical location of the node) so when the algorithm "loads" the file and adds the data to the data structures in DiGraph it creates random data for pos so that x will be a decimal number between 35 and 36 (Not including 36) and y will be a decimal number between 32 and 33 (not including 33).
