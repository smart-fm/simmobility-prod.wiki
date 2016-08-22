# 1. Demand and supply parameters  
Demand parameters are typically calibrated through tuning of the OD flows. As SimMobility use activity schedules and trip chains instead of OD matrix, we aggregate the trip chain to generate OD parameter which to be calibrated, then, convert the updated OD parameters into trip chains by disaggregating through so-called 'killing-cloning process'. Thus, each activity schedule will be "parameter" to be calibrated (killed or cloned). This means that each individual activity schedule, and therefore each agent, will be calibrated. Each activity schedule is considered as fixed, but replicates can be generated in the calibration process. The integrated calibration of Mid- and Short-term simulators would relax this assumption by calibrating directly activity based parameters as the demand.   
Other parameters in demand side are route choice parameters. Route choice model for private transport corresponds to a Path-Size Logit Model. Accordingly, drivers' route choice decisions are captured in a probabilistic manner, and highly likely to choose the route that maximized his/her utility which is characterized by influencing factors including travel-time and distance. On the supply side, all driving behaviour parameters are considered. 

# 2. Calibration framework
The simultaneous calibration of demand and supply parameters generate a large set. To deal with such complexity, the ST calibration framework uses Weighted Simultaneous Perturbation Stochastic Approximation, W-SPSA, which is an advanced version of original SPSA. The algorithm finds the best parameter set by iteratively updating the parameter set to the decreasing direction in goodness-of-fit (GoF), which may reply on existing measurements and on prior knowledge on demand-supply parameters from previous experiments. Through the 'killing-cloning process', we run SimMobility Short-term to get initial simulation output and assignment matrix. The assignment matrix as weight matrix for the measurements in W-SPSA. After initial setting, the calibration loop runs until reach to the convergence condition and objective value is within an acceptable level of performance.  
Calibration framework is consisted of several interfaces, and in-/output information across the modules are linked together to update ST performance through multiple iterations inside calibration loop. Bellow figure illustrates the overall calibration framework. 

<p align="center">
  <img src="images/CalFrame_ForTRB.png" alt="Calibration Framework image" />
</p>

# 3. Experimental setting

# 4. Calibration result

