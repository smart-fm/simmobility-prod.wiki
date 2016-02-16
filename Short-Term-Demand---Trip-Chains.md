SimMobilityST takes the trip chain as input and provides a microscopic level simulation. These trip chains are supplied either through database or through files. The _load_agents_ is used to specify the order in which the agents are to be loaded into the simulation.   
   
#####How to supply trip chains through database:  
If the value is set to “database” as `<load_agents order = “database”>`, the agents will be loaded from the database based on the stored procedure specified in the proc_map _trip_chains_ pertaining to the network.  
   
#####How to supply trip chains through xml files:   
If the value is set to “drivers” as the following format, 
`<load_agents order = “drivers”>`, the agents will be loaded from the files that are specified in _tripFiles_. The tripchain files can be specified in the following format.  
   
```    
<tripFiles>     
     <tripFile name = “CarTrips” fileName = <file-path> />         
     <tripFile name = “TruckTrips” fileName = <file-path> />         
</tripFiles>  
```   
   
A  sample format of the file carTrips is shown below.    
    
```   
<?xml version="1.0" encoding="UTF-8"?>   
   <trips>   
     <trip>   
       <subTrip mode="Car" originNode="10318" destNode="10334" time="0"/>   
     </trip>   
     <trip>   
       <subTrip mode="Car" originNode="12283" destNode="19650" time="0"/>    
     </trip>   
     .  
     .  
   </trips>  
```      
   