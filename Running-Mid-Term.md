SimMobility mid-term has three main components:
* preday  
* withinday
* supply

All three components are part of the same SimMobility code base and can be executed from the same SimMobility mid-term binary file with the command below.
```
./Release/SimMobility_Medium data/simulation.xml data/simrun_MidTerm.xml
```
Withinday and supply are always executed together. Preday is executed separately by simply switching a configuration setting in simrun_MidTerm.xml. Steps to set-up and run simmobility are available [here] (https://github.com/smart-fm/simmobility/wiki/Simmobility-Installation).

This document takes a closer look at running mid-term and explains the sequence of executions to be done to run one full cycle of preday, withinday+supply and feedback. The diagram below shows at a high level the sequence of executions to be done when running mid-term. It also shows the data transfers that take place after executing each component. 
The execution sequence is shown with solid arrows and the data flow is shown in dotted arrows.  
![mt_execution_seq_and_data_flow](images/mt_execution_seq_and_data_flow.png)

Each execution step is explained below along with corresponding config settings. 
### 1. Preday logsum
The choice (behavioral) models in preday are dependent on one another for [logsums] (https://github.com/smart-fm/simmobility/wiki/Logsums). Logsums are required from tour mode and mode-destination models and day pattern  models. Before running the preday to generate the activity schedules of each agent, we need to pre-compute logsums for those agents from these models. The logsums of an agent are later used to generate an activtiy schedule for the agent. Logsum computation is not required every time we run preday; it is required only if there are changes in population data or change of parameter values in models from which logsums are computed  

To run preday in logsum computation mode, we need to set the following config settings.  

In **simulation.xml**  
  * Make sure the database information and credentials for the population database and mid-term database is available and note the corresponding ids.   

In **simrun_MidTerm.xml**
  * change `mid_term_run_mode` to "preday"
  * provide the connection information and credentials for the population database in the `population_database` element. 
  * in the `network_database` element under the `system` section, provide connection information and credentials for the database with other required inputs like skim matrices, zonal data etc. Make sure that the logsum table exists in this database. The computed logsums will be output to this table. 
  * in the preday section, set `run_mode` to "logsum"
  * set the value for `threads` as per requirement. Preday is highly parallel. The more threads we specify, the faster it runs. However, number of threads must be limited by the user to the number of available CPU cores in the target computer.
  * provide the name of the logsum table (along with schema name) in `logsum_table` element.
  * set the path to the lua scripts and the names of the scripts to use in `model_scripts`

After setting the above configurations, the binary can be executed to compute logsums. The logsums are written to the logsum table specified in the configuration. Note that the table is truncated by the binary before any logsums are written to it. After the execution finishes, there will be a record with all logsum values in the logsum table for each agent in population.  

### 2. Preday simulation
Preday simulation mode takes the population, socio-demographics, zonal data, skim matrices and pre-computed logsums as input and generates the day activity schedule. The configuration settings for running preday simulation is listed below.  

In **simulation.xml**  
  * Make sure the database information and credentials for the population database and mid-term database is available and note the corresponding ids.   

In **simrun_MidTerm.xml**
  * change `mid_term_run_mode` to "preday"
  * provide the connection information and credentials for the population database in the `population_database` element. 
  * in the `network_database` element under the `system` section, provide connection information and credentials for the database with other required inputs like skim matrices, zonal data etc.
  * in the preday section, set `run_mode` to "simulation"
  * set the value for `threads` as per requirement. Preday is highly parallel. The more threads we specify, the faster it runs. However, number of threads must be limited by the user to the number of available CPU cores in the target computer.
  * provide the name of the logsum table (along with schema name) in `logsum_table` element. Logsums will be read from this table. 
  * set the path to the lua scripts and the names of the scripts to use in `model_scripts`

After setting the above configurations, the binary can be executed to generate the activity schedule for each individual in the population. The activity schedules are written to _activity_schedule_ csv file. This file is in the same format as the database [table](https://github.com/smart-fm/simmobility/wiki/Day-activity-schedule).

#### load_das()
After obtaining the activity schedules in the csv file, we need to upload this into the simmobility database so that withinday and supply can use it to simulate the trips and activities of the agents. Also, there are a couple of modes namely "Car Sharing 2" (driver plus one passenger) and "Car Sharing 3" (driver plus two or more passengers) predicted by preday as travel modes for some trips of agents. However, we do not know which agent would be the driver and who would be the passengers sharing the car. Withinday and supply is coded to create cars only for those trips with "Car" as the mode. In order to get the number of cars on the network correct, we switch the travel mode of random one-half of trips with "Car sharing 2" mode and random one-third of "Car Sharing 3" mode to "Car" in the activity schedule. The remaining "

We have a postgresql function named `load_das` which helps us to do this. This function,
* creates the day activity schedule table with the supplied name
* imports the supplied csv file into the table
* creates necessary indexes on the table or better query performance 
* switches random half of "Car Sharing 2" mode to "Car"
* switches random one-third of "Car Sharing 3" mode to "Car"

This function accepts two arguments.  
1. path - the full path of the activity schedule CSV file to import along with the file name.   
2. das_tablename - the name of the activity schedule table to create.   

**NOTE**  
1. The activity schedule CSV file needs to be in the same computer where the database is hosted. If preday was run by connecting to a remote database server, we need to copy the csv to the database server and provide the path on the server as the first argument.  
2. A table is created in the _demand_ schema with the name provided as the second argument. If there is a table with the same name it will be dropped. Double check the name before running this function. 

**Example**  
The function can be executed as follows.
```sql
select * from load_das('/full/path/to/file/filename', 'das_example');
```

