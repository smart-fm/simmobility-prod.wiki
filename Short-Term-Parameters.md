The _driver_param.xml_ file sets parameters to define driver behaviour and characteristics.  
###Driver_param.xml
The various parameters that define the driving behaviour in SimMobilityST are mentioned in the _general_driver_model_ parameters section. 
####Car Following Parameters
The first section contains parameters that describe the boundaries of the car following regime. A vehicle is in a car following regime when the time headway between the lead and the following vehicles is between the Car Following upper and lower headway thresholds. The following are the parameters that determine driving behaviour for a vehicle in car following regime. 
  
`<param name="min_response_distance" value="3"/>`    
The _min_response_distance_ is the minimum space headway between the lead and following vehicles.   

`<param name="CF_parameters_1" value="0.0401	0.740	0.205	0.650	0.494	0.0"/>`  
_CF_parameters_1_ holds the array of parameters that is used to calculate the acceleration of the following vehicle in a car following regime.  
  
`<param name="CF_parameters_2" value="-0.374	0.000	0.650	0.750	0.605	0.0"/>`   
_CF_parameters_2_ holds the array of parameters that is used to calculate the deceleration of the following vehicle in a car following regime.  

`<param name="Car_following_acceleration_add_on" value="-1.7945 -1.1307 -0.7358 -0.4203 -0.1370 0.1370	0.4203	0.7358	1.1307	1.7945"/>`  
The _Car_following_acceleration_add_on_ has values that correspond to specific population percentile. If the following vehicle in a car following regime falls under a population percentile, that corresponding value is added to acceleration calculated using _CF_parameters_1_ and the resulting value is the new acceleration of the vehicle.    
   
`<param name="Car_following_deceleration_add_on" value="-0.8092	-0.5099	-0.3318	-0.1895	-0.0618	0.0618	0.1895	0.3318	0.5099	0.8092"/>`   
Same as _Car_following_acceleration_add_on_, _Car_following_deceleration_add_on_ has values that correspond to specific population percentile. If the following vehicle in a car following regime falls under a population percentile, that corresponding value is added to deceleration calculated using _CF_parameters_2_ and the resulting value is the new deceleration of the vehicle.    
   
####Free Flow Parameters 
```     
<param name="FF_Acc_Params_b0" value="10.0"/>
<param name="FF_Acc_Params_b2" value="0.3091"/>
<param name="FF_Acc_Params_stddev" value="1.15"/>
```   
     
When the headway is greater than the threshold, the driver has the freedom to attain its desired speed. In such a case, the above parameters are used to calculate the free flow acceleration rate. 
