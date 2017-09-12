### Instructions for installing and executing SimMobility

Note: if you are not using a Linux machine, please refer to [this page on VM installation](https://github.com/smart-fm/simmobility/wiki/Installing-Virtual-Machine) before proceeding:

The following instructions have been tested on Ubuntu 14.04 and 16.04. The pre-compiled executable may not always be the latest version. Therefore, in order to use the most current implementation, refer to the [New Developer's Guide][1] for instructions on building SimMobility from source and maintaining your installation.

1. Download the SimMobility executable.        **NOTE**: Only the mid-term executable is provided for now. Rail transit implementation is not included in this executable since it is still under development. 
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
5. File any issues on the GitHub [issue tracker][2].  

[1]: https://github.com/smart-fm/simmobility/wiki/New-Developers'-Guide
[2]: https://github.com/smart-fm/simmobility/issues