This configuration file corresponds to settings that are related to pathset generation and routechoice. The pathset section of the file can be enabled or disabled.   
`<pathset enabled = "true">`   
If it is set to true, SimMobility will include routechoice in its simulation. Otherwise, the shortest paths available will be chosen.    
`thread_pool size = "60"`   
_thread_pool_ denotes the number of threads that are to be created in order to generate pathsets.   
The following section corresponds to the configuration settings of pathsets related to private traffic.    
```
<private_pathset enabled="true" mode="normal">
      <od_source table="routechoice.pvtod_t"/>
      <bulk_generation_output_file name="pvt-pathset_t.csv" />
      <tables pathset_table="pvt_path" historical_traveltime="supply.link_travel_time" 
      default_traveltime = "supply.link_default_travel_time"/>
      <functions pathset="get_pvt_pathset" pathset_without_banned_area="get_path_set_woba"
      travel_time="upsert_realtime" />
      .
      .
```    

Similar to enabling or disabling the pathset section, the _private_pathset_ section can also be enabled or disabled. If enabled, routechoice will be included for private traffic. There are two values that are supported for _mode_. It is set to "normal" during the SimMobilityST or MT simulation. And it is set to "generation" while generating the pathsets. These pathsets are generated for origin destination pairs that are available in the table mentioned in _od_source_. The origin destination pairs are extracted from the day activity schedule that is produced as a result of SimMobilityMT pre-day model. The pathsets that are generated are produced in an output file that is specified in _bulk_generation_output_file_. This file is later fetched and the paths are pushed into the database manually. 
While the _mode_ is "normal", this file is used to make routechoice decisions. The _tables_ and _functions_ tags facilitate this by providing the necessary data. _pathset_table_ defines the table that stores the private traffic paths for various origin destination pairs. _historical_traveltime_ contains the feedback link travel times from previous simulations, whereas _default_traveltime_ contains the default link travel time values. The _functions_ are used to fetch values from the above mentioned tables.  
  
```
      <recursive_pathset_generation value="false"/>
      <reroute enabled="false" />
```   
  
 _recursive_pathset_generation_ is enabled when one needs to generate the pathsets to facilitate rerouting. This comes in handy when there is a disruption along his path during the simulation. In such a case, it is a hefty task to generate an alternative path as a part of the simulation. Hence, these alternative path choices from each node of the path to the destination node are generated during pathset generation which makes it easier for an agent to reroute during his simulation. If _reroute_ is enabled, the agents will be allowed to reroute during their simulation in case of any disruptions along his/her path.   
  
`<subtrip_travel_metrics_output enabled="true" file="subtrip_level_travel_metrics.csv" />`  
  
The _subtrip_travel_metrics_output_, if enabled produces an output file that gives subtrip level information for private traffic. The format of the file as follows.   
  
| PersonId | TripId | SubTripId | Origin | OriginTAZ | Destination | DestinationTAZ | Mode | StartTime | EndTime | TravelTime | TotalDistance | PttWT | PtWalk | CBDEntryNode | CBDExitNode | CBDEntryTime | CBDExitTime | CBDTravelTime | NonCBDTravelTime | CBDDistance | NonCBDDistance
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|    
     
```
    <utility_parameters>
          <bTTVOT value="-0.01373"/>
          <bCommonFactor value="1.0"/>
          <bLength value="-0.001025"/>
          <bHighway value="0.00052"/>
          <bCost value="0.0"/>
          <bSigInter value="-0.13"/>
          <bLeftTurns value="0.0"/>
          <bWork value="0.0"/>
          <bLeisure value="0.0"/>
          <highwayBias value="0.5"/>
          <minTravelTimeParam value="0.879"/>
          <minDistanceParam value="0.325"/>
          <minSignalParam value="0.256"/>
          <maxHighwayParam value="0.422"/>
    </utility_parameters>
```
_utility_parameters_ are the various parameters that are used in routechoice.   
   
```
   <path_generators max_segment_speed="2639"> <!--in cm/s--> <!-- 2639cm/s = 95km/hr -->
       <k_shortest_path level="5" />
       <link_elimination types="default,highway" />                         
       <random_perturbation modes="time" iterations="50" uniform_range="1,100" /> 
   </path_generators>
</private_pathset>
```
whereas _path_generators_ are parameters that are used in pathset generation.  
   
```
<public_pathset enabled="true" mode="normal"> <!-- "normal" and "generation" modes are supported -->
     <od_source table="routechoice.pt_od"/>  
     <bulk_generation_output_file name="pt-pathset.csv" />
     <pathset_generation_algorithms> 
	<k_shortest_path level="10" />
	<simulation_approach iterations="10"/> 
     </pathset_generation_algorithms>
     <model_scripts path="scripts/lua/mid/behavior-models/" format="lua">
	<script name="logit" file="logit.lua"/> <!--The main logit code for multinomial and nested logit models-->
	<script name="ptrc" file="ptrc.lua"/> <!--public transit route choice -->
     </model_scripts>
</public_pathset>  
```
    
Similar to configuration settings that pertain to private traffic, _public_pathset_ section holds configuration settings that are related to public traffic. This section can also be enabled or disabled. If enabled, routechoice will be included for public traffic. There are two values that are supported for _mode_. It is set to "normal" during the SimMobilityST or MT simulation. And it is set to "generation" while generating the pathsets. These pathsets are generated for origin destination pairs that are available in the table mentioned in _od_source_. The origin destination pairs are extracted from the day activity schedule that is produced as a result of SimMobilityMT pre-day model. The pathsets that are generated are produced in an output file that is specified in _bulk_generation_output_file_. This file is later fetched and the paths are pushed into the database manually. _pathset_generation_algorithms_ holds the parameters that are used in pathset generation of public traffic. The _model_scripts_ section specifies the lua files that are the modelling scripts related to public transit route choice. 
  