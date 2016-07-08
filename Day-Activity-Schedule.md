This is the output of the SimMobility MT pre-day model that serves as an input for the SimMobility MT within-day model. The format of the DAS is as follows.   

| PersonId | TourNo | TourType | StopNo | StopType | StopLocation | StopZone | StopMode | PrimaryStop | ArrivalTime | DepartureTime | PrevStopLocation | PrevStopZone | PrevStopDepartureTime | PID |     
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---| 
The pre-trip behaviour model converts the day activity schedule into a more detailed travel itinerary - the trip chain.   
This DAS is supplied to the simulation through _day_activity_schedule_ element under _proc_maps_ in the _simrun_MidTerm.xml_ file.    
`<mapping name="day_activity_schedule" procedure="get_persons" />`   
where get_persons is the stored procedure that is used to access the Day Activity Schedule table.  