### 1. References
[1] Robinson et al (2013) “Modelling Demand in Public Transport in DynaMIT 2.0 and SimMobility: Technical Specifications” _Tech_Specs_Public_Transport_Demand_DynaMIT_SimMobility_20130930.docx_   
[2] Robinson et al (2013) PUBLIC TRANSPORT DATA MODEL – TO BE FINALISED   
[3] Oded Cats (2011) “Dynamic Modelling of Transit Operations and Passenger Decisions”. PhD thesis of Oded Cats, Department of Transport Science, KTH Royal Institute of Technology    
[4] Burghout W. (2004). “Hybrid microscopic-mesoscopic traffic simulation”. Doctoral Dissertation, Royal Institute of Technology, Stockholm, Sweden.   
[5] "DYNAMIT - Dynamic Network Assignment for the Management of Information to Travelers", (1998) Sridhar Rajagopal. [Sridhar DynaMIT](http://137.132.22.82:15014/w/index.php/File:Sridhar_DynaMIT_MS.pdf)   
[6] “Development of a Deployable Real-Time Dynamic Traffic Assignment System: DynaMIT Real Time programmer’s guide”. (2002)    
[7] Steve Robinson (2013) “Desired Metrics for modelling Public Transport in DynaMIT and SimMobility”, DynaMIT design documentation    
[8] Steve Robinson (2013) "Measuring Bus Stop Dwell Time and Time Lost Serving Stop Using London Buses iBus AVL Data", Accepted for publication in Transportation Research Record    
[9] “Requirements for DynaMIT 2.0”, Requirements_DynaMIT_20130731.xlsx   
[10] Cats (2008) "Mesoscopic Simulation for Transit Operations", MSc thesis Israel Institute of Technology   
[11] Basak et al (2013) “SimMobility Integrated Simulation Platform: Public Transit in Micro & Meso level – 20th November 2013” _Public Transit Micr  Meso_20131120.docx_   
   
### 2. Introduction
SimMobility includes the modelling of public transport. Several documents are being written to describe how this is achieved. For example there is a technical specification detailing how public transport demand will be modelled [9]. INCLUDE LINK TO OTHER SECTION    
This technical specification focuses on how the movement of buses is modeled. This includes movement between bus stops, behaviour at bus stops, and modelling the dwell time at the stop.    

### 3. Literature Review    
This section provides a short literature review of modelling the movement of buses in a simulator. The first section discusses how bus travel time can be dis-aggregated into various parts. The second section reviews how public transport is simulated in various software. The third part provides a summary of how vehicles currently move within SimMobility. The last section gives a use case of the key processes in a block of vehicle journeys.   
     
#### 3.1 Modelling dwell time    
There are several papers with good literature reviews on dwell time.  Rather than repeating the text here, the user is recommended to read the literature review in references [3] and [8].  Parts of the literature review of reference [3] are discussed in section 3.3.2 in the section on BusMezzo.    
     
#### 3.2 Disaggregating bus travel time into component parts   
Typically the literature disaggregates travel time into two component parts:   
   
- **Drive Time**: time the the vehicle is spent moving between stops    
- **Dwell Time**: Time that the vehicle is spent stopped at the bus stop    
    
A more comprehensive disaggregation of travel time has been suggested in reference [8]:    
    
- **Drive Time**: Time spent moving between the stops assuming that no stops were present
- **Deceleration Time**: Time lost decelerating in order to serve the stop.
- **Stationary time**: This is the total time that the bus is spent stationary at the stop
- **Door open time**:  This is the total time that the doors are open at the bus stop – i.e. when passengers are boarding and alighting
- **Acceleration Time**: This is the total time that the bus lost accelerating back to the drive time speed.    
   
It should be noted that it is possible for the bus to the serve the same stop more than once. This commonly happens at very busy stops where there is a queue to access the front of the bus stop. In this scenario the driver may open the door once to allow passengers to alight the bus and some passengers to board. The driver will then drive forward slowly until the front of the bus stop is reached. The doors will then be opened again and more passengers allowed to board. Even if a bus stop is not crowded the driver may open the doors a second time to allow a new passenger who has just arrived at the stop the ability to board the bus. This suggests that the total stationary time and door open time is given, or separate times for each door opening. Additionally the following component of time is suggested:   
   
- **Creep time**: This is the time spent by the bus moving from the first door opening to the last door opening at the stop.

#### 3.3 Simulating public transport     
This section describes how public transport has been modelled in existing software simulations. It firstly describes the different types of simulators. It then reviews a list of the most well know public transport simulators including BusMezzo, FastTrIPS, and Vissim.   
   
##### 3.3.1 Macroscopic, Mesoscopic, and Microscopic models    
There are three types of models commonly used in simulators which are briefly described here:   
- **Microscopic**: Model each individual entity explicitly in the simulation. The movement of each entity is determined solely from information available to the individual entity. In the context of modelling traffic, each vehicle will be modelled explicitly. The movement of each vehicle will be based on decisions made by the driver to accelerate, decelerate, or change lanes using a series of lane changing and gap acceptance models. These models have the ability to have good accuracy, but with high computation costs.   
   
- **Macroscopic**: Entities are aggregated together and not modelled individually.  In the context of modelling traffic, demand will be modelled at the level of each OD, and estimates of the travel time through each link will be modelled using equations relating speed to the average density of traffic on the road.  These models tend to be less accurate than microscopic models but are often orders of magnitude quicker to run.

- **Mesoscopic**: Entities are implemented using both aggregated and disaggregated models.  In the context of modelling traffic, demand will be modelled at a disaggregate level (i.e. individual passengers are modelled).  However calculations on the travel time on a link will be undertaken at the aggregate level.
The reasons for modelling at different levels of detail are:    
- **Computational performance**: macroscopic models are often orders of magnitude quicker than microscopic models
- **Accuracy**: Microscopic models tend to provide more accurate simulations than macroscopic models
- **Data availability**: Macroscopic models tend to require less detailed information about the network.  
      
Therefore the decision on what level to model is primarily a trade off between accuracy and computational speed.  There is therefore a requirement to know how accurate the results need to be when making a choice of how to model the various entities.  Software that simulates public transport has been implemented using microscopic, mesoscopic, and macroscopic models.  Some of these are described below.     
            
##### 3.3.2 BusMezzo    
BusMezzo is a dynamic transit operations and assignment model, that simulates and evaluates the operation of Public Transport [3].  It is integrated with the Mezzo road simulator.  It is probably the most comprehensive implementation of a public transport simulator to date.  BusMezzo and Mezzo differ from DynaMIT in that they are event based simulators.  BusMezzo models bus travel time as being the summation of riding time between stops and dwell time.  It should be noted that the definition of dwell time includes the component of travel time spent decelerating and accelerating to the stop.

**3.3.2.1 Riding time between stops**    
The riding time of the bus is modelled in the same way as the standard Mezzo, with events generated to model the bus entering and exiting links, as well as entering stops.  This is the key difference with DynaMIT which uses a time-based approach.             
In BusMezzo the speed on the link is determined using a speed-density relationship.  
      
**3.3.2.2 Dwell time**    
The dwell time models in BusMezzo are a feature which Mezzo does not have.  Bus dwell time in BusMezzo is given by the folowing equation.       
  
<p align="center">
  <img src="images/Dteqn.png" alt="Dwell time" />
</p>   
_DTs,l,k,f_ = Dwell Time at stop s on line l for trip k and vehicle type f   
_lost_times,f_ = constant delay time for stop s and vehicle type f to take into account time lost accelerating and decelerating from the stop s   
_PSTs,l,k,f_ = Passenger service time    
_v­­s,l,k,f_ = error term     
   
Lost time is given in more detail in the below equation.      
<p align="center">
  <img src="images/losttime.png" alt="Lost time" />
</p>   
_βt_ = delays associated with stop type t      
_δdts_ = indicator of stop type       
_βf_ = delays associated with vehicle type f        
_δf_ = indicator of vehicle type        
_βc_ = delay caused by stop capacity limitations (i.e. vehicle has to queue to use stop)              
_δs,kc_ = indicator of whether stop s if fully occupied when vehicle on trip k reaches it    
  
In this equation the first term corresponds to the fixed delay of visiting a stop. The second term corresponds to increased fixed delay caused by different stop types (e.g. bay stops have more delay usually than in-road stops). The third term corresponds to increased fixed delay caused by differing vehicle types (e.g. some buses have slower acceleration). The fourth term corresponds to additional delay caused by the bus having to queue at the stop. This was added so that the vehicle movement logic of Mezzo would not have to model this.The passenger service time (PST) gives the time taken for all the passengers to board and alight from the bus.  BusMezzo allows the end user to choose from four such models.  Two of these will be described below. The more basic of these gives the PST assumes the bus has two doors, one for entering and one for existing, and gives the PST as the maximum of the total alighting time and the total boarding time. It is given by equation below:  
<p align="center">
  <img src="images/pst.png" alt="PST" />
</p>      
_βa,f_ = service time per alighting passenger from vehicle type f  
_As,l,k_= number of alighting passengers at stop s on trip k of line l       
_βb,f_ = service time per alighting passenger from vehicle type f      
_Bs,l,k_= number of boarding passengers at stop s on trip k of line l      
   
A more advanced equation of PST takes into account how crowded the bus is and is given by the below equation.  
<p align="center">
  <img src="images/advpst.png" alt="PST" />
</p>   
_Ls,l,k_­ = passenger load on trip k of live l at stop s      
_capf_ = capacity of bus type f   
_seatsf_ = number of seats on bus type f   

##### 3.3.3 DynusT and FAST TrIPS
DynusT (Dynamic urban systems for transport) is a traffic simulator developed at the University of Arizona. It is an offshoot of the DynaSMART traffic simulator.   
TO BE FINISHED   
    
##### 3.3.4 Vissim and Visum 
TO BE FINISHED   
    
#### 3.4 How vehicle movement is currently modeled in SimMobility
The objective of this work is to integrate Public Transport into SimMobility. It is therefore necessary to ensure that the solution on moving buses proposed is compatible with the existing supply simulator of SimMobility. This section provides a short review of this. A more complete review of the movement of a vehicle in a link is described in section 2.3 of reference [5] and section 11 of reference [6].      
A list of the key principles in the movement of vehicles in SimMobility is given below:    
Every vehicle is modeled explicitly in the network as a packet. The location of the vehicle is denoted by the segment ID and the distance traveled along the segment id        
Each vehicle is moved along the network every “advance phase”. This value is configurable and currently set to 5 seconds.   
Each segment is dis-aggregated into a “moving” section with a “queuing section” at the end of the segment. The total travel time in the segment is given by the travel time through the “moving section” plus the travel time through the “queuing section”. This is illustrated in the following figure.   
<p align="center">
  <img src="images/qm.png" alt="Lost time" />
</p>    
- The average speed through the moving section is estimated using a speed-density equation. This average speed is calculated in the “update phase”. This value is configurable and is currently set to 60 seconds.
- The travel time though the queue is based upon the length of the queue and the speed through the queue. This in turn is dependent on the output capacity of the current segment as well as the acceptance capacity of the downstream segment.
- The average speed through the queue is dependent on the output capacity of the queue.
    
#### 3.5 Glossary of terminology
This section defines a common glossary that will be used throughout the technical specification documents. This is particularly necessary when modelling Public Transport as certain words can mean different things to different people – in particular the words “route” and “trip”.The glossary is in alphabetical order.   
   
|Word|Description|
|---|---|
|Access Walk|This is the movement of a person from their origin point to the first stopping point in the trip|
|Block|Describes the sequence of vehicle journeys scheduled to be performed by the same PT vehicle on any given operational day|
|Direction|Determines which way of the line the vehicle journey is running in e.g. direction 1 = Bedok to NUS, direction 2 = NUS to Bedok|
|Duty|Reference to an arbitrary driver. On a given operational day a specific person (driver) will be allocated to a given duty. This is similar to the concept of a block number which references an arbitrary vehicle|
|Egress Walk|This is the movement of a person from their last stopping point in the trip to their final destination D|
|Line|A service which is known to passengers by a common number or name.  For example the “33” is a line between NUS Kent Ridge and Bedok, operated by a bus|
|MRT|Mass Rapid Transit system. The name of Singapore’s urban rail network. It should be noted that since 2011 Singapore does not have an overground network|
|Operational Day|This describes a day used in a schedule. An operational day allows for the fact that vehicle journeys on a line can straddle two calendar days or even start after midnight. A 29 hour day is typically used with timings after midnight having a start hour more than 23. An Operational day runs from around 02:00 to 05:00 the next Calendar day – i.e. 02:00 to 29:00|
|Path|Describes the sequence of access walk, rides, transfer walks, and egress walks that a passenger took on a trip|
|Pattern|Describes the exact sequence of stopping points that a PT vehicle takes on a given vehicle journey. Typically a line has two patterns, one in each direction. If a line has short working vehicle journeys then there will be more than one pattern for the line-direction|
|Ride|Describes a single movement on a single vehicle carried out as part of a Trip|
|Stand|A location where a PT vehicle will wait in between in-service vehicle journeys|
|Stopping Point|Describes a location where a passenger may board or alight a Public Transport vehicle. In practice this is either a bus stop or platform|
|Transfer Walk|Describes the movement of a passenger between different vehicles in a trip|
|Trip (PT Trip)|Describes the movement of a person between an origin point O, and a destination point D|
|Vehicle Journey|An instance of the service on a given line provided between a starting stopping point A and end stopping point B|   
   
### 4 Requirements for modelling public transport movement    
It is important to review the requirements for modelling the movement of public transport. This chapter reviews these requirements. This work also builds on earlier design work stated in references [7] and [9]. The first section reviews what output data is required from the SimMobility supply simulator when modelling the movement of public transport. The following sections then list other requirements. Section 4.5 provides a use case of modelling a block of trips. This use case provides a very good reference against which to validate the solution and to ensure that all functionality is being provided.   
   
#### 4.1 Requirements on data to be measured       
A summary of all the data outputs required from the supply AND demand simulator is given in table below. The output files for each entity must be common between the short term and mid term simulator. However some attributes will only be available in the Short Term simulator. These are indicated by a ‘*’. The “model used” attribute can be used to indicate if the data came from a short term or mid term simulator.   
  
| NO |                     NAME                     |                                                                                                                                                                                                                                                                                                                                                                                  DESCRIPTION                                                                                                                                                                                                                                                                                                                                                                                 |
|:--:|:--------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| 01 |     PT vehicle stopping point observation    | Every time a Public Transport vehicle departs from a stopping point a record with the following attributes must be provided: - Vehicle id      - Vehicle Journey Id (including operational day,,line, etc)     - Stop Point id            - Sequence in vehicle journey          - Scheduled Arrival time          - Scheduled Departure time         - Observed Arrival time        - Observed Departure time           - List of Passengers boarding             - List of Passengers which failed to board             - List of Passengers alighting         - List of Passengers on board         - Dwell time           - Time lost arriving**        - Time lost departing**         - Model used         NB. Terms marked by ‘**’ may be implemented at a later date |
| 02 |       Public Transport Vehicle Location      | Every x seconds each PT vehicle should output information about its location. The attributes of each vehicle location record are given below:        - Vehicle id          - Timestamp         - Location of vehicle: Local (see requirement 11)*         - Location of vehicle: WGS84 (see requirement 12)*          - Location of vehicle: Linear Reference System (see,requirement 13)            - Vehicle journey id       - Heading in degrees*         - Speed in kph        - List of passengers on board          - Model used                                                                                                                                                                                                                                      |
| 03 |             Stopping Point Status            | The supply simulator must be able to output the following information at each stopping point at each advance phase:        - Stop Point id       - Timestamp      - List of Passengers waiting at the stop       - Model Used                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 04 |            Bus Arrival Prediction            | A “Bus Arrival Prediction” provides a prediction of the arrival time of a bus at a bus stop. There is a single record for each combination of bus, journey id, and stopping point id. The attributes in each record are given below:      - Vehicle id    - Vehicle journey id       - Stop Point id     - Timestamp that prediction was made       - Predicted Arrival Time       - Model used                                                                                                                                                                                                                                                                                                                                                                              |
| 05 |               Stop Link Status               | A “Stop Link” describes the section of road between two adjacent stopping points on a transit line. Every x seconds the status of each “Stop Link” will be provided in the “Stop Link Status” object. The attributes of this object are given below:    - Start Stop Point          - End Stop Point         - Timestamp        - Travel time       - Model Used                                                                                                                                                                                                                                                                                                                                                                                                             |
| 11 |                    PT Trip                   | A “PT Trip” describes a series of rides made by a passenger so that they can travel between a given origin and destination. For every PT trip completed the following attributes will be output in a record:       - Passenger Id        - Timestamp trip started     - Timestamp trip ended      - Origin location   - Destination location      - List of completed rides, access, egress and,transfer walks                                                                                                                                                                                                                                                                                                                                                               |
| 12 |                     Ride                     | For each completed Ride the following data will be output:   Passenger Id PT Trip Id Timestamp boarding Timestamp alighting Stop Point boarding Stop Point alighting Vehicle Id Vehicle journey id Line Id                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 13 |        Walk: Access, Egress, Transfer        |  For each completed transfer walk the following data will be output: - Passenger Id - PT Trip Id - Type of walk: access, egress, or transfer - Timestamp departed start  stop point - Timestamp arrived end stop point - Stop Point start: can be null for access walks - Stop Point end: can be null for egress walks - Location start: can be null for egress or transfer walks - Location end: can be null for access or transfer walks                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 21 |           Location in local format           | The system must be able to provide the location of a vehicle in local coordinate system                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 22 |           Location in WGS84 format           | The system must be able to provide the location of a vehicle in WGS84 format                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 23 | Location of vehicle: Linear Reference System | The system must be able to provide the location of a vehicle using a linear referencing system. Typically this will include the following attributes: - Segment Id - Distance from start of segment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 31 |                Format of data                | All records stated above shall be stored as UTF-8 files.  These files can be compressed as required                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |     
    
#### 4.2 Other general requirements   
    
| NO |                     NAME                     |                                                                                                                                                                                                                                                                                                                                                                                  DESCRIPTION                                                                                                                                                                                                                                                                                                                                                                                 |
|:--:|:--------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| 201 | Common Design         | The SimMobility mid-term software and DynaMIT should share as much code reasonably possible in the modelling of public transport                                                |
| 202 | Calibration           | The system should allow the position of buses in the system to be corrected using real time bus AVL information                                                                 |
| 211 | Accurate              | Most users of SimMobility and DynaMIT 2.0 will only require very accurate predictions on certain parts of the network.                                                          |
| 212 | Computationally quick | Given the scalability challenges that DynaMIT 2.0 will face, it is desirable to model each entity as computationally efficiently as possible.                                   |
| 213 | Data availability     | Data required to model bus stops to great detail, such as the bus stop type and length, may not be available. Therefore the solution should be robust to less than perfect data |   
   
#### 4.3 MRT specific requirements   
