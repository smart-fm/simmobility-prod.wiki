Features added 
=================

## Mid-term

The current release is mainly focus on the mid-term functionalities. Here are the list of new features added in the current version.

### Pre-day
* Different Run-modes ("logsum","activityschedule","predayfull", "withinday", "supply", and "midtermfull")
* Pre-day travel modes specified in the simulation.xml (LT is using this info for LOGSUM)
* Activity-types specified in the simulation.xml file(LT is using this info for LOGSUM)


### Within-day

The main addition in this version is the mobility service controller. Here are the features of the Mobility service controllers added in this version.

* Mobility Service Controller
  - tripSupportMode 
  - scheduleComputationPeriod
  - maxFleetSize
  - maxAggregatedRequests
  - studyAreaEnabledController
  - toleratedExtraTime
  - maxWaitingTime
  - parkingEnabled (_Parking is implemented as holding without any parking capacity constrained_)

* Energy Simulation: Energy model has been integrated with SimMobility and energy related output is also generated for different transport modes.

* Study Area Restriction: This new flag will allow the pickup/drop off by a specific controller within the study area. 