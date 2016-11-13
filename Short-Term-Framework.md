<p align="center">
  <img src="images/ST_framework.jpg" alt="framework image" />
</p>

SimMobility Short-term (ST) is an agent-based, multi-modal microscopic simulator where agents' movements are captured at a very fine resolution (up to 100 milliseconds). SimMobility ST comprises three components. The microscopic movement module is responsible for advancing drivers, pedestrians and goods on the transportation network according to their respective behavioral and decision models. The control and management module simulates the control centers, such as traffic and parking control, bus control, rail control, autonomous fleet control, logistic control, etc. The outcomes of these control actions will influence an agent's movement decisions, path choices and other related decisions in the movement simulator. Within the control and management module, different control centers may be considered and replicated. At the current state of the simulator, the service controller and the traffic management controller are operational as described below. On-going efforts are being made in the development of the freight controller using detailed freight and logistic data. The third component is the communication network simulator, which simulates agent-to-agent communications. The information can be passed from one agent to another via the mobile communication or via vehicle-to-vehicle communication or maybe via vehicle-to-infrastructure communication. The communication network simulator is responsible for simulating the physical communication network (for example, a wireless network), and agents simulated within microscopic traffic network will use this simulated network to pass information between them. This will help the agents to get the realistic communication network, which will handle the message delivery delay or coverage.  

***

**Full framework of SimMobility Short-term**
* [Main modules] (https://github.com/smart-fm/simmobility/wiki/Framework-of-Short-term)
   - [Microscopic Traffic Simulator] (https://github.com/smart-fm/simmobility/wiki/MicroscopicTrafficSimulator) 
   - [Control and Operation Systems] (https://github.com/smart-fm/simmobility/wiki/ControlandOperationSystems) 
   - [Communication Network Simulator] (https://github.com/smart-fm/simmobility/wiki/CommunicationNetworkSimulator) 
* [System Architecture] (https://github.com/smart-fm/simmobility/wiki/SystemArchitecture) 
* [Data Management] (https://github.com/smart-fm/simmobility/wiki/DataManagement) 

**Modelling logic of SimMobility Short-term**
* [Travel Demand]
* [Agents Movement]
* [Reaction Time] (https://drive.google.com/open?id=0B7nY3SIrOWlSTXVZWl9kNmpITTg)
* [Acceleration Model]
* [Lane-changing Model]
* [Intersection Behavior]
* [Route-choice Behavior]
* [Parking supply]

**Calibration of SimMobility Short-term**
* [Calibration Framework] (https://github.com/smart-fm/simmobility/wiki/Calibration-framework)
* [Calibration Result]

**Smart Mobility in SimMobility**
* [AMOD] 
* [FMOD]


