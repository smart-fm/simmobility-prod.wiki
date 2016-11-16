Considering the above framework, 10 different acceleration regimes (functions) are defined in SimMobility ST, and used in function `makeAcceleratingDecision` that outputs the smallest one. In MITSIM, this acceleration decision is represented by the function `TS_Vehicle::makeAcceleratingDecision`.
Each of these accelerations is calculated using a specific function and data and detailed in the next sub-sections. 


Finally, after the selection of the acceleration to implement, a variable status is update with the state of the acceleration regime for debugging and visualization purposes. T