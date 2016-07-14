# Road Network

<a href="images/road_network_diagram.png"><img src="images/road_network_diagram.png"  height="200" width="300" ></a>
 
The building blocks of SimMobility road network are described below. 
* **Links** are contiguous stretches of uni-directional roads.
* **Nodes** are the end points of links. 
	It included different types of node: sink/source node (*source node-only has outgoing road sections connected to it ; Sink node - only has incoming road sections connected to it*), intersection node, merging/diverging node. 
* **Segments** are sub-divisions of a link. These are typically based on changes in the link geometry, such as change in the number of lanes.
* **Lanes** are a part of segments that are designated for use by a single line of vehicles.
* **Connectors** connect lanes of two consecutive segments within the same link.
* **Turning path** is a path connecting specific lanes of two connected links.
* **Turning group** is a set of all turning paths that connect the same pair of links.
* **Turning conflicts** are overlapping points of two turning paths that have the same traffic phases. 
* **Poly-line** is a sequence of points defining the shape of road network constructs such as segments, lanes, links and turning paths.

In [Database Design's supply schema] (https://github.com/smart-fm/simmobility/wiki/Database-Design), showed that the table structures of road network. 
The definition of every attributes had described at [here] (https://docs.google.com/spreadsheets/d/15DkLGNyq31sgK4N_v6FrcHjbj8kOsyKBFTtfZnoYakI/edit#gid=0).

[google doc: Road Network] (https://drive.google.com/open?id=1u7zCu0ExZj97oPdfvoXif7iUwpJCp-0RLdSWlPprIXE)

# Loader