### The full pathset for private & public route choice.
   The full pathset from all nodes to all nodes are generated and stored in database. the total size of full private pathset is about 1.6 TB. Because the data size is so huge for private & public pathset, the query processing will consume a lot of time. In order to speed up query time for pathset, a cache table is introduced to store most frequently used data. When to query pathset for a particular O-D pair, the cache table is checked first, if the corresponding data is found,  the pathset data directly is returned from the cache table rather than original pathset table is checked every time. otherwise if the corresponding data can not be found in the cache table, the original pathset table get checked and store the result to the cache table at the same time. The two interfaces functions are provided to access private & public pathset respectively.

### The query function for full private pathset. The function name is as following:
                 ```
                 get_pvt_pathset_full
                 ```
   
The above function can be used to query private pathset for any O-D pairs existed in entire road network of Singapore. This function will try to find the result from the cache table named like 'pvt_path', if no found, this function will continue query data from original private pathset tables. From above mechanism, we can understand the cache table's size will directly affect the total running-time for simulation because most data will be retrieved from the cache table. The two-steps accession to database for private pathset greatly improve the query speed. The experiment show that 24 hours simulation need about 4 hours to complete. but if the cache table do not exist and the pathset are retrieved from original private pathset table every time, the total running-time need 21 hours to complete 24 hours simulation. 

