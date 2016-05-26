SimMobility installation in Linux is carried out using a built package (shell script). The package has deb files, which include third-party libraries used in SimMobility and SimMobility's source code.
After the installation, the user can run SimMobility from the console, and reuse source code to do some customized application.

# Instructions

> NOTE: This method is applicable to Ubuntu 14.04 

**Step 1**

Download the [installation packages](https://github.com/smart-fm/simmobility/blob/master/installation%20packages.tar.gz?raw=true) to your local machine (it can be in `/home/<user>/Downloads`).

**Step 2**

Extract the contents of the downloaded zip file using the file manager or the terminal (`unzip packages.zip -d destination_folder`) and open the extracted folder.

**Step 3**

Run the installation script in the terminal, `install.sh`, by runing:
<pre><code>chmod +x install.sh
sudo ./install.sh </code></pre>


SimMobility will be installed in folder `simmobility` located in your home folder,  you can use the following command directly to go to the SimMobility folder:
<pre><code>cd ~/simmobility</pre></code>

In the SimMobility folder, you can see two sub-folders, one is named as `exe`, which contains the executable files; the other is named as `source`, which contains the source code.

#Running SimMobility

SimMobility is a command-line application. For output visualization please see **XXXXXXXXX MISSING LINK XXXXXXXX**. 
To run the mid-term simulator, use the following commands:
<pre><code>cd ~/simmobility/exe
./SimMobility_Medium data/simulation.xml data/simrun_MidTerm.xml
</pre></code>

Similarly, the short-term simulator can be executed as follows:
<pre><code>cd ~/simmobility/exe
./SimMobility_Short data/simulation.xml data/simrun_ShortTerm.xml
</pre></code>
 
Information on the simulation run is provided through the console, e.g.:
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

