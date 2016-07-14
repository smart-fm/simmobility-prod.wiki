SimMobilityST requires a detailed representation of the road network. The details about the various components of the road network can be found [here](https://github.com/smart-fm/simmobility/wiki/Road-Network-and-Loader#road-network). The network components can be supplied in one of the following two ways:
* Database
* XML file  

>Note: Providing the network as input through XML files is yet to be implemented   

## How to supply the network through the database   
1. Open the [common settings configuration file](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#simulationxml)  

2. Ensure that the `databases` and `credentials` sections contain the necessary information to connect to the database containing the road network components.  
   
   >Note: Information on the `databases` and `credentials` section can be found [here](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#simulationxml)

3. Open the [short-term specific configuration file](https://github.com/smart-fm/simmobility/wiki/Short-Term-Configuration#simrun_shorttermxml)

4. In the `db_proc_groups` tag, define the the procedure mapping as 
   
   ```xml
   <proc_map id = "<map_name>" format = "aimsun">
      <mapping name = "" procedure = ""/>
   </proc_map>
   ```

5. Within the procedure mapping defined above, add a mapping for each of the following mandatory components of the network as shown in the below table  
   
   | Network Component | Mapping |
   | :--- | :--- |
   | Nodes | `<mapping name= "nodes" procedure="<procedure_name_for_nodes>"/>` |
   | Links | `<mapping name= "links" procedure="<procedure_name_for_links>"/>` |
   | Turning Groups | `<mapping name= "turning_groups" procedure="<procedure_name_for_turning_groups>"/>` |
   | Turning Paths | `<mapping name= "turning_paths" procedure = "<procedure_name_for_turning_paths>"/>` |
   | Turning Poly-lines | `<mapping name="turning_polylines" procedure="<procedure_name_for_turning_polylines>"/>` |
   | Turning Conflicts | `<mapping name="turning_conflicts" procedure="<procedure_name_for_turning_conflicts>"/>` |
   | Road Segments | `<mapping name="road_segments" procedure="<procedure_name_for_segments>"/>` |
   | Segment Poly-lines | `<mapping name="segment_polylines" procedure="<procedure_name_for_segment_polylines>"/>` |
   | Lanes | `<mapping name="lanes" procedure="<procedure_name_for_lanes>"/>` |
   | Lane Poly-lines | `<mapping name="lane_polylines" procedure="<procedure_name_for_lane_polylines>"/>` |
   | Lane Connectors | `<mapping name="lane_connectors" procedure="<procedure_name_for_lane_coonectors>"/>` |

6. If you are executing SimMobilityST with [Private traffic route choice](https://github.com/smart-fm/simmobility/wiki/Enabling-Private-Traffic-Route-Choice) enabled, you need to add the following additional mappings

7. In the `network` tag, set `<network_source value = "database"/>` and provide the values of the `database`, `credentials` and `proc_map` defined in steps 2 and 4

   ```xml
   <network>   
      <network_source value = "database" />   
      <network_database database = "<database_id>" credentials = "<credential_id>" proc_map = "<map_name>"/>         
   </network>   
   ```     
      
This is used to establish connection with the database that is holding the network data. The database and credential information can be configured in the simulation.xml file (details mentioned in the configuration section). _proc_map_ specifies the group of stored procedures that are to be executed in order to load the various components of the network into the simulation. This is specified in the _db_proc_groups_ section in the same file simrun_ShortTerm.xml. Sample of the section is as follows.   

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
If the network pertaining to this proc_map is to be loaded, then the _proc_map_ in the _network_database_ should be specified as "simmobilitycity". This is how network is supplied to a simulation through database.   
    
#####How to supply network through xml files (To be implemented):    
The other case is to supply the network through files. If so, the _network_source_value_ should be specified as "xml" and the paths for the input and output file should be given in _network_xml_file_input_ and _network_xml_file_output_ respectively in the following format.   

```       
<network>    
     < network_source value= "xml" />   
     < network_xml_file_input value= <file_path> />    
     < network_xml_file_output value= <file_path> />         
</network>   
```     