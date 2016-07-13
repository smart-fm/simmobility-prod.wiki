The configuration settings for the Short-term simulator are are provided using 2 XML files:   
* **simulation.xml** This file contains the configuration settings that are common across the the Mid-term and the Short-term simulators  
* **simrun_ShortTerm.xml** This file contains the configuration settings that are specific to the Short-term simulator  

## **simulation.xml:**  
The simulation.xml file determines the  
      
- Database connection information required for loading network and agent data        
- Login credential information to be used for the database connections       
- Simulation start time, end time and step size         
- Strategy for adding new agents to workers      
- Method to enforce mutual exclusion       
          
Sections from a sample simulation.xml file are shown below.      
      
The first section consists of the various database connection information in the following format.     
     
```
<databases>      
     <database id = <user_defined_id> dbtype=<type_of_database> />    
     <host value = <ip_address_value> />     
     <port value = <port_id> />    
     <dbname value = <name_of_the_database> />    
     </database>    
.       
.            
</databases>    
```   
      
This section is followed by the log in credential information that are required to establish connections to the above mentioned databases. The credential information can either be plain-text or file-based or possibly even signed. The plain-text credential format is as follows.    
      
```
<credentials>      
     <plaintext-credential id = <user_defined_id> >    
     <username value = <user_name> />   
     <password value = <password> /> 	 
     </plaintext-credential id>      
.
.
.
</credentials> 
```        
   
If the credentials are mentioned as file-based, the following format is used.            
     
```
<credentials>   
     <file-based-credential id = <user_defined_id> >    
     <file path = <path_of _the_file> />        
     </file-based-credential id>        
</credentials>     
```       
      
These credentials are loaded from a JSON file with its own special format. It is possible to list more than one file and in that case, the parser will consider the first matching credential information.     
The credential file format is as follows.  
```      
{   
	“username” : <user_defined_name>,   
	“password” : <password>,     
	“algorithm” : <algorithm>       
}       
```   
        
The next section contains the information that are related to simulation settings. The start_time and total_runtime determines the overall interval for which traffic is being simulated. The base granularity dictates the smallest unit of time by which the simulation proceeds. The workgroup_assignment specifies the strategy in which the new agents are added are to the workers. If it is specified as “roundrobin”, the agents are assigned to the worker in order. If it is specified as “smallest”, the agent is assigned to the worker with the smallest agent count. The parameters mutex_enforcement and auto_start_id are optional. They specify how we enforce mutual exclusion and at what value we start counting for automatically generated agent ids respectively. Sample format of this section is as follows.      
        
```
<simulation>   
     <base granularity value = “100” units = “ms”/>       
     <total_runtime value = “20” units = “minutes”/>      
     <total_warmup value = “10” units = “seconds”/>        
     <start_time value = “10:00:00”/>     
     <workgroup_assignment value="roundrobin"/>       
     <mutex_enforcement strategy="buffered"/>           
     <auto_id_start value="0"/>        
</simulation> 
```            
         
The final section specifies the files of interest for the simulation. 
   
```           
<generic_props>   
     <property key="driver_behaviour_file" value="data/driver_behavior_model/driver_param.xml"/>             
</generic_props>       
```   
           
The driver_behaviour_file parameter specifies the location of the file which holds the driver behaviour parameter information. This file is explained in detail in the [Parameter] (https://github.com/smart-fm/simmobility/wiki/Short-Term-Parameters) section. 

## **simrun_ShortTerm.xml**
The simrun_ShortTerm.xml determines the

- Database or file from which the network is to be loaded.
- The storedProcedures through which the various components of the network is to be loaded.
- The order in which the agents are to be loaded into the simulation.
- Communication settings information
- Path of road network schema files
- Configuration parameters specific to buses
- List of all worker types and their properties
- Database or file from which the tripchain are to be loaded
- Vehicle and person characteristics settings
- Information on output files to be generated

The first section of the file contains the groupings of the stored procedures that are used to load various components of the network into the simulation.   
   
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
   
Following is the system section where all the system properties are configured.    
   
The _aura_manager_impl_ specifies the method in which the aura manager is implemented. Aura manager in SimMobilityST is a spatial tree which keeps track of the positions of various agents across ticks. The method in which this spatial tree is implemented is mentioned in _aura_manager_impl_. The values it can take include packing-tree, rstar, rdu, the default value being rstar. However, the recommended value is _packing-tree_ as it provides a much faster implementation of the spatial tree.    
_**Note: packing-tree requires a BOOST version of 1.56 or higher**_
          
`<aura_manager_impl value="packing-tree"/>`     
   
The _load_agents_ is used to specify the order in which the agents are to be loaded into the simulation. If the value is set to “database” as `<load_agents order = “database”>`, the agents will be loaded from the database based on the stored procedure specified in the proc_map _trip_chains_ pertaining to the network. If the value is set to “drivers” as the following format, 
`<load_agents order = “drivers”>`, the agents will be loaded from the files that are specified in _tripFiles_. The trip-chain files can be specified in the following format.  
   
```    
<tripFiles>     
     <tripFile name = “CarTrips” fileName = <file-path> />         
     <tripFile name = “TruckTrips” fileName = <file-path> />         
</tripFiles>  
```         

The _commsim_ section defines the communication settings. If _commsim_ is disabled, the Broker is never added; Hence, no communication activities take place. (*Explanation*)

The _partitioning_solution_id_ is a property for SimMobility-MPI.  
   
The network section helps in determining whether the network is supplied to the simulation through database or files. In order to supply the network through database, the _network_source_value_ should be specified as "database". In this case, it is mandatory to give information on the source and log in credentials for the database in the _network_database_ where _database_ specifies the database id and _credentials_ specifies the credential id. Sample of this section is as follows.   

``` 
<network>   
   < network_source value= "database" />   
   < network_database database= <database_id> credentials= <credential_id> proc_map=simmobilitycity />         
</network>   
```     
      
This is used to establish connection with the database that is holding the network data. The database and credential information can be configured in the simulation.xml file. _proc_map_ specifies the group of stored procedures (from _db_proc_groups_ as shown above) that are to be executed in order to load the various components of the network into the simulation.   
   
If the network is to be supplied through files, the _network_source_value_ should be specified as "xml" and the paths for the input and output file should be given in _network_xml_file_input_ and _network_xml_file_output_ respectively in the following format.   

```       
<network>    
     < network_source value= "xml" />   
     < network_xml_file_input value= <file_path> />    
     < network_xml_file_output value= <file_path> />         
</network>   
```     
  
The _generic_props_ section includes some of the generic properties that are related to short-term. 
The key _buses_per_stop_ is used to specify the number of buses a bus stop can accommodate. Since we don't have this data currently, we are using it as a generic property.
The key _intersection_driving_model_ specifies the short-term driving model at intersections that do not have signals. The valid models are "slot-based", "conflict-based" among which "conflict-based" is default. It is important to specify the stored procedures for turnings and conflicts in both the models. If these are not specified, the vehicles tend to collide with each other at the intersections.   

The _workers_ section holds the properties of the worker threads. Sample of this section is as follows.  
```
<workers>
     <person count="2" granularity="100 ms"/>
     <signal count="1" granularity="1 second"/>
     <intersection_manager count="0" granularity="500 ms"/>
     <communication count="0" granularity="100 ms"/>
</workers>
```
_person_ is for the person agents with roles, _signal_ is for traffic signals, _intersection_manager_ is for intersection managers and _communication_ is for the communication simulator. The granularity of each component must be a multiple of the "base" granularity that is mentioned in _base_granularity_ in simulation.xml file.    
            
The _vehicleTypes_ section has information on length, width and capacity properties for various types of vehicles. Sample of this section is as follows.      
```
<vehicleTypes>
     <vehicleType name="Car" length="4.0" width="2.0" capacity="4"/>
     <vehicleType name="Truck" length="6.0" width="2.0" capacity="8"/>        
</vehicleTypes>
```
 
The _person_characteristics_ section has information on characteristics of people. Sample of this section is as follows.    
```
<person_characteristics>
     <person lowerAge="20" upperAge="30" lowerSecs="3" upperSecs="7"/>
     <person lowerAge="30" upperAge="40" lowerSecs="4" upperSecs="8"/>
     <person lowerAge="40" upperAge="50" lowerSecs="5" upperSecs="9"/>
     <person lowerAge="50" upperAge="60" lowerSecs="6" upperSecs="10"/>
</person_characteristics>
```

In order to enable buses in the simulation, the _busController_ should be enabled. Also it is important to make sure that the stored procedures pertaining to bus dispatch frequency, bus routes, bus stops are provided. The _busline_control_type_ is a control strategy for buses. This is used to control or avoid bus bunching where a group of two or more buses, which were scheduled to be evenly spaced running along the same route, instead running in the same location at the same time. The format is as follows.      
`<property key="busline_control_type" value="headway_based" />`       
It can take values such as "headway_based", "evenheadway_based", "hybrid_based", or (default) "no_control". The value "headway_based" is commonly used as the consecutive buses of the same line maintain a specific headway, hence avoiding bus bunching.   
   
The generated pathsets which are an input are passed to SimMobilityST through pathset_config.xml file. The path of this file is specified in _path-set-config-file_ in simrun_ShortTerm.xml as follows.     
`<path-set-config-file value=<file-path> />`       
This file is explained in detail in (**) section.   
   
The _travel_time_update_ specifies the time interval for which the output file link_travel_time will be updated.  
`<travel_time_update interval= "300" alpha= "0.5" />`     
   
The _loop-detector_counts_, if enabled, outputs the vehicles counted by every loop detector, accumulated over the given period of time (in milliseconds) into VehicleCounts.csv file.  
`<loop-detector_counts frequency= <user_defined_value> outputEnabled= "false" file-name= <file-path> />`   
  
The _short-term_density-map_, if enabled. outputs the density of vehicles at every road segment at the end of update interval (in milliseconds).   
`<short-term_density-map updateInterval= <user_defined_value> outputEnabled="true" file-name=<file-path> />`           
