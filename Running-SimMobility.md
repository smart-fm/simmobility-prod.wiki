To build SimMobility, please refer to the [New Developer's Guide](New-Developers'-Guide).

**Short Term**

|   | Scenario                       | Configuration                                                                                                                                                                             |
|---|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | With AMOD                      | In the amodcontroller section in the short-term specific configuration file, set enabled="true"                                                                                           |
| 2 | Without AMOD                   | In the amodcontroller section in the short-term specific configuration file, set enabled="false"                                                                                          |
| 3 | With FMOD                      | In the fmodcontroller section in the short-term specific configuration file, set enabled="true". Also specify the path of map file and requests files in the respective value attributes. |
| 4 | Without FMOD                   | In the fmodcontroller section in the short-term specific configuration file, set enabled="false"                                                                                          |
| 5 | With Public Transport (Bus)    | In the short-term specific configuration file, set enabled="true" under the sections labelled 'busController' and 'public_transit'.                                                      |
| 6 | Without Public Transport (Bus) | In the short-term specific configuration file, set enabled="false" under the sections labelled 'busController' and 'public_transit'.                                                      |



**Mid Term**  
The sequence of execution and steps to run various components of mid-term are explained in detail the the [running mid-term](https://github.com/smart-fm/simmobility/wiki/Running-Mid-Term) page.

|    | Scenario                          | Configuration                                                                                 |
|----|-----------------------------------|-----------------------------------------------------------------------------------------------|
| 1  | With Public Transport (Bus)       | In the busController section in the mid-term specific configuration file, set enabled="true"  |
| 2  | Without Public Transport (Bus)    | In the busController section in the mid-term specific configuration file, set enabled="false" |
| 3  | With incidents(MRT disruption)    | In the incidents section in the mid-term specific configuration file, set enabled=”true”      |
| 4  | Without incidents(MRT disruption) | In the incidents section in the mid-term specific configuration file, set enabled=”false”     |
| 5 | PreDay Logsum                     | Set **run_modevalue="logsum"** in preday section of Simrun_MidTerm.xml                           |
| 6  | Pathset generation                | https://github.com/smart-fm/simmobility/wiki/Pathset-generation                               |
| 7  | Preday                            | **mid_term_run_mode value="preday"** in simrun_MidTerm.xml                                     |
| 8  | Withinday + supply                | **mid_term_run_mode value="withinday"** in simrun_MidTerm.xml                                  |

**Using HPC (Singapore)**  
To run SimMobility ST or MT in HPC follow the steps:  
1 Get HPC account from Cecille Maquito (must be FM Staff).  
2 On terminal:  
2.1 Login  
2.1.1 ssh <user>@172.25.184.156
2.2.1 Input password  
2.2 Clone SimMobility to HPC  
2.2.1 -S git clone  https://github.com/smart-fm/simmobility.git <folder>  
2.2.2 mkdir Release  
2.2.3 cd Release  
2.2.4 cmake ../ -DCMAKE_BUILD_TYPE:STRING=Release -DBUILD_SHORT:BOOL=OFF -DBUILD_MEDIUM:BOOL=ON -DBUILD_LONG:BOOL=OFF -DBUILD_TESTS:BOOL=OFF -DBUILD_TESTS_LONG:BOOL=OFF  
2.2.5 make -j20  
2.3 Run job script (download [here](https://www.dropbox.com/s/1spycx76ygfy267/jobscript.sh?dl=0) and put it in the "Basic" folder)  
2.3.1 Edit job script file: vi josbscript.sh  
2.3.2 To schedule: qsub jobscript.sh  
2.3.3 To check status, use: qstat (or qstat -f) jobscript.sh  
