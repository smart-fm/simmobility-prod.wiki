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
    
**Simrun_MidTerm.xml:**  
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
  
The following section determines the run mode of SimMobilityMT.   
```
<mid_term_run_mode value="preday"/> 
```  
The values _mid_term_run_mode_ can take are "preday", "withinday" and "supply". As the name implies, _mid_term_run_mode_ is set to whatever model of SimMobilityMt one wants to run. For example, in order to run pre-day, _mid_term_run_mode_ should be set to preday. Although the values, "withinday" and "supply" run the same code, two different values are allowed for convenience.   
   
### Supply:
The next section is the supply section. This holds the configuration settings that are specific to supply simulator.   
  
```
<supply>
   <update_interval value="1" units="minute" />
   <dwell_time_parameters>
   <parameters value="0.0, 0.0, 2.0, 3.0"/>
   </dwell_time_parameters>
   <pedestrian_walk_speed value="135"/>
   <bus_default_capacity value="80"/>
   <output_pt_statistics>                              
      <journey_time file="journeytime.csv"/>
      <waiting_time file="waitingtime.csv"/>
      <waiting_count file="waitingcount.csv"/>
      <travel_time file="traveltime.csv"/>
   </output_pt_statistics>
   <speed_density_params>
      <param category="1" alpha="3.0" beta="1.5"/>
      <param category="2" alpha="3.0" beta="1.5"/>
      <param category="3" alpha="3.0" beta="1.5"/>
      <param category="4" alpha="3.0" beta="1.5"/>
      <param category="5" alpha="3.0" beta="1.5"/>
      <param category="6" alpha="3.0" beta="1.5"/>
      <param category="7" alpha="3.0" beta="1.5"/>
   </speed_density_params>
</supply>
```   
_update_interval_ defines the step size in which the output files of the supply simulator are to be updated. _dwell_time_parameters_ are a set of parameters that are used to calculate the amount of time buses wait at the bus stops. The first two columns of _dwell_time_parameters_ denote the minimum and maximum of fixed dwelling time and the next two denote the minimum and maximum of individual dwelling time. _pedestrian_walk_speed_ determines the walking speed of the pedestrians in cm/s. _bus_default_capacity_, as the name implies, mentions the default capacity of the buses. The _output_pt_statistics_ holds the parameters that suggest file names for the output files that are to be generated during the simulation. _speed_density_params_ gives the various parameter values that are used to calculate speed depending on the category of the road segment the vehicle is in.     

### Preday:
The _supply_ section is followed by the **_preday_** section. This section holds the configuration settings that are specific to preday model.  
   
```
<run_mode value="simulation"/>
```
   
This is the control variable to run simulation, calibration or logsum computation of preday model. The values that _run_mode_ take for these modes are "simulation", "calibration" and "logsum" respectively.   
   
```
<threads value="1"/>
``` 
  
The number of threads that are to be created for the preday demand simulator in order to process the incoming population input.   
  
```
<output_activity_schedule enabled="true"/>
<output_predictions enabled="false"/>
<console_output enabled="true"/>
```   
  
When the above mentioned parameters are enabled, the corresponding output files are generated. If _output_activity_schedule_ is enabled in simulation mode, it outputs the preday's predictions as activity schedule in CSV format. If _output_predictions_ is enabled, it outputs the preday's predictions (tours and stops) to a collection in the MongoDB database. If _console_output enabled_ is enabled, the person id and tour details for each person is printed on the console.   
   
The next section that follows holds the various data source information.  
```
<population source="pgsql" database="fm_remote_lt" credential="lt_cred"/>
<simmob_mt source="pgsql" database="fm_remote" credential="fm_remote_plain"/>
    <model_scripts path="scripts/lua/mid/behavior-models/" format="lua">
         <script name="logit" file="logit.lua"/> 
         <script name="dpb" file="dpb.lua"/> <!-- Day Pattern Binary -->
         <script name="dpt" file="dpt.lua"/> <!-- Day Pattern Tours -->
         <script name="dps" file="dps.lua"/> <!-- Day Pattern Stops -->
         .
         .
         <script name="imd" file="imd.lua"/> <!--Intermediate Stop Mode/Destination -->
         <script name="itd" file="itd.lua"/> <!--Intermediate Stop Time Of Day -->                      
         <script name="zpa" file="zpa.lua"/> <!--Zone postcode assignment --> 
    </model_scripts>
    
    <!-- Names of MongoDB database and collections -->
    <mongo_collections db_name="preday">
    <mongo_collection name="population" collection="hits12_population_updated_zones"/>
    <mongo_collection name="tcost_bus" collection="tcost_bus"/>
    .
    .
    <mongo_collection name="Output_Activity" collection="activity_0815"/>
    <mongo_collection name="Output_SubTour" collection="wbst_0815"/>
    </mongo_collections>
```   
The above section is explained in detail in [MidTerm Input] (https://github.com/smart-fm/simmobility/wiki/Mid-Term-Input)   
   
The section that follows is the _calibration_ section that holds all the configuration settings that are related to calibration of the pre-day model.    
  
```
<calibration enabled="false">
  <variables file="data/medium/preday_calibration_variables.csv"/>
  <observed_statistics file="data/medium/preday_observed_HITS08_statistics.csv"/>
  <calibration_technique value="SPSA"/>
  <logsum_computation_frequency value="5"/>
     <SPSA>
         <iterations value="20"/>
         <tolerence value="0.000001"/>
         <gradient_step_size initial_value="0.1" algorithm_coefficient2="0.101"/>
         <step_size initial_value="0.16" stability_constant="100" algorithm_coefficient1="0.602"/>
     </SPSA>
     <WSPSA>
         <iterations value="20"/>
         <tolerence value="0.000001"/>
         <gradient_step_size initial_value="0.1" algorithm_coefficient2="0.101"/>
         <step_size initial_value="0.16" stability_constant="100" algorithm_coefficient1="0.602"/>
         <weight_matrix file="data/medium/preday_calibration_weight_matrix.csv"/>
     </WSPSA>
  <output file="preday_calibration_out.csv"/>
</calibration>
```  
This section comes into play when one needs to run calibarion for pre-day model. In this case, _calibration enabled_ is set to "true". _variables_ holds the path to a file that contains various variables that are to be calibrated. The format of this file is as follows.   
   
| VariableName | LuaFileName | InitialValue | LowerLimit | UpperLimit | 
|---|---|---|---|---|   
   
_observed_statistics_ holds the path to a file in CSV format that provides the observed values for the statistics to be computed.  
   
_calibration_technique_ specifies the technique of calibration to be used. There are two techniques, either of which can be used to calibrate pre-day. They are Simultaneous Perturbation Stochastic Approximation (SPSA) and Weighted SPSA (W-SPSA). Hence the values _calibration_technique_ can take are "SPSA" and "WSPSA". 
  
It is important to determine when to recompute logsums during the calibration of pre-day model. This is specified in _logsum_computation_frequency_. If this value is set to 5, the logsums will be recomputed after every five iterations of pre-day simulation.   
   
The _SPSA_ and _WSPSA_ hold some configuration settings that correspond to SPSA calibration technique and WSPSA calibration technique respectively.   
   
The _output file_ tag generates an output file in the name specified that is used to track the statistics and parameters for every iteration of calibration. 