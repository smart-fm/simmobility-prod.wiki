PRE-DAY:    
The outputs of pre-day are as follows:    
####Output Activity Schedule   
It is an initial overall daily activity schedule of the agent, particularly its activity sequence (including tours and sub-tours), with preferred modes, departure times by half hour slots, and destinations. The pre-day simulation mode produces the activity schedules in csv format.   
```
<output_activity_schedule enabled="true"/>
```     
This CSV file that is generated is then imported to the database manually which is in the following format.   
  
| PersonId | TourNo | TourType | StopNo | StopType | StopLocation | StopZone | StopMode | PrimaryStop | ArrivalTime | DepartureTime | PrevStopLocation | PrevStopZone | PrevStopDepartureTime | PID |     
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|   
    
####Output predictions  
    
     
   
       
WITHIN-DAY:    
The outputs of within day are as follows:  
   
####Out.txt     
Actual movement trajectories to be simulated    
   
####journeytime.csv   
   
Gives information on the arrival times, waiting times and occupancy of all the buses that arrive at any given bus stop  
   
| BusStop | BusLine | TripId | Occupancy | SequenceID | ArrivalTime | WaitingTime |
|---|---|---|---|---|---|---|     
   
####waitingcount.csv   
List of number of passengers waiting at any given bus stop at a given time    

| BusStop | CurrentTime | NumberofPeopleWaiting |  
|---|---|---|   
   
####waitingtime.csv  
Gives information on the amount of time any given person has waited at a bus stop for a specific bus line  
   
| PersonId | BusStop | BusLine | CurrentTime | WaitingTime | DeniedBoardingCount | 
|---|---|---|---|---|---|   
   
####subtrip_level_travel_metrics.csv   
Subtrip level information for private traffic    
  
| PersonId | TripId | SubTripId | Origin | OriginTAZ | Destination | DestinationTAZ | Mode | StartTime | EndTime | TravelTime | TotalDistance | PttWT | PtWalk | CBDEntryNode | CBDExitNode | CBDEntryTime | CBDExitTime | CBDTravelTime | NonCBDTravelTime | CBDDistance | NonCBDDistance
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|   
  
####link_travel_time.txt  
Gives information on the amount of time a vehicle takes to travel a link.   
| LinkId | DownstreamLinkId | StartTime | EndTime | TravelTime |
|---|---|---|---|---|     
   
####traveltime.csv  
  
  
####screenLineCount.txt  

