## Pathset generation steps  
### 1. Fetch ODs  
The following queries extract distinct OD pairs from the day activity schedule for which paths are to be generated and copies those OD pairs into a file.  

**PT**  
We take all ODs for which there are trips with a public transit mode (bus travel or train).
```sql 
copy (select distinct prev_stop_location, stop_location from demand.<das_table_name> where stop_mode in ('BusTravel', 'MRT') ) to '/path/to/ptodfile' csv;  
```

**Private**  
We take all ODs for which there are trips without a public transit mode. Note that we will get ODs even for modes like walk, car sharing etc., for which we don't need pathsets. There is no harm in generating paths for some additional ODs which may be useful later when re-routing is fully implemented. If you want ODs just for those trips which involve a private vehicle (car, motorcycle, taxi etc.), you must enumerate the modes you want in the where clause accordingly. 
```sql 
copy (select distinct prev_stop_location, stop_location from demand.<das_table_name> where stop_mode not in ('BusTravel', 'MRT') ) to '/path/to/pvtodfile' csv;  
```

