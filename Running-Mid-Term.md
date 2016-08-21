SimMobility mid-term has three main components:
* preday  
* withinday
* supply

All three components are part of the same SimMobility code base and can be executed from the same SimMobility mid-term binary file. Withinday and supply are always executed together. Preday is executed separately by simply switching a configuration setting in simrun_MidTerm.xml. Steps to set-up and run simmobility are available [here] (https://github.com/smart-fm/simmobility/wiki/Simmobility-Installation).   

This document takes a closer look at running mid-term and explains the sequence of executions to be done to run one full cycle of preday, withinday+supply and feedback. The diagram below shows at a high level the sequence of executions to be done when running mid-term. It also shows the data transfers that take place after executing each component. 
The execution sequence is shown with solid arrows and the data flow is shown in dotted arrows.  
![mt_execution_seq_and_data_flow](images/mt_execution_seq_and_data_flow.png)

### 1. Preday logsum
The choice (behavioral) models in preday are dependent on one another for [logsums] (https://github.com/smart-fm/simmobility/wiki/Logsums). Logsums are required from tour mode and mode-destination models and day pattern  models. Before running the preday to generate the activity schedules of each agent, we need to pre-compute logsums for those agents from these models. The logsums of an agent are later used to generate an activtiy schedule for the agent. Logsum computation is not required every time we run preday. It is required if there are 
* changes in population data
* change of parameter values in models from which logsums are computed
