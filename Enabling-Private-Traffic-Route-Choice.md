Pathsets are a set of paths that are available for any given origin-destination pair. The pathsets are to be generated before running SimMobilityST. The procedure to generate these pathsets is explained in the Pathset Generation section.  
    
The generated pathsets are passed to SimMobilityST as an input through pathset_config.xml file. The path of this file is specified in _path-set-config-file_ in simrun_ShortTerm.xml as follows.     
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
   