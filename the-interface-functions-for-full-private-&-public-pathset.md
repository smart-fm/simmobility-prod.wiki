### The full pathset for private & public route choice.
   The full pathset from all nodes to all nodes are generated and stored in database. the total size of full private pathset is about 1.6 TB. Because the data size is so huge for private & public pathset, the query processing will consume a lot of time. In order to speed up query time for pathset, a cache table is introduced to store most frequently used data. When to query pathset for a particular O-D pair, the cache table is checked first, if the corresponding data is found,  the pathset data directly is returned from the cache table rather than original pathset table is checked every time. otherwise if the corresponding data can not be found in the cache table, the original pathset table get checked and store the result to the cache table at the same time. The two interfaces functions are provided to access private & public pathset respectively.

### The query function for full private pathset. The function name is as following:
                 ```
                 get_pvt_pathset_full
                 ```



> NOTE: The following instructions works for Ubuntu version 14.04 or higher  

1. Download the SimMobility [executable] (https://drive.google.com/open?id=0B3DGIMFTIkyObVVnaHRpSS0zMzA).        **NOTE**: Only the mid-term executable is provided for now. Rail transit implementation is not included in this executable since it is still under development. 
2. In a terminal, run the following command:  
   ```
   sudo apt-get install libtinyxml-dev libpq-dev xsdcxx liblua5.2-dev g++ cmake libcppunit-dev libjsoncpp-dev
   ```
3. Obtain permission to run the binary. In the *simmobility* directory, run the following command in a terminal:     
   ```
   chmod +x ./Release/SimMobility_Medium
   ```
4. Run SimMobility from the *simmobility* directory:  
   ```
   ./Release/SimMobility_Medium data/simulation.xml data/simrun_MidTerm.xml
   ```
5. File any issues on [issue tracker] (https://github.com/smart-fm/simmobility/issues) on GitHub.  