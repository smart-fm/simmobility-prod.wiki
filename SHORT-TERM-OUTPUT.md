The following are the outputs of short-term:   
- out.txt - Actual movement trajectories to be simulated. This file is used to visualize the simulation. The informations in out.txt as the following:
  * Role. *Roles: Car, Bus Driver.*
  * Frame_no. *The number of frame interval.* 
  * agent_id.
  * X_pos, Y_pos. *The location of vehicles.* 
  * angle. *The angle of the vehicle, units in degree.*
  * vehicle's length. 
  * vehicle's width.
  * Current waypoints. For private vehicles and taxi, it included information of vehicle name, speed (meters/seconds) acceleration (meters/seconds). For buses, current waypoint information includes no. of passengers, bus line id. 
  * debug information.

<br>
The following are the configurable outputs:    
####VehicleCounts.csv
***   
The number of vehicles counted by every loop detector, accumulated over the specified period of time (in milliseconds). This file can be generated or not by enabling or disabling _loop-detector_counts_ in the _simrun_ShortTerm.xml_ file respectively. Sample of this section is as follows.         
`<loop-detector_counts frequency= <user_defined_value> outputEnabled= "false" file-name= <file-path> />`   
If _outputEnabled_ is set to false, the file will not be generated. If it is set to true, loop detector counts will be output to the file that is mentioned in the _file-name_ path. The generated output file format is given below:

| TimeStep | IntersectionId | SegmentId | LaneId | VehicleCount | 
|---|---|---|---|---|    
*  TimeStep: *Loop detector count freqeuncy, units in millisecond.*
*  IntersectionId: *Traffic signal id.*
*  VehicleCount: *The count of vehicles per lane.*

        
####DensityMap.csv   
*** 
The density of vehicles at every road segment is updated in the file at the end of update interval. This file can be generated or not by enabling or disabling _short-term_density-map_ in the _simrun_ShortTerm.xml_ file respectively. Sample of this section is as follows.   
`<short-term_density-map updateInterval= <user_defined_value> outputEnabled="true" file-name=<file-path> />`           
If _outputEnabled_ is set to false, the file will not be generated. If it is set to true, vehicle density will be output to the file that is mentioned in the _file-name_ path. The generated output file format is given below:

| CurrentTick | SegmentId | Density |   
|---|---|---|      
*  CurrentTick: *Interval of recordings road density, no units.* 
*  Density: *No. of vechiles per lane per kilometer.*

   
####Link_Travel_Time.csv 
***
The amount of time a vehicle takes to travel a specific link at a certain point of time is updated in this file. The time step for which this file should be updated is mentioned in _travel_time_update_ in the _simrun_ShortTerm.xml_ file as follows.  
`<travel_time_update interval= "300" alpha= "0.5" />`  
The file that is generated is later used to update the link_travel_time table in supply schema of the database. These simulated travel time information is fed back into the network as an input. The generated output file format is given below:

| LinkId | DownstreamLinkId | StartTime | EndTime | TravelTime | 
|---|---|---|---|---|        
*  TravelTime: *The travel time of the link in seconds.*