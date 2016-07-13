### What is route choice?
A SimMobility agent who wants to travel from one location to another has to decide on the route that he is going to take before embarking on the trip. The process of selecting a path between an origin and a destination (OD) from a bunch of alternative path options is known as route choice. The set of alternative paths between an OD pair is known as the _pathset_ for that OD. 

Route choice that is done before the start of the trip is known as _pre-trip_ route-choice. Sometimes, route selection happens _en-route_ as well. For example, en-route route choice may take place when there is information en-route about severe traffic congestion along the way or there is a service disruption along an MRT line or there is some traffic diversion.  

The mode chosen for a trip plays an important role in the way route choice is done. Agents with trips on private modes like car, motorcycle etc., need to think in terms of road-network links and travel times along different roads when they choose a route; whereas agents with trips on public transit modes like buses and metro trains need to consider factors such as accessibility of public transit stops, frequency of service etc. in addition to the travel times. Apparently, there are fundamental differences between _private_ route choice and _public transit_ route choice. Therefore, the discrete (multinomial logit) choice models developed for trips with public transit and private modes are different from each other. 

### Pathsets  
Pathset of an origin-destination (OD) pair is simply a set of paths leading from the origin to the destination. Pathset for the trip OD must be available before any route choice can be done in withinday simulations. Typically, pathsets are generated for every OD in the demand before executing withinday and supply. The steps to generate pathsets is explained in detail in the [pathset generation] (https://github.com/smart-fm/simmobility/wiki/Pathset-generation#pathset-generation-steps) document.  
    
The generated pathsets are kept in the routechoice schema of simmobility database. Public transit paths and private traffic paths have very different formats and are kept in separate tables. 


passed to SimMobilityMT as an input through pathset_config.xml file. The path of this file is specified in _path-set-config-file_ in simrun_MidTerm.xml as follows.     
`<path-set-config-file value=<file-path> />`       
In the pathset-config file, it is required that _private_pathset_ and _public_pathset_ are enabled and are set to normal mode. The tables for private pathsets, historical travel time and default travel time are provided. The stored procedures that are required to access the required tables are also mentioned. The other sections such as the _utility_parameters_ etc are used for path choice.     
Sample of the file is as follows.   
    
```     
<pathset enabled = "true">          
   <private_pathset enabled="true" mode="normal">      
     <tables pathset_table=<private_pathset_table> ...../>        
     .      
     .              
   </private_pathset>      
   .      
   .        
   <public_pathset enabled="true" mode="normal">      
   .    
   .            
   </public_pathset>        
</pathset> 
```   
   
####Link Travel Time Values   
(Need to amend)   
These values are the time taken to travel a link at a specific time period. This table is present in the supply schema and is updated after each simulation. The format of the table is as follows. 
      
| LinkId | DownstreamLinkId | StartTime | EndTime | TravelTime |
|---|---|---|---|---|  
   
This data is important in route choice decisions. 
   