To run SimMobility Short-Term, the user should pass the following configuration files.
* **simulation.xml:** This file contains the settings for database and simulation runtime
* **simrun_ShortTerm.xml:** This file contains the settings for road network, simulation outputs and system configuration

## simulation.xml:
The user should supply the following settings in this file:
      
- Database connection information from where the network and agent data is loaded
- Login credentials for the database
- Simulation start time, end time and granularity
- Percentage of drivers using in-simulation travel time
- Strategy to add  new agents to workers
- Mutual exclusion (multi threading) method
- Driver behaviour file
          
The file is grouped into three tags:

### constructs:
The database connection and login credential settings are grouped under `constructs` tag.
``` xml
<constructs>
    <databases>
        ...
        ...
    </databases>
    <credentials>
        ...
        ...
    </credentials>
</constructs>
```

#### Database connections:
     
``` xml
<databases>      
     <database id="<user_defined_id>" dbtype="<type_of_database>"/>    
         <host value="<ip_address_value>"/>     
         <port value="<port_number>"/>    
         <dbname value="<name_of_the_database>"/>    
     </database>    
.       
.            
</databases>    
```   
The user can configure multiple database connections in this section.
   
#### Database login credentials:
The credentials can either be passed in plain-text or file-based formats.

##### plain-text:
``` xml
<credentials>      
     <plaintext-credential id="<user_defined_id>">    
         <username value="<user_name>"/>   
         <password value="<password>"/> 	 
     </plaintext-credential>      
.
.
.
</credentials> 
```        
##### file-based:
``` xml
<credentials>   
     <file-based-credential id="<user_defined_id>">    
          <file path="<path_of_the_file>"/>        
     </file-based-credential>        
</credentials>     
```       
      
The file-based credentials are loaded from a JSON file. It is possible to specify more than one file in a single configuration, in this case the simulator will use the first matching file.

The credential file format is as follows.  
``` JSON
{ 
    "username" : "<user_defined_name>",   
    "password" : "<password>",     
    "algorithm" : "<algorithm>"       
}  
```   
### simulation:

This section contains the settings for simulation start time, run time, warm up time, granularity (step size), strategy for assigning agents to workers and mutual exclusion method.

``` xml
<simulation>   
     <base_granularity value="100" units="ms"/>       
     <total_runtime value="20" units="minutes"/>      
     <total_warmup value="10" units="seconds"/>        
     <start_time value="10:00:00"/>     
     <workgroup_assignment value="roundrobin"/>       
     <mutex_enforcement strategy="buffered"/>           
     <auto_id_start value="0"/>        
</simulation> 
```
* `base_granularity`: The step size in which the total runtime is divided and processed. The granularity is filled in the `value` tag and unit is specified in `units` tag. The minimum step size is 100 ms (milli-seconds)
* `total_runtime`: Total runtime of the simulation. The runtime is filled in the 'value' tag and unit is specified in the `units` tag
* `total_warmup`: The total time at the start of the simulation where the statistics are not collected. Currently this feature is not available. The time is filled in the `value` tag and unit is specified in the `units` tag
* `start_time`: Start time of the simulation. It is given in **`HH:MM:SS`** format. The start time is specified in the `value` tag
* `in_simulation_travel_time_usage`: Specify the percentage of drivers that use the in-simulation travel time rather than the historical travel time. The drivers will be picked based on uniform distribution. The percentage is specified in the `value` tag
* `workgroup_assignment`: The mode in which the agents are assigned to different workers (threads). Currently SimMobility supports two modes.  
  1. `roundrobin`: Assigns the agents to workers in order 
  2. `smallest`: Assigns the agents to a worker which manages least number of agent at the given time. At the moment this mode doesn't offer better performance than `roundrobin` method  
  The option is filled in `value` tag
* `mutex_enforcement`: The method in which the mutual exclusion is handled to synchronise different workers (threads) at each time step. Currently SimMobility supports two modes.
  1. `buffered`: Variable values are changed locally (at agent level) and synchronized at the end of each time step  
  2. `locked`: Variables are guarded with a lock when making a change
 `buffered` gives better performance and it is the default option. The option in filled in `strategy` tag
* `auto_id_start`: Internally each agents created are given a id. The starting value of the id's should be filled in the `value` tag
         
### generic_props:
   This section contain the configuration to locate the driver behaviour file. Also, this section can be used by developers to quickly add configuration for testing new features
``` xml      
<generic_props>   
     <property key="driver_behaviour_file" value="data/driver_behavior_model/driver_param.xml"/>             
</generic_props>       
```   
           
The `driver_behaviour_file` parameter specifies the location of the file which holds the driver behaviour parameter settings. This file is explained in detail in the [Parameter] (https://github.com/smart-fm/simmobility/wiki/Short-Term-Parameters) section. 

## simrun_ShortTerm.xml:
The user should supply the following settings in this file:
- Database/File from which the network/tripchain(agent) is loaded
- The road network configuration
- The order in which the agents are loaded from each sources (database/file/...)
- Communication settings information
- Path for the road network schema files
- Configuration parameters specific to different controllers (bus/amod/fmod)
- List of workgroups (thread types) and their properties
- List of vehicle types and their properties
- Settings for different sensors (loop detectors/segment travel time) and its outputs

This file consists of multiple sections:

### db_proc_groups:

This section contains the configuration for loading the road network and trip chains (agent data) from the database. The user can define multiple road network/trip chain configurations
```
<db_proc_groups>          
     <proc_map id="simmobilitycity" format="aimsun" >   
       <mapping name="nodes" procedure="get_nodes()" />    
       <mapping name="links" procedure="get_links()" />          
       <mapping name="turning_groups" procedure="get_turning_groups()" />              
       <mapping name="turning_paths" procedure="get_turning_paths()" />            
       <mapping name="turning_polylines" procedure="get_turning_polylines()" />            
       <mapping name="turning_conflicts" procedure="get_turning_conflicts()" />            
       <mapping name="road_segments" procedure="get_road_segments()" />          
       <mapping name="segment_polylines" procedure="get_segment_polylines()" />        
       <mapping name="lanes" procedure="get_lanes()" />       
       <mapping name="lane_polylines" procedure="get_lane_polylines()" />        
       <mapping name="lane_connectors" procedure="get_lane_connectors()" />          
       <mapping name="bus_stops" procedure="get_bus_stops()" />      
       <mapping name="pt_bus_dispatch_freq" procedure="get_pt_bus_dispatch_freq()" />      
       <mapping name="pt_bus_routes" procedure="get_pt_bus_routes()" />      
       <mapping name="pt_bus_stops" procedure="get_pt_bus_stops()" />         
       <mapping name="erp_gantry_zone" procedure="get_erp_gantry_zone()" />          
       <mapping name="erp_section" procedure="get_erp_section()" />            
       <mapping name="erp_surcharge" procedure="get_erp_surcharge()" />       
       <mapping name="trip_chains" procedure="get_trip_chains()" />  
     </proc_map>         
     .        
     .        
     .             
</db_proc_groups>    
```      
   
### system:

This section contains configuration for different system properties.

#### aura_manager_impl:

The `aura_manager_impl` is used to specify the data structure used for aura manager. **`AuraManager`** is a SimMobility Short-Term component (spatial tree) which keeps track of the positions of agents during each frame tick.  
``` xml 
<aura_manager_impl value="packing-tree"/>
```

SimMobility currently supports the following options:
 1. rstar ([R* Tree](https://en.wikipedia.org/wiki/R*_tree))
 2. rdu (Used for benchmarking/research purposes)
 3. simtree ([SimTree](http://ares.lids.mit.edu/fm/documents/sim_tree.pdf))
 4. packing-tree ([R* Tree](http://www.boost.org/doc/libs/1_61_0/libs/geometry/doc/html/geometry/spatial_indexes/introduction.html) implementation from boost library which gives better performance) 

The default value is `rstar`. If the boost version installed is > 1.56, `packing-tree` option should be used to get better performance

#### load_agents:
The `load_agents` is used to specify the order in which the agents are loaded. 
 ``` xml
  <load_agents order="database,drivers"/>
 ```
Following are options which can be specified in a comma separated list.  
 1. `database`: Load the agents from database through `trip_chain` stored procedure specified in `proc_map` section
 2. `drivers`: Load the agents from files specified in `tripFiles` section

#### commsim:

CommSim is an interface between a network simulator set-up and SimMobility Short-Term. The network simulator is built with [ns-3](https://www.nsnam.org/) and android emulators.

``` xml
 <commsim enabled="false">
      <min_clients value="1"/>
      <io_threads value="2"/>
      <hold_tick value="500"/>
      <use_ns3 value="true"/>
 </commsim>
```
* `commsim`: The settings related to the CommSim is enclosed with in this tag. To enable/disable CommSim specify true/false in the `enabled` tag
* `min_clients`: Minimum number of clients (android emulators) required to be connected before the simulation begins
* `io_threads`: Number of threads (parallel processes) for reading from android emulators
* `hold_tick`: The offset tick where the minimum number of client is checked
* `use_ns3`: Option to enable/disable ns-3 for communication between android emulators and SimMobility. If the option is `false` the messages will be transferred instantly between emulators and SimMobility, otherwise there will be a latency involved (which is more realistic)

The _partitioning_solution_id_ is a property for SimMobility-MPI.  

#### network:

The `network` specifies the location from where the road network is loaded.

``` xml
  <network>
       <network_source value="database"/>
       <network_xml_file_input value=""/>
       <network_xml_file_output value=""/>
       <network_database database="<db_id_from_databases_section>" credentials="<cred_id_from_credentials_section>" proc_map="<proc_map_id_from_db_proc_groups_section>"/>
  </network>
```
* `network_source`: Specify whether the road network is loaded from `database` or `xml` in `value` tag
* `network_xml_file_input`: If the network is loaded from `xml`, specify the path of road network input file in the `value` tag
* `network_xml_file_output`: If the network is loaded from `xml`, specify the file path where the network output is written in the `value` tag
* `network_database`: If the network is loaded from `database`, specify the [database connection id](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#database-connections), [login credential id](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#database-login-credentials) and procedure mappings id in `database`, `credentials` and `proc_map` tags respectively
  
#### generic_props:

This section is defined to quickly add configuration for small features. 

``` xml
  <generic_props>
        <property key="<key_name>" value="<value>"/>
        ...
        ...
  </generic_props>
```
Following are the settings added in this section

* `buses_per_stop`: Number of buses that can be accommodated in a bus stop
* `intersection_driving_model`: Specify the driving-model used in non-signalized intersection. Currently SimMobility supports two models, `slot-based` and `conflict-based`  
   
   >NOTE: Both, `slot-based` and `conflict-based` require the stored procedures for turnings and conflicts. If these are not specified, there is no intersection driving behaviour i.e. vehicles collide with each other in the intersection

### workers:

This section contains the properties of different workgroups created in SimMobility. The settings are defined in the following format.

``` xml
   <<workgroup_name> count="<number_of_workers>" granularity="<step_size_of_workgroup>"/>
```

* `count`: Specify the number of workers (threads) in this tag
* `granularity`: Step size at which the workgroup is processed. This should be multiple of `base_granularity` defined in [simulation.xml](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#simulation)

``` xml
<workers>
     <person count="2" granularity="100 ms"/>
     <signal count="1" granularity="1 second"/>
     <intersection_manager count="0" granularity="500 ms"/>
     <communication count="0" granularity="100 ms"/>
</workers>
```
* `person`: Workgroup for processing person agents with roles (e.g. driver) and activities (e.g. wait)
* `signal`: Workgroup for processing traffic signals
* `intersection_manager`: Workgroup for processing intersection managers
* `communication`: Workgroup for processing communication simulator       

### vehicleTypes:
This user can define the types of vehicles to be used in the simulation. Following format should be used while defining the vehicles.
``` xml
<vehicleTypes>
     <vehicleType name="<vehicle_type_name>" length="<length_in_meters>" width="<width_in_meters>" capacity="<num_capacity>"/>
     ...
     ...
</vehicleTypes>
```
 
### tripFiles:

SimMobility users can input the trip chains through xml files; these input files should be specified in this section.

``` xml
<tripFiles>
    <tripFile name="<tripchains_name>" filename="<file_location>"/>
    ...
</tripFiles>
```
The trip chain files should be formatted as below:

```xml
<trips>  
    <trip>  
         <subTrip mode="<vehicle_type_name>" originNode="<origin_node_location>" destNode="<desitination_node_location>" time="<time_offset_in_ms_from_start_of_simulation>"/>
    </trip>
</trips>
```
### person_characteristics:

This section contains the bus boarding/alighting characteristics of persons in different age group.

``` xml
<person_characteristics>
     <person lowerAge="<from_age>" upperAge="<to_age>" lowerSecs="<min_time_taken>" upperSecs="<max_time_taken>"/>
     ...
</person_characteristics>
```
 The simulator takes a uniform distribution between `lowerSecs` and `upperSecs`, then assigns it as boarding/alighting time for the agents in `lowerAge` to `upperAge` age group.

### busController:

Settings related to bus controller are defined in this section.

``` xml
  <busController enabled="true" busline_control_type="headway_based"/>
```

* `enabled`: Enable/Disable the bus controller. If disabled buses will not be operated in simulation. If enabled, stored procedures `pt_bus_dispatch_freq`, `pt_bus_routes` and `pt_bus_stops` should be defined in the `proc_map` section
* `busline_control_type`: It is the control strategy for buses. This is used to control or avoid bus bunching where multiple buses were scheduled in same route around same time. Following are the options currently supported by SimMobility:  
   1. `headway_based`
   2. `evenheadway_based` 
   3. `hybrid_based`  
   4. `no_control`
  
  The value `headway_based` is commonly used as the consecutive buses of the same line maintain a specific headway, hence avoiding bus bunching.   

### path-set-config-file:

The configurations related to path choice/path set are defined in a separate configuration file. The path of this file is defined in this section    
``` xml 
 <path-set-config-file value=<file-path> />
```
### travel_time_update:

SimMobility uses historical travel time (link travel time) to compute the route choice during simulation. The average of time taken by vehicles crossing a link during the given interval is computed and stored in a file.

``` xml 
<travel_time_update interval= "300" alpha= "0.5" />
```
* `interval`: Travel time update interval. The unit is seconds
* `alpha`: Bias given to current simulation travel time vs the data already stored in database. The scale is from 0 to 1.

### loop-detector_counts:

Loop detectors are the sensors that are placed in every signalized intersection to count the vehicles crossing an intersection. Settings related to these sensors are defined in this section
``` xml
<loop-detector_counts frequency="900000" outputEnabled="true" file-name="VehicleCounts.csv"/>
```
* `frequency`: Interval at which the counter is reset. The unit is milli-seconds
* `outputEnabled`: If set `true`, the SimMobility will produce vehicle counts output for the signalized intersections
* `file-name`: File path where the output should be produced

### short-term_denisty-map:

This section contains the settings for measuring the road segment density (veh/km/lane)   
``` xml 
<short-term_density-map updateInterval="<user_defined_value>" outputEnabled="<true/false>" file-name="<file-path>"/>
```
* `updateInterval`: Interval at which the measurement is reset. The unit is milli-seconds
* `outputEnabled`: If set `true`, the SimMobility will produce the segment density outputs
* `file-name`: File path where the output should be produced

### amodcontroller:

Settings to enable/disable AMOD (Autonomous Mobility On Demand) module while running the simulation

``` xml
 <amodcontroller enabled="<true/false>"/>
```
### assignmentMatrix:

Settings related to assignment matrix generation is defined in this section

``` xml
<assignment_matrix enabled="<true/false>" file-name="<file_path>"/>
```
* `enabled`: Set `true` to generate assignment matrix, otherwise set `false`
* `file-name`: File path where the assignment matrix output to be generated

### od_travel_time:

SimMobility produces average travel time taken for a Origin-Destination pair. Settings related to this feature is defined in this section. The travel times are grouped based on the start time of the trip

``` xml
<od_travel_time enabled="<true/false>" file-name="<file_path>" interval="<time_interval_in_ms>"/>
```
* `enabled`: Set `true` to generate OD travel time, otherwise set `false`
* `file-name`: File path where the OD travel time output to be generated
* `interval`: Interval at which the average time is calculated. The unit is milli-seconds

### segment_travel_time

SimMobility produces average travel time taken for a vehicle to cross a road segment. Settings related to this feature is defined in this section

``` xml
<segment_travel_time enabled="<true/false>" file-name="<file_path>" interval="<time_interval_in_ms>"/>
```
* `enabled`: Set `true` to generate segment travel time, otherwise set `false`
* `file-name`: File path where the segment travel time output to be generated
* `interval`: Interval at which the average time is calculated. The unit is milli-seconds
