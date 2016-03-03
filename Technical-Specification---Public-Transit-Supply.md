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

**Mesoscopic**: Entities are implemented using both aggregated and disaggregated models.  In the context of modelling traffic, demand will be modelled at a disaggregate level (i.e. individual passengers are modelled).  However calculations on the travel time on a link will be undertaken at the aggregate level.
The reasons for modelling at different levels of detail are:
Computational performance: macroscopic models are often orders of magnitude quicker than microscopic models
Accuracy: Microscopic models tend to provide more accurate simulations than macroscopic models
Data availability: Macroscopic models tend to require less detailed information about the network.
Therefore the decision on what level to model is primarily a trade off between accuracy and computational speed.  There is therefore a requirement to know how accurate the results need to be when making a choice of how to model the various entities.  Software that simulates public transport has been implemented using microscopic, mesoscopic, and macroscopic models.  Some of these are described below.

3.3.2 BusMezzo
BusMezzo is a dynamic transit operations and assignment model, that simulates and evaluates the operation of Public Transport [3].  It is integrated with the Mezzo road simulator.  It is probably the most comprehensive implementation of a public transport simulator to date.  BusMezzo and Mezzo differ from DynaMIT in that they are event based simulators.  BusMezzo models bus travel time as being the summation of riding time between stops and dwell time.  It should be noted that the definition of dwell time includes the component of travel time spent decelerating and accelerating to the stop.

3.3.2.1 Riding time between stops
The riding time of the bus is modelled in the same way as the standard Mezzo, with events generated to model the bus entering and exiting links, as well as entering stops.  This is the key difference with DynaMIT which uses a time-based approach.
In BusMezzo the speed on the link is determined using a speed-density relationship.    