**Simulation.xml:**  
***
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
      
This section is followed by the log in credential information that are required to establish connections to the above mentioned databases. The credential information can either be plaintext or file-based or possibly even signed. The plaintext credential format is as follows.    
      
```
<credentials>      
<plaintext-credential id = <user_defined_id> >    
<username value = <user_name> />   
<password value = <password> /> 	 
</plaintext-credential id>      
.`      
.`    
.`      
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
<base granularity value = “5” units = “seconds”/>       
<total_runtime value = “9” units = “minutes”/>      
<total_warmup value = “10” units = “seconds”/>        
<start_time value = “10:00:00”/>     
<workgroup_assignment value="roundrobin"/>       
<mutex_enforcement strategy="buffered"/>           
<auto_id_start value="0"/>        
</simulation> 
```   
    
**Simulation.xml:**  
***   
This is one of the main configuration files to run SimMobilityMT. The simrun_MidTerm.xml determines the
- Database or file from which the network is to be loaded
- The storedProcedures through which the various components of the network is to be loaded 
- Specific configuration parameters that correspond to SimMobilityMT's pre-day and within-day models
   
The first section of the file contains the groupings of the stored procedures that are used to load various components of the network into the simulation.   
   
```
<db_proc_groups>
      <proc_map id="withinday" format="aimsun">
            <mapping name="nodes" procedure="get_singapore_nodes()"/>
            <mapping name="links" procedure="get_singapore_links()"/>
            <mapping name="turning_groups" procedure="get_singapore_turning_groups()"/>
            <mapping name="turning_paths" procedure="get_singapore_turning_paths()"/>
            <mapping name="turning_polylines" procedure="get_singapore_turning_polylines()"/>
            <mapping name="turning_conflicts" procedure="get_singapore_turning_conflicts()"/>
            <mapping name="road_segments" procedure="get_singapore_road_segments()"/>
            <mapping name="segment_polylines" procedure="get_singapore_segment_polylines()"/>
            <mapping name="lanes" procedure="get_singapore_lanes()"/>
            <mapping name="lane_polylines" procedure="get_singapore_lane_polylines()"/>
            <mapping name="lane_connectors" procedure="get_singapore_lane_connectors()"/>
            <mapping name="bus_stops" procedure="get_singapore_bus_stops()"/>
            <mapping name="pt_bus_dispatch_freq" procedure="get_pt_bus_frequency()"/>
            <mapping name="pt_bus_routes" procedure="get_pt_bus_routes()"/>
            <mapping name="pt_bus_stops" procedure="get_pt_bus_stops()"/>
            <!-- MT specific stored procedures -->
            <mapping name="pt_vertices" procedure="get_pt_map_vertices()"/>
            <mapping name="pt_edges" procedure="get_pt_map_edges()"/>
            <mapping name="pt_pathset" procedure="get_pt_pathset"/>
            <mapping name="mrt_road_segments" procedure="get_pt_mrt_segments()"/>
            <mapping name="erp_gantry_zone" procedure="get_erp_gantry_zone()"/>
            <mapping name="erp_section" procedure="get_erp_section()"/>
            <mapping name="erp_surcharge" procedure="get_erp_surcharge()"/>
            <mapping name="day_activity_schedule" procedure="get_persons_between"/>
            <mapping name="screen_line" procedure="get_screen_line_segments()"/>
        </proc_map> 
     .        
     .        
     .             
</db_proc_groups>    
```     
  
The network section follows this section. Through this section, the network is supplied to the simulation. In this case, it is mandatory to give information on the source and log in credentials for the database in the _network_database_ where _database_ specifies the database id and _credentials_ specifies the credential id. Sample of this section is as follows.   

```
   < network_database database= <database_id> credentials= <credential_id> proc_map=simmobilitycity />           
```     
   
This is used to establish connection with the database that is holding the network data. The database and credential information can be configured in the simulation.xml file. _proc_map_ specifies the group of stored procedures (from _db_proc_groups_ as shown above) that are to be executed in order to load the various components of the network into the simulation.   
  
The _workers_ section holds the list of all worker types and properties of the worker threads. Sample of this section is as follows.
`<workers>`      
`<person count="2" granularity="5 seconds"/>`   
`</workers>`       

The section that follows is the _scheduledTimes_. This section only applies if the control strategy for the buses is schedule based. Each item in the section stores the offset arriving time and departure time at some bus steps. The time is specified in milliseconds. 
```
<scheduledTimes>
        <stop offsetAT="11600" offsetDT="17600" />
        <stop offsetAT="74800" offsetDT="80800" />
        <stop offsetAT="101000" offsetDT="107100" />
        <stop offsetAT="124000" offsetDT="130000" />       
        <stop offsetAT="174300" offsetDT="180300" />    
        <stop offsetAT="254400" offsetDT="260400" />
        <stop offsetAT="287800" offsetDT="293800" />
        <stop offsetAT="313500" offsetDT="319500" />       
        <stop offsetAT="376100" offsetDT="382100" />    
        <stop offsetAT="403600" offsetDT="409600" />        
</scheduledTimes>
```    
   
In order to enable buses in the simulation, the busController should be enabled. Also it is important to make sure that the stored procedures pertaining to bus dispatch frequency, bus routes, bus stops are provided. The busline_control_type is a control strategy for buses. This is used to control or avoid bus bunching where a group of two or more buses, which were scheduled to be evenly spaced running along the same route, instead running in the same location at the same time. The format is as follows.   
```
<busController enabled="true" busline_control_type="headway_based"/>
```    
It can take values such as "headway_based", "evenheadway_based", "hybrid_based", or (default) "no_control". The value "headway_based" is commonly used as the consecutive buses of the same line maintain a specific headway, hence avoiding bus bunching.   
    
The generated pathsets which are an input are passed to SimMobilityMT through pathset_config.xml file. The path of this file is specified in path-set-config-file in simrun_ShortTerm.xml as follows.
```
<path-set-config-file value="data/pathset_config.xml" />
```    
   
The _travel_time_update_ specifies the time interval for which the output file link_travel_time will be updated.  
`<travel_time_update interval= "300" alpha= "0.5" />`     
   
_subtrip_travel_metrics_output_ and _screen-line-count_, when enabled produce the corresponding output files.   
   
```
<subtrip_travel_metrics_output enabled="true" file="subtrip_level_travel_metrics.csv" />
<screen-line-count interval="900" file-name="screenLineCount.txt" enabled="true" />
```   
  
The following section determines the mode of SimMobilityMT.   
   
