These are the values that are computed by the pre-day model when it is run in "logsum" mode. These values act as an input to the same pre-day model while it runs in "simulation" mode. The computed logsums are supplied to pre-day simulation through _simmob_mt_ as follows.   
  
```
<simmob_mt source="pgsql" database="fm_remote" credential="fm_remote_plain"/>
```   
     
The database and credential information of the database that contains the logsum values are mentioned in the above format. 
           