SimMobilityST requires the following inputs:           
        
- Road network of the area that is to be simulated            
- The traveler trip chain information of the agents in the simulation            
- The driver characteristics (e.g., aggressiveness, planning capabilities, look-ahead distance, reaction time etc)               
- The pathsets that are generated as a part of the Mid-term model        
                  
These main inputs are supplied to SimMobilityST through a series of configuration files as follows.          
             
Road Network:     
       
The Network Database contains the physical representation of the network. The network in SimMobilityST is composed of a road network layer, a pedestrian layer and a public transportation layer. The network layer, in turn, is composed of Nodes and Links, with Segments, Poly-lines and Lanes, the public transportation layer with bus stops, bus routes etc. This network is supplied as an input to the simulation through the file **simrun_ShortTerm.xml** either as a database or as files.     

The section _network_ in the simrun_ShortTerm.xml file specifies how the network is supplied to the simulation.Sample of the network section is as follows.    

`<network>`    
&nbsp;&nbsp;&nbsp;`< network_source value= <source_value> />`   
&nbsp;&nbsp;&nbsp;`< network_xml_file_input value= <file_path> />`    
&nbsp;&nbsp;&nbsp;`< network_xml_file_output value= <file_path> />`    
&nbsp;&nbsp;&nbsp;`< network_database database= <database_id> credentials= <credential_id> proc_map=<proc_map_id> />`      
`</network>`

If the network is supplied through a database, the _network_source_value_ should be specified as "database". In this case it is mandatory to give information on the source and log in credentials for the database in the _network_database_ where _database_ specifies the database id and _credentials_ specifies the credential id. This is used to establish connection with the database that is holding the network data. The database and credential information can be configured in the simulation.xml file. _proc_map_specifies the group of stored procedures that are to be executed in order to load the various components of the network into the simulation. This is specified in the _db_proc_groups_ section in the same file simrun_ShortTerm.xml. 