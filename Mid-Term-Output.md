###PRE-DAY:    
The outputs of pre-day are as follows:    
####Output Activity Schedule   
This is the initial overall daily activity schedule of the agent, particularly agent's activity sequence (including tours and sub-tours), with preferred modes, departure times by half hour slots, and destinations. The pre-day simulation mode produces the activity schedules in csv format.   

`<output_activity_schedule enabled="true"/>`
     
This CSV file that is generated is then imported to the database manually which is in the following format: 

| PersonId | TourNo | TourType | StopNo | StopType | StopLocation | StopZone | StopMode | PrimaryStop | ArrivalTime | DepartureTime | PrevStopLocation | PrevStopZone | PrevStopDepartureTime | PID |     
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|     

* TourNo: *The sequence of tours of a person in a day*
* TourType: *Types- Work/Education/Shop/Other*
*  StopType: *Types- Work/Education/Shop/Other/Home*
*  StopLocation: *Node id*
*  StopZone: *Zone code for TAZ chosen from Preday*
*  StopMode: *The mode of travel opted by the person to arrive at this activity location*
*  PrimaryStop: *Whether this stop is the primary stop of tour*
*  ArrivalTime: *(3 to 26).(25 or 75) representing the midpoint of each half-hour window of the day starting from 3AM. E.g. 4.75 represents [4:30,4:59] AM window.*
*  DepartureTime: *(3 to 26).(25 or 75) representing the mid-point of each half-hour window if the day starting from 3AM.*
*  PrevStopLocation: *Node id, so we know the trip origin to arrive at this activity location*
*  PrevStopZone: *Zone code for TAZ where the previous stop was located*
*  PrevStopDepartureTime: *(3-26).(25 or 75) representing the midpoint of each half-hour window if the day starting from 3AM.*
*  PID: *unique id for each record of the table*
  
   
    
####Output predictions  
This is similar to the Output Activity Schedule, the difference being outputting person ids and tour details to MongoDB database mentioned in the _mongo_collections_ section instead of a csv file.  
  
`<output_predictions enabled="false"/>`  
  
The MongoDB database collections to which these details are to be imported are mentioned as follows in the _mongo_collections_ section.  
  
```
      <mongo_collection name="Output_DayPattern" collection="daypattern"/>
      <mongo_collection name="Output_Tour" collection="tour"/>
      <mongo_collection name="Output_Activity" collection="activity"/>
      <mongo_collection name="Output_SubTour" collection="wbst"/>
``` 
     
###WITHIN-DAY:    
The outputs of within day are as follows:  
   
####out.txt     
Gives segment level and link level statistics for each update interval of the simulation. The file contains two different types of comma-separated values for segment level and link level outputs in the same file.    
#####segment level output:
* String "seg" to indicate segment level output
* Update interval of supply simulation for which current line of output was written.
* Road segment id.
* Stats number in the segment. In SimMobility Mid-term, every road segment has at least one [SegmentStats] (https://github.com/smart-fm/simmobility/wiki/Conflux#data-structure). Segments which have bus stops are split at the stop location into multiple SegmentStats. This field gives the index of the stats within the original segment.
* Speed of the segmentstats that is computed based on density at the end of the update interval. Unit: meter/second
* Segment flow -number of vehicles moving out from segment.
* Density of segmentstats. Unit: passenger-car-units / km of segmentstats
* Number of agents in the segmentstats (on-road). 
* Total vehicle length. The total length of all vehicles in the segmentstats, and used for segment's density calculation.
* Number of vehicles in segment's moving part. Each segmentstats has a queuing part (where vehicles queue for entering downstream segments or links) and a moving part. This field gives the total number of vehicles in the moving part.
* The total length of vehicles in moving part of segmentstats. Unit: meter.
* Number of vehicles in queuing part of segmentstats. 
* The total length of vehicles in queuing part of segmentstats. Unit: meter.
* Number of lanes in the segment. 
* Segmentstats length. Unit: meter
   
#####link level output:
* String "lnk" to indicate link level output
* Update interval of supply simulation for which current line of output was written.
* Link id
* Link length. Unit: kilometer
* Link density at the end of the update interval. Unit: Unit: passenger-car-units / km of link
* Number of vehicles which entered the link in this interval
* Number of vehicles which exited the link in this interval
* Number of cars which exited the link in this interval
* Number of taxis which exited the link in this interval
* Number of motorbikes which exited the link in this interval
* Number of buses which exited the link in this interval
* Number of other types of vehicle which exited the link in this interval

Linux shell commands to extract link level outputs is below. 
```shell
grep lnk out.txt > link_stats_file.csv
sort --field-separator="," --key=3 --key=2 --numeric-sort link_stats_file.csv > tmp
mv tmp link_stats_file.csv
```
All vehicles are counted only when they enter and exit the link. Count by vehicle type is taken only at the link exit. All trips done by SimMobility agents are from one node to another in our road network graph. If a vehicle enters a link, it goes through the entire length of the link before it exits. In the link level output, we can get the number of vehicles which exited a link in the entire day by summing up the exit counts for each link across all update intervals. All these vehicles have gone through the entire link. Statistics like total distance driven per day on each link can be computed as (L<sub>i</sub> * N<sub>i</sub>), where L<sub>i</sub> is the length of the link _i_ and N<sub>i</sub> is the number of vehicle which went through link _i_ in the simulated day. 

####journeytime.csv   
   
Gives information on the arrival times, waiting times and occupancy of all the buses that arrive at any given bus stop. The name of this file is configurable and is mentioned in _output_pt_statistics_ section of the _simrun_MidTerm.xml_ file as follows.  
  
`<journey_time file="journeytime.csv"/>`  
  
The CSV file that is generated is in the following format:

| PTStop | PTLine | TripId | PCTOccupancy | SequenceID | ArrivalTime | DwellTime |
|---|---|---|---|---|---|---|    

*  PTStop: *Public transit stop code.*
*  PTLine: *Public Transit line id.*
*  TripId: *The run number of that pt line.*
*  PCTOccupancy: *Percentage of occupancy of that vehicle at that stop.*
*  SequenceID: *Sequence id of the stop in the route.*
*  ArrivalTime: *Arrival time of the vehicle at that stop.*
*  DwellTime: *The dwell time of vehicle at that stop.*  
   

####waitingcount.csv   
List of number of passengers waiting at any given bus stop at a given time. The name of this file is configurable and is mentioned in _output_pt_statistics_ section of the _simrun_MidTerm.xml_ file as follows.  
  
`<waiting_count file="waitingcount.csv"/>`      
   
The CSV file that is generated is in the following format:

| BusStop | CurrentTime | NumberofPeopleWaiting |  
|---|---|---|
*  NumberofPeopleWaiting: *Number of peoples waiting at the bus stop.*   
   

   
####waitingtime.csv  
Gives information on the amount of time any given person has waited at the bus stop or MRT stop. The name of this file is configurable and is mentioned in _output_pt_statistics_ section of the _simrun_MidTerm.xml_ file as follows.  
  
`<waiting_time file="waitingtime.csv"/>`      
   
The CSV file that is generated is in the following format:

| PersonId | BusStop | Destination | EndBusStop | BusLine | CurrentTime | WaitingTime | DeniedBoardingCount | 
|---|---|---|---|---|---|---|---| 

*  BusStop: *Starting: bus stop/MRT stop*
*  Destination: *Node id*
*  EndBusStop: *Ending; bus stop/MRT stop*
*  BusLine: *Bus line id/ MRT line* 
*  WaitingTime: *Waiting ime of the person at the bus stop/MRT stop, in seconds.*
*  DeniedBoardingCount: *No. of times of that person got denied boarding at that bus stop/MRT stop, the same bus line.*       

   
####subtrip_level_travel_metrics.csv   
Subtrip level information for public and private traffic. This file contains information for each leg of the trip.

This file can be generated by enabling or disabling _subtrip_travel_metrics_output_ in the _private_pathset_ section of the _pathset-config.xml_ file as follows.  
   
`<subtrip_travel_metrics_output enabled="true" file="subtrip_level.csv" />`     
  
The format of the CSV that is generated is given below:

| person_id | trip_id | subtrip_id | origin_node | origin_taz | destination_node | destination_taz | mode | start_time | end_time | travel_time | total_distance | ptt_wt | pt_walk | cbd_entry_node | cbd_exit_node | cbd_entry_time | cbd_exit_time | cbd_travel_time | non_cbd_travel_time | cbd_distance | non_cbd_distance
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|   
*  origin_node: *Origin node id.* 
*  origin_taz: *Origin zone taz code.*
*  destination_node: *Destination node id.*
*  destination_taz: *Destination zone taz code.*
*  travel_time: *Total travel time from origin to destination, in hours. The sum of cbd_travel_time and non_cbd_travel_time.*
*  total_distance: *Total travel distance from origin to destination, in meters. The sum of cbd_distance and non_cbd_distance.*
*  ptt_wt: *Public Transit waiting time.*
*  pt_walk: *!INVALID!*
*  cbd_entry_node: *The enterance node id to CBD area.*
*  cbd_exit_node: *The exit node id from CBD area.*
*  cbd_entry_time: *The time when the person entering the CBD area.*
*  cbd_exit_time: *The time when the peson exiting the CBD area.*
*  cbd_travel_time: *The travel time of the person travel in the CBD area, in hours.*
*  non_cbd_travel_time: *The travel time of the person travel outside of CBD area, in hours*
*  cbd_distance: *The travel distance of the person in the CBD area, in meters.*
*  non_cbd_distance: *The travel distance of the person outside of CBD area, in meters.*
  

  
####link_travel_time.txt  
Gives information on the amount of time a vehicle takes to travel a link:


| LinkId | DownstreamLinkId | StartTime | EndTime | TravelTime |
|---|---|---|---|---| 
*  TravelTime: *The travel time of the link, in seconds.*
 
   
####traveltime.csv  
    
`<travel_time file="traveltime.csv"/>`   
     
This file/table contains the travel time for each person for each trip by each mode. <br>

Travel Time file also includes the **waiting time** for Public Transit <br>

Currently it includes the following travel modes:<br>
ON_BUS<br>
ON_MRT<br>
ON_PBUS (private bus)<br>
WALK<br>
WAIT_BUS<br>
WAIT_MRT<br>
ON_CAR<br>
ON_TAXI<br>

The format of the CSV that is generated is given below:

| person_id | trip_origin_id | trip_dest_id | subtrip_origin_id | subtrip_dest_id | subtrip_origin_type | subtrip_dest_type | travel_mode | arrival_time | travel_time |
|---|---|---|---|---|---|---|---|---|---|
*  trip_origin_id: *Trip Starting node id.*
*  trip_dest_id: *Trip Ending node id.*
*  subtrip_origin_type: *Node/Bus stop/MRT station.*
*  subtrip_dest_type: *Node/Bus stop/MRT station.*
*  travel_time: *Unit in seconds.*

    
      
####screenLineCount.txt   
   
`<screen-line-count interval="900" file-name="screenLineCount.txt" enabled="true" />`   
    
The format of the CSV that is generated is given below:

| link_id | start_time | end_time| mode| vehicle_count |
|---|---|---|---|---|   
*  vehicle_count: *The no. of vehicles which have the same mode passing by the link.*    
    
####ptstopstats.csv    
Gives PT statistics collected for every 5 minute interval of the simulation. This output is meant to be fed back into the supply.pt_stop_stats table to guide the route choices of subsequent withinday+supply simulations.

`<pt_stop_stats file="ptstopstats.csv"/>`    

The format of the CSV that is generated is given below:

| Interval | StopCode | PT-Line | AverageWaitingTime | AverageDwellTime | NumPT-Arrivals | NumberofPersonsBoarding |   
|---|---|---|---|---|---|---|   
*  Interval: *index of a 5 min interval in the day. 0 => 12:00 to 12:05 AM; 1 => 12:05 to 12:10 AM; ... 287 => 11:55 PM to 12:00 AM.*
*  StopCode: *Bus stop code.*
*  PT-Line: *Bus line id.*
*  AverageWaitingTime: *Average time a person is expected to wait if he arrives at the corresponding _StopCode_ at the corresponding _Interval_ and wants to board the corresponding _PT-Line_ in that record.*
*  AverageDwellTime: *Average time a PT vehicle of the corresponding _PT-Line_ dwells at the corresponding _StopCode_ if it arrives at the corresponding _Interval_ in that record.*
*  NumPT-Arrivals: *The count of PT vehicles of the corresponding _PT-Line_ arriving at the corresponding _StopCode_ at the corresponding _Interval_ in that record*
*  NumberofPersonsBoarding: *The count of individuals boarding the corresponding _PT-Line_ from the corresponding _StopCode_ at the corresponding _Interval_ in that record.*
    

