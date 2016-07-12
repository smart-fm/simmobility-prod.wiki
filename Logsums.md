**Definition:** The logsum of a choice model is given by the equation,   
logsum<sub>i</sub> = log(sum(exp(v<sub>ij</sub>)))  
where,  
* i represents i<sup>th</sup> individual,
* j is the index of an choice-alternative of the model; the sum in the above eqn is taken over all alternatives of the model.

Preday has a chain of choice models. When we generate activity schedules for an individual, these choice models are executed one after the other in a sequence. The choices made by each model help cumulatively to build a complete [activity schedule](https://github.com/smart-fm/simmobility/wiki/Day-Activity-Schedule) for the individual for an entire day.  

However, some of these choice models use **logsums** from models which will be executed later in the chain of models. For example, the day-pattern binary model, which decides whether the person must stay at home or do activities in the day, needs logsums from the day-pattern tour and day-pattern stops models. Both of these models are executed after the day-pattern binary model.  

Therefore, given a population for which a day activity schedule needs to be generated, we pre-compute all necessary logsums for each individual in the population from pertinent models in the _logsum_ mode of preday and store these values in a separate table in the demand schema of our simmobility database. These pre-computed logsums are then loaded as input for the generating the activity schedules in the _simulation_ mode of preday. Any choice model which needs a logsum can now just look-up this table of pre-computed logsums.  

The data source of the logsum table is specified in the _simmob_mt_ element of simrun_MidTerm.xml file.
```xml
<simmob_mt source="pgsql" database="fm_remote" credential="fm_remote_plain"/>
```   
The database connection and credential information of the database that contains the logsum values are specified in the same element. 
           