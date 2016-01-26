SimMobilityST requires the following inputs:

- Road network of the area that is to be simulated
- The traveler trip chain information of the agents in the simulation
- The driver characteristics (e.g., aggressiveness, planning capabilities, look-ahead distance, reaction time etc)
- The pathsets that are generated as a part of the Mid-term model

These main inputs are supplied to SimMobilityST through a series of configuration files as follows.

Road Network:

The Network Database contains the physical representation of the network. The network in SimMobilityST is composed of a road network layer, a pedestrian layer and a public transportation layer. The network layer, in turn, is composed of Nodes and Links, with Segments, Poly-lines and Lanes, the public transportation layer with bus stops, bus routes etc. This network is supplied as an input to the simulation through the file **simrun_ShortTerm.xml** either as a database or as files. 

The section _network_ in the simrun_ShortTerm.xml file specifies how the network is supplied to the simulation.