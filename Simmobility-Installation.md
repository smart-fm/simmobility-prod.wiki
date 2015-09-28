SimMobility Installation

Introduction 
    Introduction The installation package helps new user to complete the installation on the Linux. The package has 15 deb files, which include 14 third-party libraries used in SimMobility and source code. After the installation, the user can run SimMobility on the console, and still can reuse source code to do some customised application.

Run the installation script on the console
   In the installation package, new user just need run one shell script, which will help complete all the installation for the SimMobility. The installation script is named as ‘install.sh’. When user go to the packages’ folder, he just run the commands as following on the console:
**chmod +x install.sh**
**sudo ./install.sh **

   After installation script execute, all the dependency libraries and SimMobility will be deployed on the local machine, you can run Simmobility or extend source code to do some customised application. The SimMobility will be installed in the folder ‘simmobility’ located in your home folder,  you can use the following command directly to go the SimMobility folder:
    cd ~/simmobility

  In the SimMobility folder, you can see two sub-folders, one is named as ‘exe’,which include executive files; the other is named as ‘source’, which include all the source code.

Run the SimMobility on the console
    SimMobility is a command-line application, typically a command-line application communicates with the console instead of graphical window. SimMobility read input parameter from the console and write out some information to the console, and finally generate some simulation result stored in the files. User can do the further processing from those statistics. The only one input parameter in SimMobility is configuration filename, in the configuration file, many elements are defined for simulation environment.  Run the following commands, you can experience how to run the SimMobility:
cd ~/simmobility/exe
./SimMobility_Medium data/simrun_MidTerm.xml
 
    When user start to run the SimMobility, you can see the runtime information on the console like as :
    Using config file: data/simrun_MidTerm.xml
Starting SimMobility, version 0:1
Warning: No viable options for road_network schema file.
Mid-term run mode: supply
Agent Load order: database  
XML (road network) schema file: <default>
Loading Road Network from the database.
Attempting to connect to database (generic)
>Success.

    After SimMobility complete simulation job defined in the configuration file, it will exit automatically, at the same time, user can see the simulation result stored in the files like out.txt, *.csv.

Input and output introduction for the SimMobility

SimMobility Input
   SimMobility as a command line application will read input parameter from the console, the only input parameter for the SimMobility is the configuration filename, SimMobility will do the corresponding job depending on the definition in the configuration file which is in XML format.
    The configuration file is stored in the ‘data’ folder, normally its name is simrun_MidTerm.xml for Medium-term simulation, and simrun_ShortTerm.xml for short-term simulation.The configuration filename will be given when you want to run the SimMobility for mid-term simulation, for example :
        ./SimMobility_Medium data/simrun_MidTerm.xml

   From the above command line, you can see two parts : first is executable application; second is configuration filename.

SimMobility Output
    SimMobility as a transportation tool will generate traffic simulation result, which include traffic flow, density, speed and statistics. SimMobility normally can produce two types result : animated result in txt file and numerical result in csv files. Animated result can help user quickly assess the traffic performance in the visualization, however the numerical result can help user get more detail information about traffic conditions and help user to analyze traffic model.
     The animated result is stored in the file ‘out.txt’, which can be opened in the visualization tool. The numerical results will record more details about traffics: travel time, journey time, denied boarding, stop time, loop detector ,etc.  those statistics are stored in some csv files.

Configuration introduction for the SimMobility
     The configuration file define many app settings for building simulation environment, which include data source, simulation time, starting time, threads’ numbers for the processing, etc. following will introduce some major elements in the configuration file :
The section <constructs>. This section will define various database connections, used to load road network and demand.

The element <databases> define all database connection, which looks something like :
<database id="fm_remote" dbtype="postgres">
     <host value="172.25.184.48"/>
     <port value="5432"/>
     <dbname value="simmobility_db_2014"/>
 </database> 

     

2. The element <db_proc_groups> group all stored procedures, used to load network, activities schedules, bus trips, etc. which looks like :
            <proc_map id="withinday" format="aimsun">
                <mapping name="node" procedure="get_updated_node_sg()"/>
                <mapping name="section" procedure="get_updated_section_sg()"/>
        ...
            </proc_map>        
         
3. The element <credentials> define login credential for database connection, used to provide username and password when connecting database, which looks like as :
<plaintext-credential id="fm_remote">
            <username value="postgres"/>
            <password value="password"/>
</plaintext-credential>

    The above sections define database connection, finally the following tags determine which construct is really used to connect database and load data:
<network_database database="fm_remote" credentials="fm_remote" proc_map="withinday"/>

  The section <simulation>. this section define all parameters used to do the simulation.

The element <total_runtime> define how much time SimMobility will simulate, for example the following definition means total simulation time is one hour.
<total_runtime      value="60"      units="minutes" />

2. The element <start_time> define the starting time when doing the simulation, the format is HH:MM:SS. For example, the following definition means the starting time is 8 AM :
<start_time     value="08:00:00" />

The section <workers> define the parameters for parallel processing, The SimMobility is a multi-threaded application, user can define threads’ number to gain good performance on the multi-cores machine. For example, the following definition means that 10 threads are used to parallelly process persons which represent drivers, pedestrian, passenger and so on, 1 threads is used to process traffic signals. 
            <workers>
                <person count="10" granularity="5 second"/> 
                <signal count="1" granularity="5 second"/> 
               </workers>

 The section <<load_agents> assign the order in which the agents are loaded into the simulation, the value should be one of database, drivers, pedestrians, passenger, if the value is database, SimMobility will load the demand from database; if the value is drivers, SimMobility will loads the demands defined in the following tags <drivers>. for example the following definition will load the agents from the database.
        <load_agents order="database"/>
    
          
Compile the source code and run SimMobility in Eclipse CDT

      After installing the packages, user can find the source code in the folder ‘~/simmobility/source’. so user can edit and compile the source code in the eclipse with plugin CDT. Open Eclipse and click on "File" then "Import...", then choose "Existing Projects into Workspace" from the "General" tab. 

      In this new dialog, select "Browse" from the line "Select root directory" and browse to the folder "dev" in the main source folder. You should see several projects, including "Basic", which contains the main Sim Mobility code. 

  









   Click "Finish" when you have selected the projects you want to import.
Once the project(s) has loaded, you should see "Basic" on the left in the Project Explorer. Double-click on this, and the various folders and files in the project will be visible. Double-click on "main.cpp" to open the primary source file for Sim Mobility.
 

if you are not familiar with Eclipse, you should take some time to read up on it --there are some excellent Eclipse guides on the web. There are a few things you may consider in addition:
Eclipse tries to constantly build your project as you are coding. You may find this restrictive; in that case click "Project" and then un-tick "Build automatically". Now, you will have to choose "Project->Build Project" every time you want to compile your new code.
Eclipse uses "make", which tries to only rebuild the files that need rebuilding. Obviously, C++ is a very complicated language, and things such as macros and templates occasionally trip make up. In that case, right-click on your project in the Project Explorer and choose "Clean Project". This will remove all object files and will force a full rebuild.
     After loading SimMobility project into Eclipse, user can building SimMobility. first user need generate Makefiles by CMake.SimMobility uses the "CMake" build system internally. Most of the details of this are hidden by Eclipse. Still, you should be aware of a few things. First, CMake is used to generate the Makefiles which Eclipse then uses to build the project. Any file named CMakeLists.txt is a CMake file. To force CMake to run, click on "Window -> Show View -> Make Targets" in Eclipse. Then, expand the "Basic" project, right-click on CMake [D.2] Medium and choose "Build Target".

       user can see following information in the output console, when you see ‘Generating done’, that means all dependency libraries can be found in your machine, you can start to build SimMobility
13:45:30 **** Build of configuration Debug for project Basic ****
cmake -E chdir /home/fm-simmobility/simmobility/source/dev/Basic/Debug cmake ../ -DCMAKE_BUILD_TYPE:STRING=Debug -DBUILD_SHORT:BOOL=OFF -DBUILD_MEDIUM:BOOL=ON -DBUILD_LONG:BOOL=OFF -DBUILD_TESTS:BOOL=OFF
-- The C compiler identification is GNU 4.8.4
-- The CXX compiler identification is GNU 4.8.4
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Boost version: 1.54.0
-- Found the following Boost libraries:
--   system
--   thread
--   filesystem
--   serialization
--   date_time
--   chrono
-- Found the TinyXML library at /usr/lib/x86_64-linux-gnu/libtinyxml.so
-- Found the TinyXML headers at /usr/include
-- XSD found.
-- XercesC was found
-- Found JSONCpp: /usr/lib/x86_64-linux-gnu/libjsoncpp.so and /usr/include/jsoncpp
-- Found the SOCI library at /usr/lib/libsoci_core.so
-- Found the SOCI headers at /usr/local/include/soci
-- Found the SOCI PostgreSQL library at /usr/lib/libsoci_postgresql.so
-- Found the SOCI PostgreSQL headers at /usr/local/include/soci/postgresql
-- Boost version: 1.54.0
-- Found the following Boost libraries:
--   regex
-- Boost version: 1.54.0
-- Found the following Boost libraries:
--   random
-- Found JSONCpp: /usr/lib/x86_64-linux-gnu/libjsoncpp.so and /usr/include/jsoncpp
-- Found the LUA library at /usr/lib/x86_64-linux-gnu/liblua5.2.so
-- Found the LUA headers at /usr/include/lua5.2
-- Found the MONGOCLIENT library at /usr/lib/libmongoclient.a
-- Found the MONGOCLIENT headers at /usr/include/mongo/client
-- Looking for include file pthread.h
-- Looking for include file pthread.h - found
-- Looking for pthread_create
-- Looking for pthread_create - not found
-- Looking for pthread_create in pthreads
-- Looking for pthread_create in pthreads - not found
-- Looking for pthread_create in pthread
-- Looking for pthread_create in pthread - found
-- Found Threads: TRUE  
-- Could NOT find Doxygen (missing:  DOXYGEN_EXECUTABLE)
-- Configuring done
-- Generating done
-- Build files have been written to: /home/fm-simmobility/simmobility/source/dev/Basic/Debug
13:45:32 Build Finished (took 1s.411ms)


  When makefiles are generated by cmake successfully, user can build SimMobility by clicking ‘Build Project’ menu.

  After building source code successfully, you should take the time now to create a "Run Configuration", which will help you manage your own experiment runs.
Click on "Run->Run Configurations...". You should see a box with several options. Double-click on "C++ Application" and Eclipse will try to guess the configuration you want.



Now, go back into the Run Configurations dialog, select your "Basic Debug" configuration, and click on the "Arguments" tab. Here, you can specify the command-line arguments the simulator will receive using the "Program Arguments" box. The first parameter specifies the config file to use to set up the simulation.
Add the following one parameters to your Program Arguments tab and run the simulation again, you can see the same output as you run using command line on the console.


