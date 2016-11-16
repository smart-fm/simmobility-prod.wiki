## Public Transit Implementation in SimMobility Short-term
SimMobility mid-term provides the trip-chains containing the origin, destination and the mode of transport to SimMobility short-term. The persons marked with mode of transport as `BusTravel` or `MRT` or `PT` will use public transportation to complete their trips. The persons may choose any of the available public transportation options based on the current network situation. 

### System Initialization
1. Load the road network and the public transit network. 
2. Load the bus schedule and bus route information from the database. This information is used by the `BusController` to assign the bus routes to drivers and dispatch them as per the given schedule.
3. Load the trips chains from the database or the XML file (based on the [configuration](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#load_agents)). 
4. Generate the person objects corresponding to the loaded trip-chains. 
5. Perform public-transit route choice for person objects that have the mode of transport as `PT`, `BusTravel` or `MRT` and generate detailed sub-trips.

### System Behaviour
The agent's behaviour is governed by its role. This behaviour is carried out during every frame tick. The responsibilities of the different roles (relevant to Public transit) are detailed below.

####Pedestrian
1. A person takes up this role on the way to the public transit stops, such as `BusStop` or `TrainStop`, or from the stops to the final destination.
2. Currently, the pedestrian model is rudimentary. The pedestrian covers the straight line distance to the destination at a constant speed defined in the [configuration file](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#person_characteristics).
3. Once the destination is reached the person changes to the next role.

####WaitBusActivity
1. A person takes up this role while waiting for a bus at the bus stop.