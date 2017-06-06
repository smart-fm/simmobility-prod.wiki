### Instructions to install and execute SimMobility
> NOTE: The following instructions works for Ubuntu version 14.04 or higher  

1. Download the SimMobility [executable](https://drive.google.com/open?id=0B3DGIMFTIkyObVVnaHRpSS0zMzA).        **NOTE**: Only the mid-term executable is provided for now. Rail transit implementation is not included in this executable since it is still under development. 
2. In a terminal, run the following command:  
   ```
   sudo apt-get install libtinyxml-dev libpq-dev xsdcxx liblua5.2-dev g++ cmake libcppunit-dev libjsoncpp-dev libglpk-dev libsoci-dev 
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