**The graphs that have been compared are:** A0, A1, A2, A3, A4, A5, T0, 1000Nodes, 10000Nodes, 100000Nodes and 1000000Nodes.

**The functions on which the comparison is made are:** load and save, centerPoint, TSP, shortestPath. 

**Computer specifications where tests were performed:** Lenovo V14-IIL, Intel Core i5-1035G, 14.0 1920x1080 14.0 FHD, Windows 10 Pro 64, 4.0GB, 1x512GB SSD PCI e NVMe.

 [link for files tests](https://drive.google.com/file/d/1I_6SLl5c3PbxGHZwom5lz2l6AiYsycYv/view?usp=sharing)

 [link for more files tests](https://github.com/eynavbe/OOP_Ex3_python/tree/main/Ex3/data)


|                | Load and save  |                |shortest_Path 	|                | 	     TSP      |                |  centerPoint   |                |
|     :---:      |     :---:      |     :---:      |     :---:      |     :---:      |     :---:      |     :---:      |     :---:      |     :---:      |
|                | python         | java           | python         | java           | python         | java           | python         | java           |
|A0	             |0 ms	          |264 ms          |0 ms            | 0 ms	         |15 ms	          |5 ms	           |0 ms	          | 0 ms           |
|A1 (=G1)	       |0 ms	          |274 ms          |0 ms            | 0 ms	         |69 ms	          |226 ms	         |0 ms	          | 50 ms          |
|A2 (=G2)	       |0 ms	          |284 ms          |0 ms            | 0 ms	         |169 ms          |245 ms	         |84 ms	          | 50 ms          |
|A3	             |1 ms	          |255 ms          |0 ms            | 0 ms	         |300 ms          |130 ms	         |399 ms          |360 ms          |
|A4	             |0 ms	          |258 ms          |0 ms            | 0 ms	         |269 ms          |80 ms	         |184 ms          |310 ms          |
|A5 (=G3)	       |15 ms	          |310 ms          |0 ms            | 0 ms	         |285 ms          |100 ms	         |433 ms          |4 sec 500 ms    |
|T0	             |0 ms	          |285 ms          |0 ms            | 0 ms	         |0 ms	          |0 ms	           |0 ms	          | 0 ms           |
|1,000Nodes	     |1 sec 10 ms     |463 ms          |	37 ms	        |90 ms	         |624 ms	        |700 ms          |-               | -              |
|10,000Nodes     |580 ms          |842 ms          |3 sec 725 ms    |550 ms          |48 sec 337 ms   |3 sec 10 ms	   |-               |	-              |
|100,000Nodes    |21 sec 810 ms   |13 sec 767 ms   |7 min 4 sec	    |44 sec          |-	              |-	             |    -           |-	             |
|millionNodes    |14 sec 130 ms   |14 sec 24 ms    |      -   	    |200 ms          | 	 -            |-	             |    -           |-	             |           



![compare_result](https://user-images.githubusercontent.com/93534494/147481581-1b93953f-c150-4a76-bdca-9e3f74dce9e8.png)