### What is a Conflux?
Conflux is a SimMobility [agent](https://github.com/smart-fm/simmobility/wiki/SimMobility-Agents). The name ‘conflux’ or ‘confluence’ means a junction of two or more rivers (flows). A conflux in SimMobility represents a well-defined spatial region of the road network as explained below. The entire road-network may be thought of as a collection of connected confluxes. Confluxes are used for organized storage and movement of person agents  across the network. Confluxes form a major part of the control logic for our mid-term supply.  

### Why do we need confluxes?
DynaMIT supply, the reference model for SimMobility mid-term supply, is very different from the SimMobility framework in terms of its software implementation. DynaMIT has logic to merge all packets on links which are upstream to a node into one list, sort them by their distance to the node and process them one by one. SimMobility goes one step further to group all upstream links of a node into one logical unit - the conflux, store the vehicles on those links within the conflux in a way which reflects their relative positions on the road network, and process agents in the order they would reach the intersection. This way, we reduce the sorts required because we can have the ordering of the agents built into the data structures holding the vehicles. Also, this design fits the SimMobility framework because the confluxes serve as updating agents in the simulation (unlike short-term simulator) and each conflux controls the movement of all persons on links within the conflux. Theoretically speaking, the running time of the simulation with this mechanism would be marginally worse than DynaMIT supply for small number of drivers but should gradually get better than DynaMIT supply as the number of drivers increase.

### Data-structure
A conflux is a data structure centered on a node in the road network. All unidirectional links which flow into the node are considered to belong to the conflux of that node.  

![Four nodes and their confluxes (assuming left side driving)](https://github.com/smart-fm/simmobility/wiki/images/Confluxes.png)

Typically, there are one or more **SegmentStats** built for each road-segment of a link. For each link which belongs to a conflux, a list of SegmentStats corresponding to the segments of the link is maintained by the conflux. This list of SegmentStats is stored in increasing order of their respective distances to the conflux node (reverse of the direction of flow of the link). SegmentStats can be thought of as an overlay on a road segment. The SegmentStats data structure stores a reference to the road segment that it represents through which it accesses the properties (like length, number of lanes, etc.) of that segment.  
For each lane of the segment, the SegmentStats structure maintains what is known as the **LaneStats**. At any point of time in the simulation, the LaneStats structure maintains the Person entities which are moving in that lane. Each LaneStats also tracks the number of moving and queuing agents in that lane.  
Each SegmentStats structure, in addition to the LaneStats corresponding to the lanes of the parent road segment,  has another LaneStats called **lane infinity**. Lane infinity does not represent any real lane on the road network. This augmented LaneStats is used as a loading queue to temporarily hold drivers who are starting their trips in the simulation.  
The conflux maintains for each of its links a container representing **virtual queue** of that link. The virtual queue contains the persons who want to enter the corresponding link from an upstream link. The number of persons that can be contained in the virtual queue is bounded by the number of persons that can be accepted by the first segment of that link in that tick.  
Each conflux has additional lists to hold activity performers and pedestrians who are performing activities or walking in that conflux.  

=== The Agent

Confluxes are the updating agents in the current mid-term supply simulator. Each conflux updates once in every time-step of the simulation. During its update, the conflux simultaneously scans all its upstream links from the intersection (end of the links) outward to the start of the links and updates all persons who are currently in the conflux. 

All persons in the conflux are moved in non-decreasing order of time to reach the conflux’s multinode. The persons who cross the conflux boundary are either moved in the next conflux or added to the virtual queue of the next conflux depending on whether the next conflux has been updated for the current time step or not. The newly starting persons are placed in lane infinity of their starting segment. The persons are removed from the LaneStats and marked for removal when they have completed their trip chain.

After all the confluxes are updated, the persons in the virtual queues of each conflux are moved. 

=== Conflux - Person interaction ===

Every person who is active in the simulation has a role (Driver, ActivityPerformaer, etc.) associated with him. By design, every role has two facets - the Behavior facet and the Movement facet. The behavior facet is meant for the behavioral or decision making aspects of the role and the movement facet deals with the locomotory aspects. 

In the mid-term supply simulator, the Person entities do not update in the simulation. The Confluxes take full control of the persons’ movement facets and moves the persons across the network in accordance to their respective trip chain. The conflux monitors and/or updates some attributes of the person like the time remaining for the person in the current tick, his current trip chain item etc. In every time step of the simulation, the confluxes guide the movement of the person by invoking the frame_tick function of the movement facet of the person's role one or more times until the the person has expired time equal to the size of the time-step.

The frame_tick of the movement facet returns the control back to the conflux if any of the following conditions hold. 
# If the person has been displaced to the maximum distance that he can move in one time step. The remaining time in this tick for the person becomes 0 in this case. The person's location is updated in the conflux that he now belongs to. 
# If the person has reached the end of a link (conflux boundary). In this case, the person requests for permission to move to the next conflux by setting the requestedNextSegment to the next road segment he wants to move into. The conflux immediately grants permission to the person. If the next link is processed, the conflux moves the person along the next conflux by calling its frame_tick again. On the other hand, if the next conflux is not processed for the current tick, the conflux checks for space in the virtual queue of the next link. If there is no space in the virtual queue (the number of persons in the next VQ is equal to the bound set for this tick), the conflux revokes the permission to that person right away and the person starts queuing in that segment. If there is space in the virtual queue,  the conflux adds this person to the virtual queue of the next link (in the next conflux), removes the person from itself and proceeds to select the other persons to move. This person will be moved for his remaining time left in the current tick when the virtual queue of the next conflux is processed (after all conflux updates). 
# If the person has reached the end of the current subtrip/activity. The conflux will check the person’s trip chain and initialize the next trip/sub trip or activity for the person. If the person has reached the end of his trip chain, the person is marked for removal. 

=== Conflux - Worker interaction ===

When we assign confluxes to the worker threads, we try to assign adjacent confluxes to the same worker in an attempt to minimize interactions between confluxes from different workers. 

The worker adds pending persons at their start times to their respective starting segments’ SegmentStats, updates all the confluxes that the worker manages, processes the virtual queues for all confluxes and removes from the simulation all persons who are marked for removal by the confluxes. In every iteration of its function loop (corresponding to a time-step) the workers invoke the conflux’s update function which scans outward and moves the persons as explained above. After all the confluxes are updated, the worker asks the confluxes to process the virtual queues. 

The update of the confluxes take place in frame tick barrier parallelly by different worker threads, but the processing of virtual queues actually take place in the aura manager barrier as a single threaded execution. Single threaded execution is needed to prevent persons from crossing the worker boundary and moving into a conflux which is currently processing its own virtual queue. 

=== Statistics Maintenance ===

SegmentStats maintain the statistics required for mesoscopic models to operate at a road segment level. With the current design this data structure has a 1:1 mapping with the underlying road segment. Following are the main parameters maintained in SegmentStats.
# Supply-side parameters of each road segment needed by the speed-density functions
# Speed, density and flow of the segment for the current time interval
 
LaneStats within each SegmentStats data structure maintains the statistics needed at a lane level.
 
# Ordering of agents within the lane
# Number of queuing and moving agents in the lane
# Output Flow Rate of the lane
 
Currently supply simulator operates with the same update and advance interval. Therefore those values that require updating are currently updated for each time interval the agents are advanced for.  For each time interval, once all the confluxes are updated (i.e. all the agents belonging to the confluxes are advanced), the corresponding statistics in LaneStats and SegmentStats will be updated and reported by each conflux. Currently the segment speed, density, flow and link travel times are reported for each time interval.