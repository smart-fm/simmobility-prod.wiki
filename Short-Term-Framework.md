* SimMobility Short-term (ST) is an integrated microscopic mobility simulator. By integrated, we mean the nature of its models, input/outputs, simulated components and code-base that is specifically design to be integrated within a multiscale agent- and activity-based simulation platform. By microscopic, we mean that both the demand (agents and its vehicles) and the supply (their movement on the network) are microscopic. Finally, by mobility, we emphasis on the multimodality of current and the need for a capability of flexible simulation of innovative transportation services such as on-demand and smart mobility solutions. 
* SimMobility ST aims at simulating the movement of agents (traffic, transit, pedestrians and goods) and the decisions and operation of control centers, within one day. It also allows for a modular integration of specific behaviors associated with new mobility services and transportation modes. Its modelling framework and system architecture are presented here in Wiki, reporting its successful calibration for Singapore and its use in several mobility applications. 

<p align="center">
  <img src="images/STwiki_STframework.png" alt="ST framework" />
</p>

**Full framework of SimMobility Short-term**
* [Main modules] (https://github.com/smart-fm/simmobility/wiki/Framework-of-Short-term)
   - [Microscopic Traffic Simulator] (https://github.com/smart-fm/simmobility/wiki/MicroscopicTrafficSimulator) 
   - [Control and Operation Systems] (https://github.com/smart-fm/simmobility/wiki/ControlandOperationSystems) 
   - [Communication Network Simulator] (https://github.com/smart-fm/simmobility/wiki/CommunicationNetworkSimulator) 
* [System Architecture] (https://github.com/smart-fm/simmobility/wiki/SystemArchitecture) 
   - [Parallel Computing] (https://github.com/smart-fm/simmobility/wiki/ParallelComputing) 
   - [Distributed Computing] (https://github.com/smart-fm/simmobility/wiki/DistributedComputing)
   - [Visualizer] (https://github.com/smart-fm/simmobility/wiki/Visualizer) 
   - [Data management] (https://github.com/smart-fm/simmobility/wiki/DataManagement) 

**Modelling logic of SimMobility Short-term**
* [Travel Demand] (https://github.com/smart-fm/simmobility/wiki/TravelDemand) 
* [Agents Movement] (https://github.com/smart-fm/simmobility/wiki/AgentsMovements) 
* [Reaction Time] (https://drive.google.com/open?id=0B7nY3SIrOWlSTXVZWl9kNmpITTg)
* [Acceleration Model] (https://github.com/smart-fm/simmobility/wiki/AccelerationModel)
   * [Acceleration Decision] (https://github.com/smart-fm/simmobility/wiki/AccelerationDecision) 
   * [Acceleration Regimes Description] (https://github.com/smart-fm/simmobility/wiki/AccelerationRegimesDescription)
   * [Auxiliary Functions] (https://github.com/smart-fm/simmobility/wiki/AuxiliaryFunctions)
   * [Acceleration Parameter Definition] (https://github.com/smart-fm/simmobility/wiki/AccelerationParameterDefinition)
* [Lane-changing Model]
   * [Vehicle State and Regime Variables] (https://github.com/smart-fm/simmobility/wiki/VehicleStateRegimeVariables) 
   * [Lane Choice Model]
   * [Executing the Lane Change]
   * [Auxiliary Functions]
   * [Gap Model]
   * [Lane Changing Parameters]
* [Intersection Behavior]
* [Route-choice Behavior]
* [Parking supply]

**Calibration of SimMobility Short-term**
* [Calibration Framework] (https://github.com/smart-fm/simmobility/wiki/Calibration-framework)
* [Calibration Result]

**Smart Mobility in SimMobility**
* [AMOD] 
* [FMOD]


