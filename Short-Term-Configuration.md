Two files, simulation.xml and simrun_ShortTerm.xml are used in order to provide configuration specifications for Short-term.

The road network is loaded by loading different components of the network such as nodes, links, turning groups, turning paths, turning polylines, turning conflicts, road segments, segment polylines, lanes, lane polylines, lane connectors, bus stops, bus routes, erp gantry zone, erp section etc. These various components are grouped together under a proc map with an id defined by the user as follows:

`<proc map id="<user_defined_id>" format="aimsun">`   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<mapping name="nodes" procedure="<stored_proc_name>"/>`   
`</proc map>`

The network that is to be loaded for the simulation can be specified in the network tag as follows:   

`<network>`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<network_source value = "database">`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<network_database database = <database_name> credentials = <credential_id>   proc_map = <user_defined_id>`  
`</network>`    

The database and credential information are specified in the simulation.xml file. 