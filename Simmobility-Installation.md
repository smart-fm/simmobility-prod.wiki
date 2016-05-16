SimMobility installation in Linux is carried out using a built package (shell script). The package has deb files, which include third-party libraries used in SimMobility and SimMobility's source code.
After the installation, the user can run SimMobility from the console, and reuse source code to do some customized application.

# Instructions

> NOTE: This method is applicable to Ubuntu 14.04 

**Step 1**
Download the [installation packages](https://drive.google.com/file/d/0B-3PW57yvvD8WllTTWxVNkF1bnc/view?usp=sharing) to your local machine (it can be in `/home/<user>/Downloads`

**Step 2**

**step 3**
 and run the installation script on the console. In the installation package, new user just need run one shell script, which will help complete all the installation for the SimMobility. The installation script is named as ‘install.sh’. When user go to the packages’ folder, he just run the commands as following on the console:
<pre><code>chmod +x install.sh
sudo ./install.sh </code></pre>

After installation script execute, all the dependency libraries and SimMobility will be deployed on the local machine, you can run Simmobility or extend source code to do some customised application. The SimMobility will be installed in the folder ‘simmobility’ located in your home folder,  you can use the following command directly to go the SimMobility folder:
<pre><code>cd ~/simmobility</pre></code>

In the SimMobility folder, you can see two sub-folders, one is named as ‘exe’,which include executive files; the other is named as ‘source’, which include all the source code.

#Running SimMobility

SimMobility is a command-line application, typically a command-line application communicates with the console instead of graphical window. SimMobility read input parameter from the console and write out some information to the console, and finally generate some simulation result stored in the files. User can do the further processing from those statistics. The only one input parameter in SimMobility is configuration filename, in the configuration file, many elements are defined for simulation environment.  Run the following commands, you can experience how to run the SimMobility:
<pre><code>cd ~/simmobility/exe
./SimMobility_Medium data/simrun_MidTerm.xml
</pre></code>
 
When user start to run the SimMobility, you can see the runtime information on the console like as :
<pre><code>
>Using config file: data/simrun_MidTerm.xml
>Starting SimMobility, version 0:1
>Warning: No viable options for road_network schema file.
>Mid-term run mode: supply
>Agent Load order: database  
>XML (road network) schema file: <default>
>Loading Road Network from the database.
>Attempting to connect to database (generic)
>
>Success.
</pre></code>

