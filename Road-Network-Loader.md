The road network is a fundamental input to SimMobility. It is required by both, the mid-term and the short-term simulators and as a result, the _NetworkLoader_ alongwith the _RoadNetwork_ is a shared component.

## RoadNetwork
The SimMobililty road network is made up of multiple components. Details about these can be found [here](https://github.com/smart-fm/simmobility/wiki/SimMobility-road-network). The RoadNetwork class allows us to bring together these components under one roof. It holds containers (maps) for each of the components of the road network, and provides methods to allow addition of the created objects into the respective containers. The main responsibility of this class is to allow easy access to these components when required. As there can be only one road network in use during a simulation, this class is a _singleton_.

## NetworkLoader
The NetworkLoader class, as the name suggests, is responsible for loading the SimMobility road network. It is a also a _singleton_. It is the only class with write access to the instance of the RoadNetwork class.  
The public method `loadNetwork(const string, const map<string, string>)` connects to the database using the given connection string and loads the individual components of the network using the map of stored procedures defined in the configuration files.  
The network loading process is explained in the below sequence diagram  

<a href="images/SeqDiagram_NetworkLoading.png"><img src="SeqDiagram_NetworkLoading.png" height="1898" width="766"></a>