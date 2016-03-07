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
<center>  
Eqn (2.1)
</center>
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
   
| NO  | NAME               | DESCRIPTION                                                                |
|-----|--------------------|----------------------------------------------------------------------------|
| 301 | Common Mode design | A common design for modelling MRT and buses should be used where possible. |
    
#### 4.4 Bus specific requirements  
   
A list of bus specific requirements for the modelling of Public Transport is given in the below table   
   
| NO  | NAME                                      | DESCRIPTION                                                                                                                                  |
|-----|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| 401 | Overtaking at stops                       | The system must allow for buses to overtake one another at bus stops                                                                         |
| 402 | Queuing at stop even with space available | The system must take into account the reluctance of bus drivers to stop at a bus stop immediately ahead of a bus already stopped at the stop |
| 403 | Bus stop types                            | The system must be able to take into account the different type of bus stops typically encountered (on road, bus bay, bus station)           |
| 404 | Bus types                                 | The system must support different bus types that will have varying:,Length,Capacity,Height                                                   |  
   
#### 4.5 Use case of modelling a block of trips   
As a validation stage in eliciting requirements it is useful to produce a flow diagram indicating the key processes in the movement of a bus in a block of vehicle journeys (refer to section 3.5). This flow diagram should indicate all possible processes that might occur and should therefore be incorporated into the design. Such a diagram was produced and is shown in the following figure. There are three main “actors”:    
- Controller:  This is a manager who is in overall charge of the operation of the line   
- Vehicle: This is the actual PT vehicle    
- Driver: This is the person who operates the PT vehicle   
  
<p align="center">
  <img src="images/Flow diagram indication the movement of a bus in a block of trips.png" alt="Flow diagram indication the movement of a bus in a block of trips" />
</p>   
  
Each process is described briefly in the table below. The primary flow refers to processes which will definitely occur. The “alternative flows” refers to processes which may or may not happen.   
   
| Name                                                             | Description                                                                                                                                                                                                                                                                                               |
|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Primary Flow                                                     |                                                                                                                                                                                                                                                                                                           |
| C.01: Controller assigns a vehicle to a block                    | The controller begins the use case by assigning a PT vehicle in the garage to a block number in the schedule. It should be noted that the block will consist of a sequence of in-service journeys (where passengers are allowed) and out-of-service journey (where passengers are not allowed on the bus) |
| V.01: Vehicle logged onto block at garage                        | The PT vehicle will then be logged into the block so that the PT vehicle now has a sequence of scheduled vehicle journeys to perform during the day                                                                                                                                                       |
| DV.01: Driver decides to start vehicle journey                   | The first vehicle journey should begin at the scheduled start time. However this is dependent on the driver ensuring this happens. The driver might start early or late depending on his mood and other necessities.                                                                                      |
| V.02: Vehicle moves to first actual stop of next vehicle journey | The vehicle will move to the first stopping point of the next vehicle journey.                                                                                                                                                                                                                            |
| V.03: Vehicle moves between stops                                | The vehicle then moves from one stop to the next along the road or track.                                                                                                                                                                                                                                 |
| V.05 Vehicle serves bus stop                                     | As the vehicle passes a stop it will serve it. If passengers wish to alight or board the bus then the bus will stop and allow them to do so. Otherwise the bus will continue. MRT trains will stop at all scheduled stopping points.                                                                      |
| V.06: Vehicle moves to stand                                     | Once the in-service vehicle journey has been completed, the vehicle will then move to the stand                                                                                                                                                                                                           |
| V.07: vehicle drives to garage                                   | Once all in-service vehicle journeys have been completed the vehicle will return to the garage.                                                                                                                                                                                                           |
| Alternative Flows                                                |                                                                                                                                                                                                                                                                                                           |
| DV.02: Duty start or end                                         | At certain points within a vehicle block the driver will be changed.,This typically occurs at stands but can occur at any point in the route.                                                                                                                                                             |
| C.02: Controller curtails a vehicle journey                      | If a vehicle journey is badly behind schedule or there is bunching on a line then the controller may decide to prematurely end a vehicle journey so that the service in the other direction will not be badly impacted.                                                                                   |
| C.03: Controller holds bus                                       | The controller may choose to force a bus to remain stationary at a bus stop. This is either to ensure the bus does not leave the stop early.                                                                                                                                                              |
| C.04: Controller diverts vehicle journey                         | The controller can choose to divert the vehicle journey if there is an accident or other blockage on the scheduled path.                                                                                                                                                                                  |
| C.05: controller gives bus priority                              | The controller can give the vehicle priority at some locations in the network.,For example UTC systems can give buses priority at traffic lights.                                                                                                                                                         |   
   
These processes act as a good set of requirements and reference model against which the proposed design can be checked against.   
    
### 5 Overview of modelling movement of buses     
   
This section provides an overview of how it is proposed to model the movement of buses    
#### 5.1 Stages of bus movement    
Elaborating on the use case described in section 4.5 it can be seen that there are three stages of movement that have to be considered which are illustrated by the following figure.    
- Stage 1: Moving between bus stops    
- Stage 2: Moving in the vicinity of the bus stop. This can be split into three parts:    
        - Entering the bus stop    
        - Leaving the bus stop and re-join the main traffic stream    
        - Interaction between bus stop and surrounding traffic stream (queue spillback)     
- Stage 3: Dwell time of the bus at the bus stop.   
   
<p align="center">
  <img src="images/Stages of bus movement.png" alt="Stages of bus movement" />
</p>   
These stages will be elaborated on below. Section 6 describes stage 2. Section 7 describes stage 3, and section 8 describes stage 1.    
   
### 6 Modelling movement of buses in the vicinity of a stop    
This section describes in detail stage 2 of above figure, i.e. the movement of buses in the vicinity of a stop. It describes the different types of bus stops, provides the attributes of a bus stop, and introduces the concept of a “virtual stop” to show how each type of stop should be modeled. It then describes how buses move into and out of the bus stops.    
#### 6.1 Types of bus stops to be modeled    
There are typically three major types of bus stops which need to be modeled. These are described below. For each bus stop type an indication of where queuing might occur for other traffic is indicated.
6.1.1 On-road bus stop     
The first type of bus stop is an on-road bus stop and is illustrated in the following figure. Buses will stop on a normal traffic lane temporarily blocking that lane. The front of the bus stop is typically marked by a flag.  Drivers are trained to open the front doors next to the flag when possible. The length of this bus stop is typically not well defined as it depends partly on the driver making a decision as to where the stop starts and ends.   
<p align="center">
  <img src="images/diagram of on-road bus stop.png" alt="diagram of on-road bus stop" />
</p>     
Queuing will typically begin at the back of the leading bus and is shown by the line AB. Since a bus is typically 10m long a “rule of thumb” is that the line AB should be defined 10 metres upstream of the flag.   
   
#### 6.1.2 Bus-Bay bus stop
The second type of bus stop is the bus-bay type and is illustrated in figure below. In these layouts there is typically a small lane added by the side of the road which the buses move into before opening their doors to allow passengers to alight and board. The length of these bus stops is clearly defined by the length of the bay.   
   
<p align="center">
  <img src="images/diagram of bus-bay bus stop.png" alt="diagram of bus-bay bus stop" />
</p>        
   
Queuing will occur on these bus stops when the bus bay is full and a bus has to wait at the rear of the bus stop to enter the bus stop. Therefore the line AB is defined at the rear of the bus bay.   
   
#### 6.1.3 Bus Station     
The final type of bus stop is the bus station and is illustrated in the figure below. Bus stations are located away from the main road links. Typically a node will have been defined for the entrance and exit of a bus station to the main road network. The capacity of a bus station, can for all practical purposes, be deemed as unlimited, so queuing is not expected at AB.   
<p align="center">
  <img src="images/diagram of bus station style bus stop.png" alt="diagram of bus station style bus stop" />
</p>   
   
### 6.2 Planned and Effective Storage Capacity of a bus stop    
The number of buses that can be served by a bus stop at any one time is defined as the storage capacity of the bus stop. The capacity of a bus stop is dependent on the length of the bus stop. Typically the planned capacity of the bus stop is given by the length of the bus stop divided by the average length of a bus.    
However, in reality the effective capacity is typically less than this planned capacity. This is because buses will not optimally use the length of the bus stop. As an example, Figure 7 shows bus #3 wanting to serve a bus stop. However in the first time step T1 there are already two buses at the stop so it cannot enter. In time step T2 bus #1 has departed. However buses entering a bus stop tend to be reluctant to overtake a bus already at the stop as they will not be able to align the bus close to the pavement. The driver is therefore likely to wait until bus #2 has departed. In time step T3, bus #3 then chooses to stop at the front of the bay.    
  
<p align="center">
  <img src="images/The effective storage capacity of a bus may not be as big as the planned storage capacity.png" alt="The effective storage capacity of a bus may not be as big as the planned storage capacity" />
</p>     
Some business rules are proposed for determining whether a bus is able to park in a bus stop.  These rules would apply to both on-road and bus-bay stops:  
- Rule 1: A bus waiting to enter a bus stop will NOT overtake a bus already parked at the stop unless it can park more than X metres in front of the bus.   
- Rule 2: A bus will always choose to park behind an existing parked bus if possible    
- Rule 3: A bus will always choose to park as forward as possible (subject to rules 1 and 2).      
     
A small study could be undertaken to observe and validate such rules.   
For each bus in the stop it should be possible to calculate the following:    
- Distance between front of bus and front of virtual stop   
- Distance between rear of bus and front of virtual stop   
- Time that this bus will depart the stop, in seconds   
These are illustrated in the following figure.    
<p align="center">
  <img src="images/Attributes of buses in a bus stop.png" alt="Attributes of buses in a bus stop" />
</p>    
     
### 6.3 Design concepts   
Three important design concepts regarding modelling bus stops in existing DynaMIT network structure are proposed:    
- Concept 1: By splitting the original road segment (with single bus stop) into two new segments from the location of entry point (shown by AB), DynaMIT can fully capture the potential impact of queue spillback from the bus stop;   
- Concept 2: The operational characteristics of all three types of bus stops can be modelled uniformly with a single logical unit if designed properly. (The logical unit is called a virtual bus stop)   
- Concept 3: Buses can only enter a virtual bus stop if there is spare capacity in the virtual stop.   
    
### 6.4 Proposed approach to model bus stops   
This section summarises how bus stops will be modelled in SimMobility. There are two key stages; network re-segmentation and creation of a “virtual stop”.   
     
#### 6.4.1 Network re-segmentation    
The first approach to modelling bus stops in SimMobility is to split the existing segment where a bus stop is located. The split will occur at the location AB given in Figure 4, Figure 5, and Figure 6.  This process is illustrated by Figure 9.
In this diagram it can be seen that the existing segment is split into two at the location where queuing may form due to the presence of the bus stop.  This is indicated by the lines AB in the figure.  A “virtual bus” stop is defined at the intersection between the two segments – i.e. at AB.
   


  
