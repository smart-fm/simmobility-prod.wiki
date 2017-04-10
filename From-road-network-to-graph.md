Our road [network](SimMobility-road-network) cannot be considered a graph. Indeed, in a graph, if the _toVertex_ of an edge is the _fromVertex_ of another edge, we assume it is possible to go from the first edge to the other. On the contrary, there may be cases in which the _toNode_ of a link is the _fromNode_ of another link, but it is not possible to go from one to the other if there is no turning path between them. As a consequence, given that we want to use standard path computation techniques, which are available in graph theory literature, we have to first convert our road network in a graph. This is done in `A_StarShortestPathImpl::initLinkDrivingNetwork(..)`.

First, we map each road network Node to a set of graph vertices. To this aim, for each road link, we add one graph vertex corresponding to its fromNode and one graph vertex corresponding to its toNode. We call these vertices _fromVertex_ and _toVertex_ of the road link, respectively. Note that, by doing so, if a road node has _O_ outgoing links and _I_ incoming links, the vertices corresponding to it will be _O+I_.
(IS IT REALLY LIKE THIS? DO WE REALLY NEED ALL THOSE VERTICES? IT SEEMS TO ME THAT WE NEED WAY LESS!)

Then, we map each network link to a graph edge. To this aim, we draw an edge between the fromEdge and the 

