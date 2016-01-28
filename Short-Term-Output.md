The following are the outputs of short-term:   
- out.txt - Actual movement trajectories to be simulated. This file can be used to visualize the simulation.    

The following are the configurable outputs:    
- VehicleCounts.csv    
The number of vehicles counted by every loop detector, accumulated over the specified period of time (in milliseconds). This file can be generated or not by enabling or disabling _loop-detector_counts_ in the _simrun_ShortTerm.xml_ file respectively. Sample of this section is as follows.         
`<loop-detector_counts frequency= <user_defined_value> outputEnabled= "false" file-name= <file-path> />`   
If _outputEnabled_ is set to false, the file will not be generated. If it is set to true, loop detector counts will be output to the file that is mentioned in the _file-name_ path.       

| First Header  | Second Header |  
| ------------- | ------------- |  
| Content Cell  | Content Cell  |  
| Content Cell  | Content Cell  |  
          
- DensityMap.csv - The density of vehicles at every road segment present at the end of the update interval. This file can be generated or not by enabling or disabling _short-term_density-map_ in the _simrun_ShortTerm.xml_ file respectively. Sample of this section is as follows.   
`<short-term_density-map updateInterval= <user_defined_value> outputEnabled="true" file-name=<file-path> />`       
If _outputEnabled_ is set to false, the file will not be generated. If it is set to true, vehicle density will be output to the file that is mentioned in the _file-name_ path.   
(*Need to explain format of o/p file*) 
   
- LinkTravelTime.csv -  
