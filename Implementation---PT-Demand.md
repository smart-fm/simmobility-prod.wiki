6 Network Data Model   
6.1 Input Data   
The Network data used is from Google Transit Network Data. It consists information on stops and service line schedules including trains (MRT, LRT) and buses.      
Train stops are having the following format as listed in the following table.    
   
| Variable  | Description                                                                                  |
|-----------|----------------------------------------------------------------------------------------------|
| Stop_id   | stop id for stops as specified by LTA. Examples: “NS27”, “CC15/NS17”                         |
| Stop_code | stop code for stops as specified by LTA. Examples: “NS27”, “CC15/NS17”                       |
| Stop_name | Name of stops as specified by LTA. Examples: “Marina Bay”                                    |
| Stop_desc | Description of stops, usually the street where the stop is located. Example: “Marina Street” |
| Stop_lat  | Latitude of stops. Example: 1.2761                                                           |
| Stop_lon  | Longitude of stops. Example: 103.85467                                                       |
| Zone_id   | MTZ zone where the stop is in, as specified by URA.,Example “MRB”                            |    
   
Bus stops are having the following format as listed in the table below.   
   
| Variable  | Description                                                |
|-----------|------------------------------------------------------------|
| Stop_id   | stop id for stops as specified by LTA. Examples: “14429”,  |
| Stop_code | stop code for stops as specified by LTA. Examples: “14429” |
| Stop_name | Name of stops as specified by LTA. Examples: “CP B”        |
| Stop_lat  | Latitude of stops. Example: 1.263798333                    |
| Stop_lon  | Longitude of stops. Example: 103.8041983                   |   
   
Train service schedule information and bus services schedule information is extracted from the following data:   
   
| Variable       | Description                                                                                                 |
|----------------|-------------------------------------------------------------------------------------------------------------|
| trip_id        | Service trip id. Example “100_saturday_1-S”                                                                 |
| Arrival_time   | Scheduled arrival time at the specified stop in stop_id. Example: “05:30:00”                                |
| Departure_time | Scheduled departure time at the specified stop in stop_id. Example: “05:30:00”                              |
| Stop_id        | Stop id for the current stop along service line as specified in trip_id. Example “66009”                    |
| Stop_sequence  | The sequence number for current stop as specified in stop_id along the service line as specified in trip_id |    
   
6.3 Build Network   
The final vertex and edges for network built up are of the following format respectively:    
    
| Variable    | Description                                                                      |
|-------------|----------------------------------------------------------------------------------|
| Stop_id     | stop id for stops as specified by LTA. Examples: “14429”, “NS27”                 |
| Stop_code   | stop code for stops as specified by LTA. Examples: “14429”, “NS27”               |
| Stop_name   | Name of stops as specified by LTA. Examples: “CP B”, “Marian Bay”                |
| Stop_lat    | Latitude of stops. Exmaple: 1.263798333                                          |
| Stop_lon    | Longitude of stops. Example: 103.8041983                                         |
| EZLink_Name | The stop name as recorded in EZlink Card data. Example, “14429” “STN Marina Bay” |   
    
The final edges are having the following format:   
   
| Variable         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Start_stops      | Stop id for the starting vertex                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| End_stops        | Stop_id for the ending vertex                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| R_type           | Service line type. Example: “Bus”, “LRT”, “Walk”                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Road_Index       | Index for road type: 0 for Bus, 1 for LRT, 2 for Walk                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Road_edge_id     | Strings of passing road segments by current edge as specified in edge_id. Example:”4/15/35/43”, each number corresponds to a road segment between two adjacent stops along service lines. Road_edge_id containing single “edge_id” are referring to the road segment between two adjacent stops along service lines as specified in R_service_lines. Road_edge_id containing more than 1 “edge_id” are virtual edges representing traversing the edges sequentially without a transfer in between |
| R_service_lines  | if the edge is a route segement, it contains services line/direction that travelling on this route segment. If this edge is a walking leg, it is string “Walk”                                                                                                                                                                                                                                                                                                                                    |
| Edge_id          | Id for current edge                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Link_travel_time | Estimated travel time on current edge. If it is a transit leg such as RTS or Bus, it is the estimated in-vehicle travel time on current route segment. If it is a walking leg, it is the estimated walking time on current walking leg.                                                                                                                                                                                                                                                           |
| Transfer_penalty | Transfer penalty-used to impose penalty on transfers for shortest path searching which assumes path cost is the addition of edge attributes.                                                                                                                                                                                                                                                                                                                                                      |
| Waiting_time     | Estimated waiting time to embark on current edge. Data obtained from scheduled service line information.                                                                                                                                                                                                                                                                                                                                                                                          |   
   
Note that the edge here is corresponding to both the route segments and walking legs.    
iGraph package in R is utilized to build up the graph for shortest path searching with input of vertex and edges as specified in Table 4 & Table 5. An embedded shortest path searching algorithm is used for shortest path searching in which Bellman-Ford algorithm is used to allow parallel edges between two vertices. The output path format can be either a list consisting of edge ids in sequence or vertices in sequence. Due to the existing of parallel edges in the network, the path format is restricted to list of edge ids in this work.    
Below is an example of R code of building network based on vertices and edges provided, as well as searching for shortest path.     
- #build up network based on vertices (stops) and edges (links)    
- temp_g<-graph.data.frame(links, directed = TRUE, vertices = stops)    
- #searching shortest path from origin to dest with edge attributes specified in weights. Output = “epath” specifies the path format is a list of edges along the path.    
- new_path<- get.shortest.paths(temp_g, origin, to = dest, weights = E(temp_g)$link_travel_time+E(temp_g)$transfer_penalty+E(temp_g)$waiting_time, output= "epath")   
     
7 IMPLEMENT STOP PAIR CHOICE SET   
This section presents how to generate stop pair choice set given an origin and destination. Here, the stop pair means an initial boarding stop and a final alighting stop. The origin and destination is given from pre-day module with exact geometry location in terms of latitude and longitude. FirsltyFirstly, aA selection criteria based on geometry regions will be adopted for stop pair selection. 
          
7.1 Geometry Selection of Stop-Pair     
Denote the geometry points of given OD pair is characterized by    
- origin$lat for latitude of origin point  
- origin$lon for longitude of origin point   
- dest$lat for latitude of destination point   
- dest$lon for longitude of destination point   
         
7.1.1 Selection Criteria   
Denote the geometry location of stops as stop$lat, and stop$lon, Any SStops (Bus stop or MRT/LRT stations) that are within satisfies the following condition is selected as a candidate boarding stop with respect to the origin:   
- Origin$lat-g_interval<=Stop$lat<=origin$lat + g_interval   
- Origin$lon – g_interval <= Sstop$lon <= origin$lon + g_interval       
 Any Stop (Bus stop or MRT/LRT stations) that satisfies the following condition is selected as a candidate alighting stop with respect to the destination:    
- Dest$lat-g_interval<=Stop$lat<=dest$lat + g_interval   
- Dest$lon – g_interval <= Sstop$lon <= dest$lon + g_interval      
All combinations of candidate boarding stop and candidate alighting stop forms the stop pair choice set.  
      
7.1.2 Pseudo code     
Given OD, origin$lat, dest$lat, origin$lon, dest$lon,     
Let g_interval = 0.02 ( can be adjusted accordingly, 0.02 is to select a square with 500-meter radius)
Initialization:     
	- g_interval = 0.02      
	- Boarding Stop Set BS={}    
	- Alighting Stop Set AS={}     
	- Stop pair SP={}    
Search Boarding Stop Set BS:	
Let Search through all vertexes,  
If stop it satisfies:       
- Origin$lat-g_interval<=Stop$lat<=origin$lat + g_interval  
- Origin$lon – g_interval <= Stop$lon <= origin$lon + g_interval          
Then   
- BS<-BS union {stop}:      
Search Alighting Stop Set AS:	  
- Search through all vertexes,  
  - If stop I satisfy:      
   - Dest$lat-g_interval<=Stop$lat<=dest$lat + g_interval     
   - Dest$lon – g_interval <= Stop$lon <= dest$lon + g_interval      
  - Then 
   - AS <-AS union {stop}     
From Stop-Pair Choice Set for OD:     	
- For each Boarding stop B_i in BS      
  - For each alighting stop A_j in AS   
   - If B_i!=A_j,    
    - SP<-SP union {B_i, A_j}    
      - Compute access walk from origin to B_i and egress walk from A_j to destination and store them as attribute with this stop pair.  
BS<-BS union {stop}     
   
8 Implementing stop-to-stop Choice set generation methods      
Four choice set generation methods will be implemented, and there are: Labelling approach, Link Elimination Approach, K shortest Paths Approach and Simulation Approach.        
**Path Feasibility**      
A path feasibility check is imposed on all approaches to filter out infeasible paths. The feasibility check ensures that for each path, the first link and the last link should not be a walking link and only a single walking link or a direct transfer is allowed between two stops.        
         
8.1 Desired Path format      
As the shortest paths generated at this step will be firstly concatenated with an origin point and destination point, and subsequently send to supply side for simulation. The desired path format is a list of transfer points along the path.     
The desired stop-to-stop paths choice set _PSsSt_ for stop-to-stop pair {_Ss,St_} contains set of paths specified in the following format:    
<p align="center">
  <img src="images/eqnpsst.png" alt="eqnpsst" />
</p>  
      
Where _Pi_ is the ith path in _PSsSt_, _Ss_ is the starting stop, _S1i,S2i,S3i,....,Sqki_ are the transfer nodes in sequence where _Qk_ denotes the number of the last transfer node before reaching ending stop _St_.
A necessary conversion from the generated path format by embedded shortest path search algorithm to the desired format is needed.   
   
8.2 Labelling Approach
Labeling approach searches shortest paths based on different cost functions as defined as “Labels”. In current implementation, the following labels can be included.  
    
| Labels | Label Description                                          |
|--------|------------------------------------------------------------|
| 1      | Minimal total in-vehicle travel time                       |
| 2      | Minimal number of transfers                                |
| 3      | Minimal walking distance                                   |
| 4      | Maximized travel on MRT                                    |
| 5      | Maximized travel on Bus                                    |
| 6      | Minimal waiting time at transfers                          |
| 7      | Minimal total travel time1 (in-vehicle +waiting +walking)  |
| 8      | Minimal total travel time 2( in-vehilce+5waiting+3walking) |
| 9      | Minimal total travel time 3( in-vehilce+5waiting+5walking) |
| 10     | Minimal total travel time 3( in-vehilce+5waiting+8walking) |   
   
6.3.1 Pseudo code
Below is an example of pseudo code for labeling approach:
Initialization:   
	- Searched Paths Q=empty.   
	- Search Index i=1    
Procedure:  
        - Step 1: Generate cost function of label i,   
	- Step 2: Search shortest path p_i based on current cost function   
	- Step 3: If p_i does not exist in Q, Q=Union{Q, p_i)    
        - Step 4: Increment I and check whether stop criteria has been met   
Stop Criteria:   
	I>10  
    
Cost function for each Label can be configured as follows with respect to the link attributes.     
Label 1. Minimal total in-vehicle travel time:      
- a. Set Link_travel_time =0 for Walking Legs (R_type==”Walk”       
- b. Set transfer penalty= C (constant, non-zero) for all      
- c. Cost function = (link_travel_time+transfer_penalty)      
Label 2. Minimal number of transfers     
- a. Set Transfer_panalty = C (constant, non-zero) for all      
- b. Cost function = transfer_penalty      
Label 3. Minimal walking distance     
- a. Set Link_travel_time= C (constant, non-zero) for non-Walking Legs(R_type!=”Walk”)   
- b. Set transfer penalty= zero for all    
- c. Cost function = Link_travel_time  
Label 4. Maximized travel on MRT      
- a. Set Link_Travel_time = B (constant, big value) for all bus route segments (R_type==”Bus”)    
- b. Cost function = Link_Travel_time+transfer_penalty+Waiting_time    
Label 5. Maximized travel on Bus  
- a. Set Link_Travel_time = B (constant, big value) for all RTS route segments (R_type==”RTS”)     
- b. Cost function = Link_Travel_time+transfer_penalty+Waiting_time   
Label 6. Minimal waiting time at transfers   
- a. Cost function = Waiting_time  
Label 7. Minimal total travel time1 (in-vehicle +waiting +walking)    
- a. Cost function = Link_Travel_time+transfer_penalty+Waiting_time   
Label 8. Minimal total travel time2 (in-vehicle +5waiting +3walking)     
- a. Set Link_Travel_time=3*link_travel_time for walking legs (R_type==”Walk”)      
- b. Set waiting_time=5*waiting_time     
- c. Cost function = Link_Travel_time+transfer_penalty+Waiting_time     
Label 9. Minimal total travel time3 (in-vehicle +5waiting +5walking)      
- a. Set Link_Travel_time=5*link_travel_time for walking legs (R_type==”Walk”)  
- b. Set waiting_time=5*waiting_time  
- c. Cost function = Link_Travel_time+transfer_penalty+Waiting    
Label 10. Minimal total travel time4 (in-vehicle +5waiting +8walking)       
- a. Set Link_Travel_time=8*link_travel_time for walking legs (R_type==”Walk”)   
- b. Set waiting_time=5*waiting_time   
- c. Cost function = Link_Travel_time+transfer_penalty+Waiting         
      
6.4 Link Elimination Approach        
The main purpose of link elimination is to demonstrate how a passenger will react when there is a certain blockage in the network. Link elimination is analogous to simulating a blockage at certain road segments. During the search for the least cost path it is assumed that people will always chose the current least cost path given the current network conditions.       
Note that for Link Elimination Approach, the filtering criteria cannot be simply applied when all the paths have been found. Making sure the first shortest path is feasible is very important for Link Elimination method as the searching of subsequent paths is dependent on the first shortest path. Therefore, it is recommended that some actions should be taken to ensure that the first shortest path found is feasible, meaning it satisfies the feasibility criteria.    
   
The following two data tables are needed for Link Elimination Approach: 1) Match_Table_EtoR and 2) Match_Table_RtoE.   
 
| Variable     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| edge_id      | Id for current edge, the same as in edge data table                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| road_edge_id | Strings of passing road segments by current edge as specified in edge_id. Example:”4/15/35/43”, each number corresponds to a road segment between two adjacent stops along service lines. Road_edge_id containing single “edge_id” are referring to the road segment between two adjacent stops along service lines as specified in R_service_lines. Road_edge_id containing more than 1 “edge_id” are virtual edges representing traversing the edges sequentially without a transfer in between. |   
    
Match_Table_RtoE identifies the actual road segments by the specified edge_id, while Match_Table_EtoR tabulates the affected edge ids in strings given there is a blockage happens at the road segment as specified in road_id.    
    
| Variable         | Description                                                                                                                                                                                                                    |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| road_id          | Id for road segments, as listed in road_edge_id in edge data table and Match_Table_EtoR table.,Each Id refers to an actual road segment between two adjacent stops, which is traversed by at least one service line/direction. |
| affected_edge_id | Strings of affected edge ids given a blockage happens at the road segment as specified in road_id.,Example:” 1/6670/6674/6675/6676/6677/6678/6679/6680”, each number corresponds to an edge in edge data table.                |   
     
6.4.1 Pseudo code     
Below is an example of pseudo code for Link Elimination Approach:    
Initialization:  
	- Construct Network g_start from vertex data and edge data.     
        - Searched Paths Q=empty.       
        - Get path origin stop : Origin, destination stop: Dest    
	- Search Index i=1    
	- Eliminate index j=1       
Procedure:    
Step 1. Search for a feasible least cost path denoted as path p_1         
One possible way of ensuring feasibility: 
- a. Set Link_Travel_time = B (constant, big value) for all walking legs with {R_type==”Walk” & (origin == Origin | dest==Dest)}
- b. Search for shortest path p_1
- c. If p_1 ==NULL, then STOP, otherwise, Q={p_1} , get total number of edges along p_1: J, denote the network as g_start, go to Step 2    
Step 2. Resume network to g_start, 
Step 3. Identify the associated road segment along least cost path p_1, and its affected edge ids if a blockage happens on the road segment E.      
- a. Get the j-th edge id along p_1, denote e_j
- b. if e_j is a walking link, denote affected_edge_ids E={e_j}
- c. If e_j is not a walking link, get the road_edge_ids from Match_Table_EtoR, denote R, for each r in R, get the affected_edge_ids from Matched_Table_RtoE, denote as E   
Step 4. Simulate road blockage on associated road segment by setting the link_travel_time = B (constant, big value) to all edges in E in the network.       
Step 5. Research for least cost path p_i under current network.      
Step 6. If p_i is feasible and does not exist in Q, Q=Union{Q, p_i), increment i, increment j.    
Step 7. If stop criterion is met, then stop. Otherwise, go back to Step 2.    
     
Stop Criteria:  
All link along p_1 has been eliminated once ( j>J)   
    
6.5 K shortest Path Approach
The K-shortest path algorithm of reference 2- Yen (1971) is adopted in this paper, with the following modifications to make it suitable for multimodal PT network: 1) instead of comparing node sequences, it has been modified to compare link sequences for determining links to eliminate, as parallel links are existing in our PT network; 2)all walking links at origin are eliminated. K is set to 30 in this paper as the maximum size of observed choice sets is only 15 from the smart card data.    
    
