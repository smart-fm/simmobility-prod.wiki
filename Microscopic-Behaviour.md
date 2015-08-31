==Public Transit Implementation in SimMobility Short Term==
SimMobility agents in the microscopic level will have their trip chains, which are generated in the mesoscopic level. So the agent’s origin, destination & the modes are already defined before the simulation starts. But the agents can change their decision during the simulation as per the network situation. Also agents have to choose a particular transit lines when there are multiple transit lines available for their origin-destination. This kind of decision for the passenger will be implemented in the short-term simulator.
Public Transit vehicle movement will also be implemented in detail in the Microscopic level. Public Transit driver’s movement at the bus stop & near the bus stop will be different from private car driver. 

<br>Dwell Time will be calculated based on agent’s characteristics.

<br>Detail behavior is described in the below section.

All the simulation data loaded from database or xml file, these simulation data include persons with a given trip chain, bus controller which is in charge of dispatching buses at interval with route map information on which all pedestrian and drivers travel. The detail description as followings:
=== System Initialization === 
<br>1.	Load trip chains from database or XML file, these information will be used to generate active person objects which will perform simulation tasks including movement and behavior calculation.
<br><br>2.	Load route map from database or XML file, this information will be used to generate global route graph including links, road segments, lanes, nodes, so that all active objects will travel on this global route graph.
<br><br>3.	Load bus frequency and bus routes information from database by the stored procedures named ‘get_bus_schedule’ and ‘get_pt_bus_routes’, these information will be stored in bus controller object which will dispatch buses at interval and at the same time assign a bus route information to each bus driver. 

=== Update Internal Status ===
Each agent will update its internal status during each frame tick, different agent will perform different calculation as follows:
<br>'''Person Agent:''' it will take different role which will perform different tasks,  currently five roles exist as pedestrian, car driver, bus driver, passenger, waiting activity
<br><br>a.	The agent with bus driver role will mainly perform the following tasks:
<br>i.	The bus driver will drive bus on the route map following by bus trip information. 
<br>ii.	The bus driver will stop at bus stops and calculate bus occupancy then allow passengers boarding and alighting operation.
<br>iii.	The bus driver will perform movement behavior when he drives the bus on the road (same as car driver line car following or lane changing).
<br>iv.	Inform Bus controller on reaching the bus stop.

<br><br>b.	The agent with waiting bus activity will perform the following tasks:
<br>i.	Wait for the desired bus
<br>ii.	Query for the next bus information
<br>iii.	Calculate the waiting time and evaluate the rest of the trip based on the information received
<br>iv.	Form a queue sorted by the arrival time

<br><br>c.	The agent with passenger role will mainly perform the following task:
<br>i.	Boarding the bus.
<br>ii.	Alighting from the bus

<br><br>d.	The agent with pedestrian role will perform the following tasks:
i.	The pedestrian will walk on the side-walk.
ii.	The pedestrian will walk on the zebra-crossing.
iii.	The pedestrian will walk to a given bus stop if he wants to take bus during his next trip.


<br><br>'''Bus Controller Agent''': it will perform the following tasks:
e.	Dispatch buses at interval followed by buses frequency information.
f.	Assign a bus trip to each bus driver so that the driver will know the concrete route when he drive the bus.
g.	Collection buses stopping at each bus stop so that those historical data can be used to other statistics calculation.
h.	Perform holding strategy calculation and provide holding time when bus drivers request this information.

<br><br>'''Traffic Signal Agent''': it will perform traffic control tasks. 


[[File:Bus_Driver_Travel.png]]
[[File:Bus_driver_Travel_1.png]]
[[File:Person_Travel.png]]
[[File:Person_Travel_1.png]]



==Traveler & Operator Interaction Behavior==
===Passenger boarding & alighting activity (micro)===
<br>
The interaction between Person and their different role during their travel by bus, Bus driver, Bus Controller & the Bus Stop is shown in the following sequence diagram. Each of the role will  carry out different tasks which described in the next section. In the microscopic level passenger boarding & alighting time varies based on agent’s characteristics. Each agent will need different time based on their age, whether able or disable, payment method etc.
<br>


[[File:Micro_Boarding_Alighting.png]]