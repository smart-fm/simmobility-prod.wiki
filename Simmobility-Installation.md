SimMobility Installation

Introduction 
    Introduction The installation package helps new user to complete the installation on the Linux. The package has deb files, which include third-party libraries used in SimMobility and SimMobility's source code. After the installation, the user can run SimMobility on the console, and still can reuse source code to do some customised application.

Before you run installation, you can download the [installation packages](https://drive.google.com/file/d/0B-3PW57yvvD8WllTTWxVNkF1bnc/view?usp=sharing) to your local machine and run the installation script on the console. In the installation package, new user just need run one shell script, which will help complete all the installation for the SimMobility. The installation script is named as ‘install.sh’. When user go to the packages’ folder, he just run the commands as following on the console:
#####  chmod +x install.sh
##### sudo ./install.sh 

   After installation script execute, all the dependency libraries and SimMobility will be deployed on the local machine, you can run Simmobility or extend source code to do some customised application. The SimMobility will be installed in the folder ‘simmobility’ located in your home folder,  you can use the following command directly to go the SimMobility folder:
##### cd ~/simmobility

  In the SimMobility folder, you can see two sub-folders, one is named as ‘exe’,which include executive files; the other is named as ‘source’, which include all the source code.

Run the SimMobility on the console
    SimMobility is a command-line application, typically a command-line application communicates with the console instead of graphical window. SimMobility read input parameter from the console and write out some information to the console, and finally generate some simulation result stored in the files. User can do the further processing from those statistics. The only one input parameter in SimMobility is configuration filename, in the configuration file, many elements are defined for simulation environment.  Run the following commands, you can experience how to run the SimMobility:
##### cd ~/simmobility/exe
#####./SimMobility_Medium data/simrun_MidTerm.xml
 
When user start to run the SimMobility, you can see the runtime information on the console like as :

    Using config file: data/simrun_MidTerm.xml

    Starting SimMobility, version 0:1`

    Warning: No viable options for road_network schema file.

    Mid-term run mode: supply

    Agent Load order: database  

    XML (road network) schema file: <default>

    Loading Road Network from the database.

    Attempting to connect to database (generic)

    >Success.


