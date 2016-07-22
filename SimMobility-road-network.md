<a href="images/road_network_diagram.png"><img src="images/road_network_diagram.png" height="300" width="800"></a>
 
The building blocks of SimMobility road network are described below. 
* **Links** are contiguous stretches of single directional roads. 
* **Nodes** are the end points of links. 
	It included different types of nodes: sink/source node (*source node-only has outgoing road sections connected to it ; Sink node - only has incoming road sections connected to it*), intersection node, merging/diverging node.
<a href="images/node_type.png"><img src="images/node_type.png" height="300" width="800"></a> 
* **Segments** are sub-divisions of a link. These are typically based on changes in the link geometry, such as change in the number of lanes.
* **Lanes** are a part of segments that are designated for use by a single line of vehicles.
* **Connectors** connect lanes of two consecutive segments within the same link.
* **Turning path** is a path connecting specific lanes of two connected links.
* **Turning group** is a set of all turning paths that connect the same pair of links.
* **Turning conflicts** are overlapping points of two turning paths that have the same traffic phases. 
* **Poly-line** is a sequence of points defining the shape of road network constructs such as segments, lanes, links and turning paths.

In [Database Design's supply schema] (https://github.com/smart-fm/simmobility/wiki/Database-Design#supply-schema), showed that the table structures of road network and the definition of every table attributes. Their relationship was showed in the [ER Diagram's supply schema](https://raw.githubusercontent.com/wiki/smart-fm/simmobility/images/SimMobility_DB_Design.jpg?token=AOjXOfOo31OI19nk8gxUXHXdIK-h_JX3ks5Xmt7TwA%3D%3D)
