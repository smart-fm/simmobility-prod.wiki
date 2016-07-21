There are two important tables which guide SimMobility agents to perform route-choices. Both tables are kept in the supply schema of the simmobility database. 
* **link_travel_time** table stores time dependent link travel times 
* **pt_stop_stats** table stores time dependent waiting times, dwell times, number of arrivals and number of boardings for each public transit stop  

###link_travel_time
The simmobility [road network] (https://github.com/smart-fm/simmobility/wiki/SimMobility-road-network) consists of links which represent unidirectional roads connecting a pair of nodes in the network.  

For every pair of links (x,y) where the to-node of _link x_ is the from-node of _link y_ and there exists a turning group connecting _link x_ to _link y_, and for every five minute _interval i_ of the day , the link_travel_time table stores the (expected) travel time for _link x_ if an agent enters _link x_ in _interval i_ and eventually wants to enter to _link y_ as per his path.  

The columns of the table are explained below.  

|**column** |**description** |
|:---- |:---- |
|link_id |link id |
|downstream_link_id |id of an immediate downstream link |
|start_time |start time of 5 minute interval |
|end_time |end time of 5 minute interval |
|travel_time |link travel time. **Unit:** seconds |


