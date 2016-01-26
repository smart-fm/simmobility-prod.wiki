Simulation.xml:   
  
The simulation.xml file determines the  
      
- Database connection information required for loading network and agent data        
- Login credential information to be used for the database connections       
- Simulation start time, end time and step size         
- Strategy for adding new agents to workers      
- Method to enforce mutual exclusion       
          
Sections from a sample simulation.xml file are shown below.      
      
The first section consists of the various database connection information in the following format.     
     
`<databases>`      
`<database id = <user_defined_id> dbtype=<type_of_database>>`    
`<host value = <ip_address_value>/>`     
`<port value = <port_id>/>`    
`<dbname value = <name_of_the_database>/>`    
`</database>`    
`.`       
`.`       
`.`       
`.`      
`</databases>`    
      
This section is followed by the log in credential information that are required to establish connections to the above mentioned databases. The credential information can either be plaintext or file-based or possibly even signed. The plaintext credential format is as follows.    
      
`<credentials>`      
`<plaintext-credential id = <user_defined_id>>`    
`<username value = <user_name>/>`   
`<password value = <password>/>` 	 
`</plaintext-credential id>`      
`.`      
`.`    
`.`      
`</credentials>`      
   
If the credentials are mentioned as file-based, the following format is used.            
     
`<credentials>`   
`<file-based-credential id = <user_defined_id>>`    
`<file path = <path_of _the_file>/>`        
`</file-based-credential id>`        
`</credentials>`         
      
These credentials are loaded from a JSON file with its own special format. It is possible to list more than one file and in that case, the parser will consider the first matching credential information.     
The credential file format is as follows.     
{   
	“username” : <user_defined_name>,   
	“password” : <password>,     
	“algorithm” : <algorithm>       
}       
        
The next section defines the information that are related to simulation settings. The start_time and total_runtime determines the overall interval for which traffic is being simulated. The base granularity dictates the smallest unit of time by which the simulation proceeds. The workgroup_asignement specifies the strategy in which the new agents are added are to the workers. If it is specified as “roundrobin”, the agents are assigned to the worker in order. If it is specified as “smalledst”, the agent is assigned to the worker with the smallest agent count. The parameters mutex_enforcement and auto_start_id are optional. They specify how we enforce mutual exlusion adn at what value we start counting for automatically generated agent ids respectively. Sample format of this section is as follows.      
        
`<simulation>`   
`<base granularity value = “5” units = “seconds”/>`       
`<total_runtime value = “9” units = “minutes”/>`      
`<total_warmup value = “10” units = “seconds”/>`        
`<start_time value = “10:00:00”/>`     
`<workgroup_assignment value="roundrobin"/>`       
`<mutex_enforcement strategy="buffered"/>`           
`<auto_id_start value="0"/>`         
`</simulation>`           
         
The final section specifies the files of interest for the simulation.            
`<generic_props>`   
`<property key="driver_behaviour_file" value="data/driver_behavior_model/driver_param.xml"/>`             
`<property key="amod_behaviour_file" value="data/driver_behavior_model/amod_driver_param.xml"/>`      
`</generic_props>`       
        
The driver_behaviour_file parameter specifies the location of the file which holds the driver behaviour parameter information. The amod_behaviour_file parameter specifies the path of the file which holds the driver behaviour information for the autonomous vehicles. If AMOD (Autonomous Mobility on Demand) is added into the simulation, this file is used to define the behaviour of the autonomous vehicles.