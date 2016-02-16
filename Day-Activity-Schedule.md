This is the output of the SimMobilityMT pre-day model that serves as an input for the SimMobilityMT within-day model. The format of the DAS is as follows.   

| PersonId | TourNo | TourType | StopNo | StopType | StopLocation | StopZone | StopMode | PrimaryStop | ArrivalTime | DepartureTime | PrevStopLocation | PrevStopZone | PrevStopDepartureTime | PID |     
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---| 
The pre-trip behaviour model converts the day activity schedule into a more detailed travel itinerary which is the traveller trip chain. This DAS is supplied to the simulation through _day_activity_schedule_ in the _simrun_MidTerm.xml_ file. It is specified in the _proc_map_ with the id "withinday" in the following format.  
`<mapping name="day_activity_schedule" procedure="get_persons" />` where get_persons is the stored procedure that is used to access the Day Activity Schedule table.  