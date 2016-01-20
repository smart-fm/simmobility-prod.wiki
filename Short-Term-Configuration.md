&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Two files, simulation.xml and simrun_ShortTerm.xml are used in order to provide configuration specifications for Short-term.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The road network is loaded by loading different components of the network such as nodes, links, turning groups, turning paths, turning polylines, turning conflicts, road segments, segment polylines, lanes, lane polylines, lane connectors, bus stops, bus routes, erp gantry zone, erp section etc. These various components are grouped together under a proc map with an id defined by the user as follows:

`<proc map id="<user_defined_id>" format="aimsun">`   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<mapping name="nodes" procedure="<stored_proc_name>"/>`   
`</proc map>`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The network that is to be loaded for the simulation can be specified in the network tag as follows:   

`<network>`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<network_source value = "database">`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<network_database database = <database_name> credentials = <credential_id> proc_map = <user_defined_id>`  
`</network>`    

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The database and credential information are specified in the simulation.xml file in `<databases>` and `<credentials>` respectively.   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The load_agents tag is used to specify the order in which the agents are to be loaded into the simulation. If the value is set to "drivers" as `<load_agents order = "drivers">`, the agents will be loaded from the files that are specified in `<tripFiles>`. The tripchain files can be specified in the following format.
`<tripFile name="CarTrips" fileName=<filepath>/>`   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the value is set to "database" as `<load_agents order = "database">`, the agents will be loaded from the database based on the stored procedure specified in the `<proc_map>` pertaining to the network.    
   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The `<busController>` helps in determining if the buses are to be loaded into the simulation or not by setting the enabled tag true or false respectively.
