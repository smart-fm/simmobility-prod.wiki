In the real world, when a traveller wants to commute by public transit to his trip destination, he does not plan his route on the road network. He plans in-terms of which bus-line or train-line he needs to take, which stop or station he must board and alight and where he may need to transfer. In other words, a public transit path is not sequence of roads that starts at an origin location and leads to the destination. It is the sequence of access trip, public transit trip, transfers and egress trip. Apparently, [pathsets] (https://github.com/smart-fm/simmobility/wiki/Route-choice:-public-transit-and-private#pathsets) for public transit route choice cannot be generated from the road network graph. We need a different kind of graph for finding public transit paths which correctly realizes the concept. In SimMobility, we have modelled such a public transit (PT) graph.

## PT graph
A [graph] (https://en.wikipedia.org/wiki/Graph_(discrete_mathematics)) (in mathematical terms) contains a set of _vertices_ and a set of _edges_ connecting pairs of those vertices.  

In our SimMobility PT graph, the **vertex set** consists of 
* nodes from the [road network] (https://github.com/smart-fm/simmobility/wiki/SimMobility-road-network)
* bus stops in the network
* train stations in the network.   

The **edge set** which connects pairs of these vertices can be categorized into 3 edge types
* **bus edge:** If a bus-line serves bus-stop _a_ and then eventually bus-stop _b_, there is an edge (a,b) in the edge set representing this bus-line service
* **train edge:** If a train-line serves station _c_ and then eventually station _c_, there is an edge (c,d) in the edge set representing this train-line
* **walk edge:** There is a walk edge connecting each node vertex to each bus-stop or train-stop vertex (and vice-versa) if the distance between the node and the PT stop is "walkable". These walk edges would represent the access and egress trips of PT paths. Similarly, there is a walk edge between every pair of PT (bus or train) stops that are at a "walkable" distance from one-another. These walk edges would represent the walk-transfers between those stops.   

The full details of how the graph is constructed is explained [here] (https://github.com/smart-fm/simmobility/wiki/Public-Route-Choice-modeling). We have a [program] (https://drive.google.com/folderview?id=0B3DGIMFTIkyOYTkzMlA3U0NNRlk&usp=sharing), written in [R] (https://www.r-project.org/), to build this PT graph. This page explains the inputs and outputs of the program and the steps to run this program. 

## inputs
The R program takes 5 CSV files as inputs.
### 1. SimMobility nodes 
**File name:** P_nodes_<ddmmmyy>.csv   
This file gives the node ids and gps co-ordinates of all nodes in the the road network. Sometimes, it so happens that the node-ids and the PT-stop codes have the same value. To avoid confusion, we prefix node ids with the string "N_". Vertex type (stopType) value of 0 is assigned to all nodes in this file. 

### 2. Bus stops
**File name:** SimM_bus_stops_<ddmmmyy>.csv   
This file lists the stop codes, stop names and gps co-ordinates of all bus stops in the network being simulated. Vertex type  alue of 1 is assigned to all stops in this file. 

### 3. Stop sequences for bus lines
**File name:** bus_journeytime_<ddmmmyy>.csv   
For every bus line that is simulated, this file specifies the bus line id, trip id of the bus line (at least 1 trip must be specified for each bus line), stop sequence numbers, stop codes and arrival times at the stops for each stop for each bus line. The arrival times at each stop for a given trip of a bus line is used to estimate the (initial default) travel time between stops. 

### 4. Train stations
**File name:** SimM_RTS_stops_<ddmmmyy>.csv  
This file lists the station codes, station names and gps co-ordinates of all train stops in the rail network being simulated. In case of interchanges, the code for each platform for train lines that meet at this interchange is specified (with a "/" separator). For example, The stop code for Dhoby Ghaut station in Singapore, where CC, NE and NS train lines meet, is specified as "CC1/NE6/NS24". Vertex type value of 2 is assigned to all stops in this file. 

### 5. Stop sequences for train lines
**File name:** weekday_train_seq_<ddmmmyy>.csv  
Similar to the stop sequence file for bus lines, this file lists the train line id, trip id, station sequence numbers, station codes and arrival times at the stops for each railway station for each train line. 

## outputs

## steps to build PT graph
