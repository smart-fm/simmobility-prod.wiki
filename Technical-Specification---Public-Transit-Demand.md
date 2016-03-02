As part of the SimMobility project, Public Transport was modeled. The following are the two key aspects of modelling Public Transport.    
Demand: Modelling all the trips that take place on public transport   
Supply: Modelling the movement of Public Transport vehicles on the network   
This section provides the technical specification for modelling the demand of public transport. There is a similar document for modelling the [supply of public transport] (https://github.com/smart-fm/simmobility/wiki/Technical-Specification---Public-Transit-Supply). This also contains a section indicating the interaction between the supply and demand simulations.    
The purpose of the technical specification is to explain the key concepts and models in modelling transport demand to a sufficient level that:    
- A software programmer is able to code without having to ask too many additional questions.   
- The modeller is able to verify that what is being coded is what is required.   
###Existing literature in modelling demand on public transport networks:   
####Other traffic simulation software   
#####BusMezzo  
BusMezzo is a mesoscopic traffic simulation model for bus services. This section will briefly describe how demand is modelled in BusMezzo.  The origin and destination matrix is assumed as given in BusMezzo. The demand model takes the origin and destination and simulates passengers’ path choice in the bus network. The demand model in BusMezzo has two parts. The first part generates choice sets using a branch and bound algorithm, while the second part interacts with the supply model and dynamically selects paths within the context of previous generated choice sets.    
The path set generation in BusMezzo is conducted on a normal network with each service link representing a unique service line serving between two consecutive stops along the service line. Walking links are added based on distance between stops. A branch and bound algorithm with predefined logical constraints, behaviour constraints, and feasibility constraints is used to generate the path set. The generated path set is then processed to get a master path set by merging common lines and common stops. The final master path set is then represented as a decision tree data structure from origin to destination by traversing each candidate stops in the master choice set.    
Dynamic path generation is achieved by simulating three types of passenger decisions when passengers start their journey, namely connection decision, boarding decision, and alighting decision.   
- Connection decision takes place when passengers are selecting a stop to board via non-transit links. It can be either deciding the initial boarding stop on egress walks, or choosing a transfer stops after alighting.    
- Boarding decision has only two states: to Board, or to Wait. It will be initiated when a passenger has arrived at his boarding station and a transit vehicle is arriving at this stop. For all the candidate transit vehicles within predefined choice set, the passenger will choose to board the vehicle with least expected remaining travel time.    
- Alight decision is similar to boarding decision as it has two states: to alight or to stay. It takes place when a passenger is on-board and the on-board vehicle is arriving at a stop which is available in predefined choice set. Passengers will choose the stop to alight which will result in least expected remaining travel time to reach the destination.   
    
The current implementation of path choice model in BusMezzo is based on a Multinomial Logit (MNL) model. At each decision point, the passenger calculates the expected utility for taking each action and makes a decision using a MNL model. The expected utility for taking each action is given by the logsum of joint utility of subsequent path alternatives after taking the action. The utility of the path alternative is defined to be the linear combination of path attributes such as: expected travel time based on scheduled timetable, expected waiting time based on frequencies of attractive service lines, expected walking time based on distance and pre-defined speed, number of transfers, and monetary cost.
The chosen path is then the simulation result of passengers’ successive decisions. An overview of how BusMezzo models demand is given in the following figure.   
<p align="center">
  <img src="images/overviewBusMezzoDemand.png" alt="Overview of BusMezzo Demand Models" />
</p>   
   
#####MatSIM    
The demand model of transit simulation in MatSIM is reviewed in this section. Unlike BusMezzo which assumes OD demand as given, MatSIM has an activity type choice model, an activity location choice model, an activity chain choice model, an activity starting time choice model, and an activity duration choice model to estimate the activity chain with location, duration and starting time. The figure below depicts the overall framework with building blocks in MatSIM. The initial demand is the initial set of day plans for the simulated population. The Execution block simulates agents’ performing activities following the day plan. It includes mode choice and route choice in the demand simulator. Given a selected route, the agent’s movement is simulated in a supply simulator. A scoring block evaluates the performance of day plans such that an agent can replan their activity plan to optimize their day plan. Simulation results are output to the analysis block for various analyzing purposes.   
<p align="center">
  <img src="images/MatSIMBlocks.png" alt="The Building Blocks in MatSIM" />
</p>    
n MatSIM, trips are derived as the outcome of conducting activities in different locations. A mode choice model and route choice model is then used to select paths in the transit network. The transit network used in MatSIM is a line-based network with nodes representing stops which are duplicated from physical stops such that each service line has its own unique set of stops and transit link representing a unique service line serving between two consecutive stops along the service line, as well as transfer links representing transfers between different service lines. A conceptual network formulation is shown in the following figure.    
<p align="center">
  <img src="images/MatSIMtransitnw.png" alt="Transit Network used in MatSIM" />
</p>  
Route Choice in MatSIM is based on choosing the least cost path. It is worth mentioning that they have implemented an external LinkTravelTimeCalculator to calculate the travel time for each link. Although it is not mentioned in their documents, it is believed that this LinkTravelTimeCalculator is able to calculate the time-dependent link travel time for both transfer links and transit links.   
   
####3.2 How demand is currently modelled in SimMobility  
The following section reviews how demand for road transport is currently modeled in SimMobility. This is because a similar approach may be relevant for the modeling of public transport. SimMobility models each individual traveler on the network using the demand simulator. The demand simulator used by SimMobility consists of five key steps which are shown in the figure below.   
<p align="center">
  <img src="images/demandsim.png" alt="Overview of Demand Simulation" />
</p>   
     
- Step 1: In the first step the historical OD matrix is disaggregated into a population of travellers. Each traveller is assigned socio-economic characteristics based on the distribution of such characteristics within the actual population. These characteristics include: value of time, purpose of trip, and access to information whilst travelling. Other characteristics assigned are habitual travel behaviour.     
- Step 2: In the second step, each traveller’s decisions is updated. For example the departure time, mode, and route path of a traveller can be updated depending on guidance information received. Travellers in the middle of a trip can also change their path. The decision of each traveller is dependent on the characteristics of the traveller defined in step 1 – thus two different travellers undertaking the same OD at the same time might choose different paths since only one traveller might be receiving real time information. A path size logit model is used to provide probabilities for route selection (Ben-Akiva and Bierlaire, 2003). This allows SimMobility to model the heterogeneity of path selection observed in the real world.    
- Step 3: In the third step all the individual travellers from step 2 are aggregated into OD table cells in preparation for step 4.    
- Step 4: In the fourth step on-line calibration is used to improve the estimates of the OD flows as well as improve the short term predictions of OD flows.   
- Step 5: In the fifth step the OD matrices are disaggregated into a list of travellers that will be sent to the Supply Simulation.   

####Glossary of Terminology    
-- to be added --    
    
###Requirements for modelling demand in public transport   
####4.1 Use case of modelling a passenger trip    
As a validation stage in eliciting requirements it is useful to produce a flow diagram indicating the key processes in the movement of a passenger over one or many trips in a single day. This flow diagram should indicate all possible processes that might occur and should therefore be incorporated into the design.  Such a diagram was produced and is shown in the following figure. There are three main “actors”:    
- Person Agent: This represents the passenger    
- Vehicle: This is the vehicle which moves the passenger.  Typically this will be a bus or MRT train   
<p align="center">
  <img src="images/UseCaseofTrips.png" alt="Use case of trips made by a single person in a day" />
</p>   
The use case is summarised in the following table   
      
| Name | Description |    
|---|---|   
| Primary FLow |  |    
| P01: Agent performs tour planning | At the start of the day the person agent determines all the activities and trips that they will make during the day.  This will include the approximate start time of each trip |    
| P.02: Agent perform pre trip planning | When a trip is about to begin the agent determines the mode and route they are going to take as well as the exact departure time. |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    
| Name | Description |    

 