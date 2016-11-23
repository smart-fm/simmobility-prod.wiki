A set of auxiliary functions (or sub-functions) that are called by the above main acceleration regimes are detailed. 

# 1. Emergency deceleration
If the current headway is less than a lower threshold, the emergency deceleration regime is triggered. In the emergency regime, drivers apply the minimum of the deceleration necessary to avoid collisions with the leader and at a "normal" deceleration. The normal deceleration depends on the speed of the vehicle. It is computed by the function `accOfEmergencyDecelerating` as:

`5.3_FlowChart11_accOfEmergencyDecelerating`
`5.3_Eq11`

The dec_norm is a value drawn from a distribution with mean and standard deviation specified inside the XML file (See [5.4 AccelerationParameterDefinition](https://github.com/smart-fm/simmobility/wiki/AccelerationParameterDefinition)). 
`5.3_Eq12`

# 2. CF - Car-following rate
In SimMobility, it is hypothesized that the expected value of the acceleration distribution is greater than zero when the relative speed is positive, the model corresponding to a positive relative speed is called the car-following model. Similarly, the model corresponding to a negative relative speed is called the car-following deceleration model. The acceleration or deceleration applied by driver _n_ at time _t_ is proportional to the stimulus, a function of the front relative speed _dV_ at time _(t-tau_n)_. The reaction time, _tau_n_, varies from driver to driver, and therefore, is modeled as a random variable. Furthermore, Ahmed extended the GM Model by allowing different sets of parameters for the car-following acceleration and deceleration sensitivities, by incorporating the density of traffic as explanatory variable into the sensitivity term, and by allowing the time at which the explanatory variables are observed to be a parameter to be estimated. 
The function `accOfCarFollowing` calculates the acceleration and deceleration rates for the car-following (CF) regime and assumes the following formula: 
`5.3_Eq11`
The above equation assumes different parameters for the acceleration (V<V_lead) and deceleration (V>V_lead) scenarios. The different parameters are specified in the XML configuration file (See [5.4 AccelerationParameterDefinition](https://github.com/smart-fm/simmobility/wiki/AccelerationParameterDefinition)).

# 3. FF - Free flow acceleration rate
When the headway is greater than the threshold, the driver has the freedom to attain its desired speed. The function `accOfFreeFlowing` calculates the acceleration rate for the free-flow regime. The resulting acceleration can be either 0, the normal deceleration, or the maximum acceleration. Both the normal deceleration and maximum acceleration are random parameters calculated at each drivers decision time step. It also accounts 


