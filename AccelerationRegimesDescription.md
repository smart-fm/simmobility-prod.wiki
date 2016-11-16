# 1. Maximum Acceleration
The maximum acceleration is defined by function `maxAcceleration()` and represents the initial limiting acceleration value. 
This function uses the grade, the current speed of vehicle, the vehicle type and a set of predefined parameters in the parameter XML file (see XX):

where the _maxTableAcc_ is a table (predefined in the parameter XML configuration file, see XX) with values depending on the current speed and the vehicle type; _g_ is the grade (in %), _beta_grade_ is the predefined (XML config file) grade factor, and _beta_acc_ is a random multiplier given by a predefined distribution (also specified in the XML config file). 

In MITSIM the equivalent maximum acceleration function is `maxAcceleration` in the `TS_VehicleLib` file. In MITSIM parameter `Paralib.dat` file, these three structures are defined for keeping the predefined parameters needed for this and other functions.

# 2. Acceleration when merging
"In the merging area, additional constraints are considered in calculating acceleratin rate because vehicles from adjacent upstream lanes may need to coordinate with each other. For the purposes of the simulator, merging is classified into: 
  i) Priority merging, includes merging from ramps to freeways, and from minor streets to major streets. 
  ii) Non-priority merging, occurs at the downstream of toll plazas, and lane drops on freeways.

For priority merging, a vehicle without right-of-way must check whether there is any vehicle from the competing upstream lanes. The vehicle executes the merge only if the projected headway gap is acceptable. If the headway gap is not acceptable, the vehicle either calculates the car-following acceleration rate by treating the vehicle which has the right-og-way as leader or it prepares to stop at the end of the lane depending on which case is the critical one. 

For non priority merging, a "First come, first serve" principle determines right-of-way. In other words, among all the vehicles coming from competing upstream lanes, the one closet to the downstream lane is chosen as the first vehicle to merge. Other vehicles will either following appropriate leaders or prepare to stop at the end of their current lanes. However, freeways and on ramps have different priority, and separate procedures are applied. 

The acceleration in merging areas is defined by aB and given by function `calcMergingRate`.



The acceleration _accMerg1_ is given by:

where _acc_lead_ and _v_lead_ is the acceleration and speed of the lead vehicle in the next lane (both vehicles in freeway type lane). 

The `calcMergingRate` also uses the auxiliary function `isInMergingArea()` defined in XX, which defines if a vehicle should be tagged as a merging vehicle. `distanceToNormalStop`is the distance required to brake to a stop with the normal deceleration rate at current speed. A vehicle will not decelerate unless its distance from event is less than the distance computed in this function. `vehicleAheadInTypedLanes` and `vehicleBehindInTypedLanes` are auxiliary functions that find the lead and lag vehicles, respectively, in the lanes connected to the next lane. In MITSIM, these auxiliary functions are specified in `TS_Vehicle.cc`. `brakeToStop` and `brakeToTargetSpeed` are defined in XX. 

It is worth to note that if a vehicle is constrained by a front vehicle in the same lane, the car-following regime might be the relevant one. This checked by function `calcCarFollowingRate` (different from `carFollowingRate`, as specified in XX. 

