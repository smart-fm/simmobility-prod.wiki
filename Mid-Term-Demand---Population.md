This is the population data that is achieved from SimMobilityLT. This data is present in the database and its source is specified in _population_ in the _simrun_MidTerm.xml_ file. The format is as follows.  
    
`<population source = "pgsql" database= <database_id> credential= <credential_id> />`   
   
The database can be either postgres or MongoDB. If the DB is postgres, the source is specified as "pgsql" as shown above. If that is the case, the database and credential information are supplied from the same tag. If the DB is MongoDB, the source is specified as "mongodb". In this case, the mongo db collection that holds the population is specified in _mongo_collections_ as follows.   
   
```
<mongo_collections db_name="preday">   
     <mongo_collection name="population" collection=<population_data> /> 
     .
     .
</mongo_collections>  
```   
   