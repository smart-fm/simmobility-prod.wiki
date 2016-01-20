The following are the inputs for short-term:   
1) Road network    
2) Trip chains of the agents   
3) The driver behaviour file    
    
    
    
      
For Short term there are two major inputs.    
1) Network of the area to be simulated is loaded from the Database through groupings of specified stored procedures. The database that holds the stored procedures is mentioned in the network_database tag. The proc map in the tag pertains to the specific area that is to be loaded. that specific proc map holds the stored procedures for loading various attributes of the network such as the nodes, links, lanes, turning_groups, bus_stops etc. In simrun_ShortTerm.xml      
2) In simulation.xml, the driver behaviour file is specified from which the driver parameters are loaded.    
3) The trip chains are either supplied from the database or through a file. Where the trip chains are fetched from is based on the value that is specified in the load_agents tag. If the value specified is database, the trip chains will be loaded from the database based on the stored procedure specified in the proc map. If the value is drivers, then the agents will be loaded from the file that is specified in the tripFiles tag.