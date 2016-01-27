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
     
`<databases>`      
&nbsp;&nbsp;&nbsp;`<database id = <user_defined_id> dbtype=<type_of_database>>`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<host value = <ip_address_value>/>`     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<port value = <port_id>/>`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<dbname value = <name_of_the_database>/>`    
&nbsp;&nbsp;&nbsp;`</database>`    
&nbsp;&nbsp;&nbsp;`.`       
&nbsp;&nbsp;&nbsp;`.`       
&nbsp;&nbsp;&nbsp;`.`       
&nbsp;&nbsp;&nbsp;`.`      
`</databases>`    
      
This section is followed by the log in credential information that are required to establish connections to the above mentioned databases. The credential information can either be plaintext or file-based or possibly even signed. The plaintext credential format is as follows.    
      
`<credentials>`      
&nbsp;&nbsp;&nbsp;`<plaintext-credential id = <user_defined_id>>`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<username value = <user_name>/>`   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<password value = <password>/>` 	 
&nbsp;&nbsp;&nbsp;`</plaintext-credential id>`      
&nbsp;&nbsp;&nbsp;`.`      
&nbsp;&nbsp;&nbsp;`.`    
&nbsp;&nbsp;&nbsp;`.`      
`</credentials>`      
   
If the credentials are mentioned as file-based, the following format is used.            
     
`<credentials>`   
&nbsp;&nbsp;&nbsp;`<file-based-credential id = <user_defined_id>>`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<file path = <path_of _the_file>/>`        
&nbsp;&nbsp;&nbsp;`</file-based-credential id>`        
`</credentials>`         
      
These credentials are loaded from a JSON file with its own special format. It is possible to list more than one file and in that case, the parser will consider the first matching credential information.     
The credential file format is as follows.     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;	“username” : <user_defined_name>,   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;	“password” : <password>,     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;	“algorithm” : <algorithm>       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}       
        
The next section defines the information that are related to simulation settings. The start_time and total_runtime determines the overall interval for which traffic is being simulated. The base granularity dictates the smallest unit of time by which the simulation proceeds. The workgroup_assignment specifies the strategy in which the new agents are added are to the workers. If it is specified as “roundrobin”, the agents are assigned to the worker in order. If it is specified as “smallest”, the agent is assigned to the worker with the smallest agent count. The parameters mutex_enforcement and auto_start_id are optional. They specify how we enforce mutual exclusion and at what value we start counting for automatically generated agent ids respectively. Sample format of this section is as follows.      
        
`<simulation>`   
&nbsp;&nbsp;&nbsp;`<base granularity value = “5” units = “seconds”/>`       
&nbsp;&nbsp;&nbsp;`<total_runtime value = “9” units = “minutes”/>`      
&nbsp;&nbsp;&nbsp;`<total_warmup value = “10” units = “seconds”/>`        
&nbsp;&nbsp;&nbsp;`<start_time value = “10:00:00”/>`     
&nbsp;&nbsp;&nbsp;`<workgroup_assignment value="roundrobin"/>`       
&nbsp;&nbsp;&nbsp;`<mutex_enforcement strategy="buffered"/>`           
&nbsp;&nbsp;&nbsp;`<auto_id_start value="0"/>`         
`</simulation>`           
         
The final section specifies the files of interest for the simulation.            
`<generic_props>`   
&nbsp;&nbsp;&nbsp;`<property key="driver_behaviour_file" value="data/driver_behavior_model/driver_param.xml"/>`             
&nbsp;&nbsp;&nbsp;`<property key="amod_behaviour_file" value="data/driver_behavior_model/amod_driver_param.xml"/>`      
`</generic_props>`       
        
The driver_behaviour_file parameter specifies the location of the file which holds the driver behaviour parameter information. The amod_behaviour_file parameter specifies the path of the file which holds the driver behaviour information for the autonomous vehicles. If AMOD (Autonomous Mobility on Demand) is added into the simulation, this file is used to define the behaviour of the autonomous vehicles.

**Simrun_ShortTerm.xml**
***
The simrun_ShortTerm.xml determines the

- Database or file from which the network is to be loaded.
- The storedProcedures through which the various components of the network is to be loaded.
- The order in which the agents are to be loaded into the simulation.
- Communication settings information
- Path of road network schema files
- Configuration parameters specific to buses
- List of all worker types and their properties
- FMOD controller settings
- Database or file from which the tripchain are to be loaded
- Vehicle and person characteristics settings
- Information on output files to be generated

The _aura_manager_impl_ specifies the method in which the aura manager is implemented. Aura manager in SimMobilityST is a spatial tree which keeps track of the positions of various agents across ticks. The method in which this spatial tree is implemented is mentioned in _aura_manager_impl_. The values it can take include rstar, rdu, and the default value that is used is rstar.        
          
`<aura_manager_impl value="rstar"/>`       

The _commsim_ section defines the communication settings. If _commsim_ is disabled, the Broker is never added; Hence, no communication activities take place. (*Explanation*)

The _partitioning_solution_id_ is a property for SimMobility-MPI.

The _generic_props_ section includes some of the generic properties that are related to short-term. 
The key _buses_per_stop_ is used to specify the number of buses a bus stop can accommodate. Since we don't have this data currently, we are using it as a generic property.
The key _intersection_driving_model_ specifies the short-term driving model in intersections that do not have signals. The valid models are "slot-based", "conflict-based" where "conflict-based" is default. It is very important to specify the stored procedures for turnings and conflicts in both the models. If these are not specified, the vehicles tend to collide with each other at the intersections.   

The _workers_ section holds the properties of the worker threads. Sample of this section is as follows.
`<workers>`      
`<person count="2" granularity="100 ms"/> <!-- Person agents (with Roles) -->`       
`<signal count="1" granularity="1 second"/> <!-- Traffic signals -->`     
`<intersection_manager count="0" granularity="500 ms"/> <!-- Intersection managers -->`      
`<communication count="0" granularity="100 ms"/>  <!-- Communication simulator -->`       
`</workers>`       
_person_ is for the person agents with roles, _signal_ is for traffic signals, _intersection_manager_ is for intersection managers and _communication_ is for the communication simulator. The granularity of each component must be a multiple of the "base" granularity that is specified in _base_granularity_ in simulation.xml file.    

(*FMOD?*)   
           
The _vehicleTypes_ section has information on length, width and capacity properties for various types of vehicles. Sample of this section is as follows.      
`<vehicleTypes>`  
`<vehicleType name="Car" length="4.0" width="2.0" capacity="4"/>`   
`<vehicleType name="Truck" length="6.0" width="2.0" capacity="8"/>`        
`</vehicleTypes>`      
 
The _person_characteristics_ section has information on characteristics of people. Sample of this section is as follows.    
`<person_characteristics>`     
`<person lowerAge="20" upperAge="30" lowerSecs="3" upperSecs="7"/>`      
`<person lowerAge="30" upperAge="40" lowerSecs="4" upperSecs="8"/>`       
`<person lowerAge="40" upperAge="50" lowerSecs="5" upperSecs="9"/>`    
`<person lowerAge="50" upperAge="60" lowerSecs="6" upperSecs="10"/>`      
`</person_characteristics>`  

In order to enable buses in the simulation, the _busController_ should be enabled. Also it is important to make sure that the stored procedures pertaining to bus dispatch frequency, bus routes, bus stops are provided. The _busline_control_type_ is a control strategy for buses. This is used to control or avoid bus bunching where a group of two or more buses, which were scheduled to be evenly spaced running along the same route, instead running in the same location at the same time. The format is as follows.      
`<property key="busline_control_type" value="headway_based" />`       
It can take values such as "headway_based", "evenheadway_based", "hybrid_based", or (default) "no_control". The value "headway_based" is commonly used as the consecutive buses of the same line maintain a specific headway, hence avoiding bus bunching.

The _travel_time_update_ specifies the time interval for each of which the link_travel_time file will be updated.   