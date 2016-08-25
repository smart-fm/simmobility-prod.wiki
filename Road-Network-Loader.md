The road network is a fundamental input to SimMobility. It is required by both, the mid-term and the short-term simulators and as a result, the _NetworkLoader_ alongwith the _RoadNetwork_ is a shared component.

## RoadNetwork
The SimMobililty road network is made up of multiple components. Details about these can be found [here](https://github.com/smart-fm/simmobility/wiki/SimMobility-road-network). The RoadNetwork class allows us to bring together these components under one roof. It holds containers (maps) for each of the components of the road network, and provides methods to allow addition of the created objects into the respective containers. The main responsibility of this class is to allow easy access to these components when required. As there can be only one road network in use during a simulation, this class is a _singleton_.

## NetworkLoader
