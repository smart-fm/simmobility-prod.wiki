The population data from SimMobility LT is an input for MT preday models. This data is kept within the long-term database.  
The source of population data is specified in the _population_ element in _simrun_MidTerm.xml_.   
```xml
<population source = "pgsql" database= "database_id" credential= "credential_id" />
```
The database connection information and credentials are supplied by specifying the _database_id_ - the id of the  database element in simulation.xml pointing to the correct LT database holding population data, and _credential_id_ - the id of the credentials element in simulation.xml holding the correct login credentials for the same LT database.