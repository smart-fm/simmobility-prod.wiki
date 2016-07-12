# Road Network
The building blocks of SimMobility road network are described below.  
* **Links** are contiguous stretches of uni-directional roads
* **Nodes** are the end points of links
* **Segments** are sub-divisions of a link. These are typically based on changes in the link geometry, such as change in the number of lanes.
* **Lanes** are a part of segments that are designated for use by a single line of vehicles
* **Connectors** connect lanes of two consecutive segments within the same link
* **Turning path** is a path connecting specific lanes of two connected links
* **Turning group** is a set of all turning paths that connect the same pair of links
* **Turning conflicts** are points at which two turning paths overlap each other 
* **Poly-line** is a sequence of points defining the shape of road network constructs such as segments, lanes, links and turning paths

<a href="images/SimMobility_DB_Design.jpg"><img src="images/SimMobility_DB_Design.jpg"  height="200" width="300" ></a>

The SimMobility road network is structured in a hierarchical manner. This hierarchy is described [here](https://drive.google.com/open?id=1wTrVowOPKkk7392Ds9O6OrCRd8tZ1wVusZW5d5_XAoQ).  

# Loader