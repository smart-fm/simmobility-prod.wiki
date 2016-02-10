This configuration file corresponds to settings that are related to pathset generation and routechoice. The pathset section of the file can be enabled as disabled.   
`<pathset enabled = "true">`   
If it is set to true, SimMobility will include routechoice in its simulation. Otherwise, the shortest paths available will be chosen. (Note that this is applicable only for short-term as it is mandatory to use routechoice in mid-term)   
`thread_pool size = "60"`   
_thread_pool_ denotes that number of threads that are to be created in order to generate pathsets.   
The following section corresponds to pathsets of private traffic.    
```
<private_pathset enabled="true" mode="normal">
      <od_source table="routechoice.pvtod_t"/>
      <bulk_generation_output_file name="pvt-pathset_t.csv" />
      <tables pathset_table="pvt_path" historical_traveltime="supply.link_travel_time" 
      default_traveltime = "supply.link_default_travel_time"/>
      <functions pathset="get_pvt_pathset" pathset_without_banned_area="get_path_set_woba"
      travel_time="upsert_realtime" />
      <recursive_pathset_generation value="false"/>
      <reroute enabled="false" />
      <subtrip_travel_metrics_output enabled="true" file="subtrip_level_travel_metrics.csv" />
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
      <path_generators max_segment_speed="2639"> <!--in cm/s--> <!-- 2639cm/s = 95km/hr -->
          <k_shortest_path level="5" />
          <link_elimination types="default,highway" />                         
          <random_perturbation modes="time" iterations="50" uniform_range="1,100" /> 
      </path_generators>
</private_pathset>
```    

Similar to enabling or disabling the pathset section, the _private_pathset_ section can also be enabled or disabled. If enabled, routechoice will be included for private traffic. There are two values that are supported for _mode_. It is set to "normal" during the SimMobilityST or MT simulation. And it is set to "generation" while generating the pathsets. These pathsets are generated for origin destination pairs that are available in the table mentioned in _od_source_. The origin destination pairs are extracted from the day activity schedule that is produced as a result of SimMobilityMT pre-day model. The pathsets that are generated are produced in an output file that is specified in _bulk_generation_output_file_. This file is later fetched and pushed into the database manually. 
While the _mode_ is "normal", this file is used to make routechoice decisions. The _tables_ and _functions_ tags facilitate this by providing the necessary data. _pathset_table_ defines the table that stores the private traffic paths for various origin destination pairs. _historical_traveltime_ contains the feedback link travel times from previous simulations, whereas _default_traveltime_ contains the default link travel time values. The _functions_ are used to fetch values from the above mentioned tables.  