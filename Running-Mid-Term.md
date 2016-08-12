SimMobility mid-term has three main components:
* preday  
* withinday
* supply

All three components are part of the same SimMobility code base and can be executed from the same SimMobility mid-term binary file. The withinday and supply components are always executed together. The preday component is executed separately by simply switching the configuration settings in simrun_MidTerm.xml. Steps to set-up and run simmobility are available [here] (https://github.com/smart-fm/simmobility/wiki/Simmobility-Installation).   

This document takes a closer look at running mid-term and explains the sequence of executions to be done to run one full cycle of preday, withinday+supply and feedback. The diagram below shows the sequence of executions to be done when running mid-term. It also shows the data transfers that take place after executing each component. 
The execution sequence is shown with solid arrows and the data flow is shown in dotted arrows.  
![mt_execution_seq_and_data_flow](images/mt_execution_seq_and_data_flow.png)