* SimMobility Short-term (ST) is an integrated microscopic mobility simulator. By integrated, we mean the nature of its models, input/outputs, simulated components and code-base that is specifically design to be integrated within a multiscale agent- and activity-based simulation platform. By microscopic, we mean that both the demand (agents and its vehicles) and the supply (their movement on the network) are microscopic. Finally, by mobility, we emphasis on the multimodality of current and the need for a capability of flexible simulation of innovative transportation services such as on-demand and smart mobility solutions. 
* SimMobility ST aims at simulating the movement of agents (traffic, transit, pedestrians and goods) and the decisions and operation of control centers, within one day. It also allows for a modular integration of specific behaviors associated with new mobility services and transportation modes. Its modelling framework and system architecture are presented here in Wiki, reporting its successful calibration for Singapore and its use in several mobility applications. 

<p align="center">
  <img src="images/STwiki_STframework.png" alt="ST framework" />
</p>

# Full framework of SimMobility Short-term
* [1. Link in Framework Section] (https://github.com/smart-fm/simmobility/wiki/LinkFrameworkSection) 
* [2. Main modules] (https://github.com/smart-fm/simmobility/wiki/Framework-of-Short-term)
   - [2.1 Microscopic Traffic Simulator] (https://github.com/smart-fm/simmobility/wiki/MicroscopicTrafficSimulator) 
   - [2.2 Control and Operation Systems] (https://github.com/smart-fm/simmobility/wiki/ControlandOperationSystems) 
   - [2.3 Communication Network Simulator] (https://github.com/smart-fm/simmobility/wiki/CommunicationNetworkSimulator) 
* [3. System Architecture] (https://github.com/smart-fm/simmobility/wiki/SystemArchitecture) 
   - [3.1 Parallel Computing] (https://github.com/smart-fm/simmobility/wiki/ParallelComputing) 
   - [3.2 Distributed Computing] (https://github.com/smart-fm/simmobility/wiki/DistributedComputing)
   - [3.3 Visualizer] (https://github.com/smart-fm/simmobility/wiki/Visualizer) 
   - [3.4 Data management] (https://github.com/smart-fm/simmobility/wiki/DataManagement) 

# Modelling logic of SimMobility Short-term
* [1. Link in Modelling Section] (https://github.com/smart-fm/simmobility/wiki/LinkModellingSection) 
* [2. Travel Demand] (https://github.com/smart-fm/simmobility/wiki/TravelDemand) 
* [3. Agents Movement] (https://github.com/smart-fm/simmobility/wiki/AgentsMovements) 
* [4. Reaction Time] (https://drive.google.com/open?id=0B7nY3SIrOWlSTXVZWl9kNmpITTg)
* [5. Acceleration Model] (https://github.com/smart-fm/simmobility/wiki/AccelerationModel)
   * [5.1 Acceleration Decision] (https://github.com/smart-fm/simmobility/wiki/AccelerationDecision) 
   * [5.2 Acceleration Regimes Description] (https://github.com/smart-fm/simmobility/wiki/AccelerationRegimesDescription)
   * [5.3 Auxiliary Functions] (https://github.com/smart-fm/simmobility/wiki/AuxiliaryFunctions)
   * [5.4 Acceleration Parameter Definition] (https://github.com/smart-fm/simmobility/wiki/AccelerationParameterDefinition)
* [6. Lane-changing Model]
   * [6.1 Vehicle State and Regime Variables] (https://github.com/smart-fm/simmobility/wiki/VehicleStateRegimeVariables) 
   * [6.2 Lane Choice Model]
   * [6.3 Executing the Lane Change]
   * [6.4 Auxiliary Functions]
   * [6.5 Gap Model]
   * [6.6 Lane Changing Parameters]
* [7. Intersection Behavior]
* [8. Route-choice Behavior]
* [Public Transit implementation in Short-term] (https://github.com/smart-fm/simmobility/wiki/Microscopic-Behaviour)
* [9. Parking supply]
   * [9.1 Parking infrastructure]
   * [9.2 Parking driving behavior]

# Calibration of SimMobility Short-term
* [Calibration Framework] (https://github.com/smart-fm/simmobility/wiki/Calibration-framework)
* [Calibration Result]

# Smart Mobility in SimMobility
* [Design of Controller]
* [AMOD] 
* [FMOD]

