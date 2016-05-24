## Introduction
If you are a new developer, welcome to Sim Mobility! This page will help you get started with acquiring the source code, compiling it, and learning where to go for information on the various files and classes in the project.

## Installing Third-Party Libraries
SimMobility is being developed, compiled and tested in Debian based operating systems. Most developers in the team have Ubuntu running on their computers. If you are new to Linux, we recommend Ubuntu. SimMobility has been tested successfully on Debian and Linux Mint as well. If you have your own preference for the OS, feel free to work with it and let us know if you have managed to compile and run SimMobility on it. The instructions below will be easy to follow if you have Ubuntu. 

### The Easy Libraries
You will need the following libraries to compile Sim Mobility: 

* Tiny XML 
* SOCI (database access)
* SOCI PostgreSQL plugin 
* Boost::Thread 
* Boost::Random 
* Boost::System
* Boost::program_options
* Boost::MPI (optional)
* The Xerces-C XML parser (>2.6, or >3.0)
* CodeSynthesis: XSD  (>= V3.3.0)
* Json Cpp
* Lua
* MongoDB
* g++
* git
* cmake
* libcppunit-dev
* libglpk

Note: To build the unit tests you need cppunit lib.

On Ubuntu, most of these can simply be installed via apt-get. Open a console, and type:

```bash
sudo apt-get install libboost-all-dev libtinyxml-dev libpq-dev libxerces-c-dev libjsoncpp-dev xsdcxx liblua5.2-dev mongodb g++ git qgit cmake libcppunit-dev
```

Note: The version of boost must be 1.54 or higher. Install the libboost-all-dev metapackage only if you have a fairly recent version of Ubuntu. Please double check before installing.

### Installing boost
Boost version should be 1.54 or higher. Version 1.56 or higher is preferred if you require good runtime performance for short-term. If your package tool (apt-get) lists a lower version or if you need a specific (possibly higher than listed) version of boost, folow the instructions below.

### Ubuntu PPA
If you're using Ubuntu, you can install boost by adding the relevant repository and using apt-get. Either do the following or use the "From Source" method in the following section (not both!).

1. Add the PPA using the line below by replacing UBUNTUVERSION with your ubuntu version name, i.e., one of the following:
* trusty (14.04)
* wily (15.10)
* xenial (16.04)

```bash
deb http://ppa.launchpad.net/boost-latest/ppa/ubuntu UBUNTUVERSION main
```

For example, for Ubuntu 14.04, the command would be:

```bash
deb http://ppa.launchpad.net/boost-latest/ppa/ubuntu trusty main
```

This line needs to be added in the sources.list file. Locate the file, take a backup of it and add this line. Once the ppa is added, you can install boost via your favorite GUI package manager (e.g., synaptic) or from the command line via apt-get:

```bash
sudo apt-get update
sudo apt-get install libboost1.54-all-dev
```

Note:
After running <source lang="bash"> sudo apt-get update </source> you may receive an error like the following:

W: GPG error: http://ppa.launchpad.net trusty Release: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 0CFB84AE029DB5C7

This is a new feature of the apt-get system that guarantees the authenticity of servers for updating Debian.
Simply type the following commands, taking care to replace the number below with that of the key that was displayed in the error message:

```bash
gpg --keyserver pgpkeys.mit.edu --recv-key  0CFB84AE029DB5C7      
gpg -a --export 0CFB84AE029DB5C7 | sudo apt-key add -
```

and continue:

```bash
sudo apt-get update
sudo apt-get install libboost1.54-all-dev
```

with proper replacements for the boost version to be installed.

==== From Source ====
To install boost do the following:

1. Download from http://www.boost.org/users/history/


2. Go to where you downloaded the directory and uncompress it:

<source lang="bash">cd download_location
tar xjf boost_1_52_0.tar.bz2</source>


3. Then change directory into the boost directory:

<source lang="bash">
cd boost_1_52_0/
</source>


4. Next, you'll need to consider where you want the library installed to. By default, the header files are installed to /usr/local/include, and the libraries themselves are installed to /usr/local/lib. These locations will be more than adequate (it's not recommended to install stuff to /usr/include, /usr/include/lib or /lib). Therefore run this command:

<source lang="bash">./bootstrap.sh</source>


But, if you do want/need to specify a different location, you'll need to run bootstrap.sh like this:

<source lang="bash">./bootstrap.sh --libdir=/usr/lib --includedir=/usr/include</source>


5. Run the command to compile boost:

<source lang="bash">./b2</source>


6. Installation. Immediately after compiling, and before we install them, the header files will be in the directory boost, and the libraries in the directory stage/lib. To install them, just run:

<source lang="bash">sudo ./b2 install</source>


7. Soft link to boost library:

<source lang="bash">
cd /usr/lib/
sudo ln -s libboost_random.so.1.52.0 libboost_random-mt.so
sudo ln -s libboost_regex.so.1.52.0 libboost_regex-mt.so
sudo ln -s libboost_date_time.so.1.52.0 libboost_date_time-mt.so
sudo ln -s libboost_serialization.so.1.52.0 libboost_serialization-mt.so
sudo ln -s libboost_filesystem.so.1.52.0 libboost_filesystem-mt.so
sudo ln -s libboost_thread.so.1.52.0 libboost_thread-mt.so
sudo ln -s libboost_system.so.1.52.0 libboost_system-mt.so
sudo ln -s libboost_program_options.so.1.52.0 libboost_program_options-mt.so
</source>


'''Note:''' boost 1.55 and newer no longer uses the '-mt' suffix in the library names. If your compiler requests you some some libraries with the -mt suffix, just do a soft link for those as well.
<source lang="bash">
cd /usr/local/lib/
sudo ln -s libboost_regex.so.1.55.0 libboost_regex-mt.so
sudo ln -s libboost_date_time.so.1.55.0 libboost_date_time-mt.so
sudo ln -s libboost_serialization.so.1.55.0 libboost_serialization-mt.so
sudo ln -s libboost_filesystem.so.1.55.0 libboost_filesystem-mt.so
sudo ln -s libboost_thread.so.1.55.0 libboost_thread-mt.so
sudo ln -s libboost_system.so.1.55.0 libboost_system-mt.so
sudo ln -s libboost_program_options.so.1.55.0 libboost_program_options-mt.so
sudo ln -s libboost_system.so.1.55.0 libboost_system-mt.so
</source>



Unfortunately, SOCI will be slightly more complicated.

=== Installing SOCI  ===

SOCI is no longer bundled with Ubuntu for some reason. Previously, we've been pulling packages from natty and lucid, but both of those options will eventually disappear (in 2015, at the latest). Moreover, there does not appear to be a viable PPA for SOCI. We recommend building and installing SOCI from source, as you will get all the latest updates and will avoid a nasty bug in older versions of the software. However, we will also cover installing SOCI from the Ubuntu updates site (and then patching the bug).

Note that you '''only''' have to follow one of the following sections ("From Source" or "From Updates"), '''NOT''' both.

==== From Source  ====

First, make sure you've installed '''libpq-dev''' (this should have already been done in the previous section)  ---you need this to enable PostgreSQL support. Next, make sure that '''cmake''' is installed (this is covered further down in the New Developer's Guide). Finally, retrieve the source from [http://sourceforge.net/projects/soci/files/ the SOCI web site]. The latest version is 3.2.1, which you can [http://sourceforge.net/projects/soci/files/latest/download?source=files download here].

Now, unzip the file you downloaded, open a terminal, and change to that directory:

<source lang="cpp">cd ~/Downloads
unzip soci-3.2.1.zip
cd soci-3.2.1</source>

Now we create a build directory and run cmake:

<source lang="cpp">mkdir build
cd build
cmake ../</source>

You should see the text "Build files have been written to:..." when the build is complete. You should ''also'' look above that line and make sure that you see "SOCI_POSTGRESQL = ON" in the console output. Once that's done, just build the library and install it:

<source lang="cpp">make
sudo make install</source>

At this point, Sim Mobility will build correctly. However, ''apt-get'' will not know that you installed SOCI, so you may run into problems later when trying to install the GUI. To solve this, we can create a fake package using '''equivs'''. Note that you can skip this step if you intend to build the GUI from source.

<source lang="cpp">sudo apt-get install equivs</source>

Now, tell equivs to make three packages. You can execute this command in any directory; we choose "Downloads".

<source lang="cpp">cd ~/Downloads
equivs-control libsoci-core-gcc-dev
equivs-control libsoci-core-gcc
equivs-control libsoci-postgresql-gcc</source>

You should now have three new files in that directory. Open them one-by-one in '''gedit''' and change them to look like so:

'''libsoci-core-gcc-dev'''
<source lang="cpp">Section: misc
Priority: optional
Standards-Version: 3.9.2

Package: libsoci-core-gcc-dev
Version: 3.2.1
Maintainer: Your Name <yourname@example.com>
Description: Fake package for SOCI
 Fake package for SOCI.</source>

'''libsoci-core-gcc'''
<source lang="cpp">Section: misc
Priority: optional
Standards-Version: 3.9.2

Package: libsoci-core-gcc
Version: 3.2.1
Maintainer: Your Name <yourname@example.com>
Description: Fake package for SOCI
 Fake package for SOCI.</source>

'''libsoci-postgresql-gcc'''
<source lang="cpp">Section: misc
Priority: optional
Standards-Version: 3.9.2

Package: libsoci-postgresql-gcc
Version: 3.2.1
Maintainer: Your Name <yourname@example.com>
Description: Fake package for SOCI
 Fake package for SOCI.</source>

Now build these packages, making sure that you see "The package has been created." each time.

<source lang="cpp">equivs-build libsoci-core-gcc-dev
equivs-build libsoci-core-gcc
equivs-build libsoci-postgresql-gcc</source>

Finally, install them:
<source lang="cpp">sudo dpkg -i libsoci*.deb</source>

That's it! Just remember that these are fake packages; the real SOCI source is in "/usr/local".

==== From Updates  ====

''WARNING: If you followed the directions in the previous section ("From Source"), you should '''SKIP''' this section.''

Download the following files: [http://www.ubuntuupdates.org/package/core/natty/universe/base/libsoci-core-gcc libsoci-core-gcc], [http://www.ubuntuupdates.org/package/core/natty/universe/base/libsoci-core-gcc-dev libsoci-core-gcc-dev], [http://www.ubuntuupdates.org/package/core/natty/universe/base/libsoci-postgresql-gcc libsoci-postgresql-gcc]. Once that's done, open a terminal and type:

<source lang="cpp">cd ~/Downloads
sudo  dpkg  -i  libsoci*.deb</source> 

There is a bug in soci which prevents compilation under certain conditions, notably when using clang instead of gcc. This bug has been fixed as of June 2012, however the latest release of soci (3.1.0) does '''not''' include this fix. To fix this bug locally, do the following:

<source lang="cpp">
sudo gedit /usr/include/soci/type-conversion.h
</source> 

Then, in gedit click on "Search", then "Go to line", type 216 and press Enter. You should see the following code:

<source lang="cpp">conversion_use_type(std::vector<T> & value,
  std::vector<indicator> const & ind,
  std::string const & name=std::string())
  : details::base_vector_holder<T>(value.size()),
    use_type<BASE_TYPE>(details::base_vector_holder<T>::vec_,
      ind, name),
    value_(value), ind_(ind) {}</source> 

Change it to the following:

<source lang="cpp">conversion_use_type(std::vector<T> & value,
  std::vector<indicator> const & ind,
  std::string const & name=std::string())
  : details::base_vector_holder<T>(value.size()),
    use_type<BASE_TYPE>(details::base_vector_holder<T>::vec_,
      ind, name),
    value_(value), ind_(const_cast< std::vector<indicator>& >(ind)) {}</source> 

Note that the only difference is a '''const_cast''' around the parameter '''ind'''. Save the file and close it; this should fix compilation errors until the next release of soci.

== Installing CMake 2.8.8 (or newer)  ==
SimMobility is built by CMake 2.8.8 or newer. !!!Please carefully check CMake version before you process through next step.!!!

check CMake version:
<source lang="cpp">
cmake --version
</source> 

if it is not installed or the version is not 2.8.8 or newer, you have to go to [http://www.cmake.org/cmake/resources/software.html CMake download] to download and install CMake 2.8.8

== Getting the Source  ==

You will need git installed to retrieve the source and push your own updates to it. You should also install 'qgit'; it is a nicer graphical interface than the default. 

In order to retrieve the source code, you will need a Github user account. Register for one here:
https://github.com/

After activating your account, you will need to mail one of the Sim Mobility maintainers to be added to the "simmobility" Github project. You may also find it helpful to have an account on the FM server, which holds most of our network data for Sim Mobility. Note that an FM account is not strictly required however. 

From a terminal, perform the following: 

<source lang="cpp">
git clone https://github.com/smart-fm/simmobility.git
</source> 

You will be asked to enter your username and then password. For this to work, you will need a Github account (NOT our standard FM server account) and you will need to be added to the project (email our maintainers with your git username). You will see something like the following if the git repository has been successfully cloned, but with your Github username instead of USERNAME:

<source lang="cpp">
Cloning into 'simmobility'...
Username for 'https://github.com': USERNAME
Password for 'https://USERNAME@github.com': 
remote: Counting objects: 52946, done.
remote: Compressing objects: 100% (16934/16934), done.
remote: Total 52946 (delta 35357), reused 52485 (delta 34907)
Receiving objects: 100% (52946/52946), 19.19 MiB | 2.32 MiB/s, done.
Resolving deltas: 100% (35357/35357), done.
Checking connectivity... done
</source> 

The repository contains several folders. Most of the code we are interested in is located in the "dev" folder, and the "Basic" sub-folder contains the main Sim Mobility project. This folder will be referred to as "the source folder" or "the main folder" for the remainder of this article. 

== Getting the Data  ==
The default data input supply for SimMobility is a database called '''SimMobility_DB''' . Since the database content currently do not follow the open source guidelines, the access to the database is subject to Terms and Conditions. However, SimMobility input can be alternatively supplied by ''XML Data File'' with this XML schema[hyperlink]. Depending upon your requirements, you may choose to access Database or XML files. The guidelins to use these data sources is as follows.

'''WARNING:''' Never commit anything into the folder ''dev/Basic/private''  ---this is intended for login credentials and other sensitive data. (You can and should store some files there; just don't commit them. See ''dev/Basic/private/README.txt'' for more details.)

'''Note:''' If you have not signed an NDA, we cannot provide you with our private network data. However, we have several generated road networks that you can use to demo Sim Mobility or test its performance. Please contact us for details; we can provide these to you. (TODO: Host these somewhere.)


===Constructs: Describing Potential Data Sources===
If you open the Sim Mobility config file (e.g., "data/test_road_network.xml"), you will see a section called '''<constructs>'''. This is used to define various XML and database configurations. Note that declaring a construct does '''not''' cause it to load; you will also have to select it (later).

Currently, XML constructs are disabled, so you only need to be concerned with database ones. These looks something like this:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
    <database id="fm_remote" dbtype="postgres"> 
        <host value="172.25.184.11"/>
        <port value="5432"/>
        <dbname value="SimMobility_DB"/>
     </database>
</nowiki>
|}

Note that the database construct does not list login details (because this is insecure!) or stored-procedure mappings. The '''<credentials>''' and '''<db_proc_groups>''' constructs provide these.

Finally, the following tags determine which constructs are actually used to load the data:
{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
<network_database database="fm_remote" credentials="fm_remote" proc_map="bugis_small"/>
</nowiki>
|}

Please read through the documentation on constructs (in the sample config file). The following sections will describe each usage in detail.


===Connecting to the remote database===

To connect to the database, make sure the following properties are set accordingly in your road network file:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
<network_source value="database"/>
<network_database database="fm_remote" credentials="fm_remote" proc_map="bugis_small"/>
</nowiki>
|}

Assuming the three constructs you referenced exist (fm_remote, fm_remote, and bugis_small), this will tell Sim Mobility to load from the master database. Note that you will have to download the credentials file, which I have hosted (for now) in my userspace:

<nowiki>
cd ~/simmobility   #or wherever you have it installed.

cd dev/Basic/private

scp -P15011 USERNAME@137.132.22.82:/home/sethhetu/simmob_data/fm_remote.cred.txt .
</nowiki>

Make sure you replace '''USERNAME''' with your username. This will copy the credentials file into your ''private'' directory; at this point, the remote connection will work just fine.


===Running SimMbility using XML Data File===

If you need to run the simulator without an internet connection (or if you just want faster loading times), you can use the XML road network. First, change your config file:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
<network_source value="xml"/>
<network_xml_file value="private/SimMobilityInput.xml"/>
</nowiki>
|}

This tells the simulation to load the road network from XML, and from the file '''private/SimMobilityInput.xml'''. Since this file is in the '''private/''' folder, we cannot add it to the repository. For now, I've hosted it on my userspace:

<nowiki>
cd ~/simmobility  

cd dev/Basic/private

scp -P15011 USERNAME@137.132.22.82:/home/sethhetu/simmob_data/SimMobilityInput.xml .
</nowiki>

Make sure you replace '''USERNAME''' with your username. This will copy the XML road network file into your ''private'' directory; at this point, you can run Sim Mobility just fine.

===Copying and then connecting to a local database===

For performance and reliability purposes, it is often desirable to mirror the remote database on your machine and then connect to this. First, change your config file:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
<network_source value="database"/>
<network_database database="fm_local" credentials="NAME_cred" proc_map="bugis_small"/>
</nowiki>
|}

Change "NAME_cred" to your own name; e.g., "seth_cred". Then, add a corresponding credentials element in the '''<constructs>''' section:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
<credentials>
    <!-- there will be some existing credentials; don't change them. -->

    <!-- At the end, add your own: -->
    <plaintext-credential id="seth_cred">
        <username value="seth"/>
        <password value="some_password"/>
    </plaintext-credential>
</credentials>
</nowiki>
|}

The '''username''' and '''password''' can be anything you choose. '''Be aware that everyone will see this password if you commit it to the repository''', so choose something you don't use anywhere else.

At this point, your config file is all set up. Now you need to clone the database. Follow the following instructions on your Ubuntu box to obtain a copy of the above database:

From the command line:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
sudo apt-get install postgresql

pg_dump -h 172.25.184.11  -U postgres SimMobility_DB > my_SimMobility_DB_bkp.sql

</nowiki>
|}

At this point you will have to supply the remote database password (just ask for it). Or put Sim Mobility in Debug mode and grab the unencrypted password from the credentials file. Then:

<source lang="email">
chmod 777  my_SimMobility_DB_bkp.sql
su postgres
psql
</source>

In the postgres console, run:
{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
create database "SimMobility_DB";

\c  SimMobility_DB

\i  my_SimMobility_DB_bkp.sql
</nowiki>
|}

This will take some time to complete. Then:
<source lang="email">
\password postgres
</source>

It will ask for the password twice. At this point, enter '''YOUR OWN''' password (the one you put in the '''<constructs>''' section. '''WARNING:''' do NOT use the remote password here, since you will then have to add it to the constructs file in plain text.

At this point, you can run Sim Mobility and it should connect to the local database without issue.

== Loading the Project in Eclipse  ==

For now, all building takes place in Eclipse --specifically the Eclipse CDT. Once you have that installed (along with gcc, g++ and the java sdk), open Eclipse and click on "File" then "Import...", then choose "Existing Projects into Workspace" from the "General" tab. 

In this new dialog, select "Browse" from the line "Select root directory" and browse to the folder "dev" in the main source folder. You should see several projects, including "Basic", which contains the main Sim Mobility code. You might also choose the "Large Network Visualizer" if you want to represent output. 

<p align="left">
  <img src="images/300px-Eclipse_load_simmob.png" alt="framework image" height="400" width="400"/>
</p>

Click "Finish" when you have selected the projects you want to import. 

Once the project(s) has loaded, you should see "Basic" on the left in the Project Explorer. Double-click on this, and the various folders and files in the project will be visible. Double-click on "main.cpp" to open the primary source file for Sim Mobility. 

<p align="left">
  <img src="images/400px-Eclipse_maincpp.png" alt="framework image" height="400" width="400"/>
</p>

If you are not familiar with Eclipse, you should take some time to read up on it --there are some excellent Eclipse guides on the web. There are a few things you may consider in addition: 

*Eclipse tries to constantly build your project as you are coding. You may find this restrictive; in that case click "Project" and then '''un-tick''' "Build automatically". Now, you will have to choose "Project-&gt;Build Project" every time you want to compile your new code. 
*Eclipse uses "make", which tries to only rebuild the files that need rebuilding. Obviously, C++ is a very complicated language, and things such as macros and templates occasionally trip make up. In that case, right-click on your project in the Project Explorer and choose "Clean Project". This will remove all object files and will force a full rebuild.

== Building Sim Mobility  ==

=== Generate Makefiles by CMake  ===

Sim Mobility uses the "CMake" build system internally. Most of the details of this are hidden by Eclipse. Still, you should be aware of a few things. First, CMake is used to generate the Makefiles which Eclipse then uses to build the project. Any file named '''CMakeLists.txt''' is a CMake file. To force CMake to run, click on "Windown -&gt; Show View -&gt; Make Targets" in Eclipse. Then, expand the "Basic" project, right-click on '''CMake [D.1] Short''' and choose "Build Target". 

<p align="left">
  <img src="images/400px-Cmake_run.png" alt="framework image" height="400" width="400"/>
</p>

The first time you run this, you should see something like the following for output: 

<nowiki>
**** Build of configuration Debug_M for project Basic ****

cmake -E chdir Debug/ cmake -G Unix Makefiles ../ -DCMAKE_BUILD_TYPE:STRING=Debug 

-- The C compiler identification is GNU

-- The CXX compiler identification is GNU

-- Check for working C compiler: /usr/bin/gcc

-- Check for working C compiler: /usr/bin/gcc -- works

-- Detecting C compiler ABI info

-- Detecting C compiler ABI info - done

-- Check for working CXX compiler: /usr/bin/c++

-- Check for working CXX compiler: /usr/bin/c++ -- works

-- Detecting CXX compiler ABI info

-- Detecting CXX compiler ABI info - done

-- Configuring done

-- Generating done

-- Build files have been written to: /home/me/simmobility/dev/Basic/Debug
</nowiki> 

<br> Normally, the Makefiles generated by CMake will link back to CMakeLists.txt, so if the latter changes, the former will force a full re-compile. There are a few cases where you have to force a rebuild: 

*The first time you download the source, CMake must be run. 
*If you add a new *.cpp file to the project, CMake must be run manually. It will then auto-detect the file. 
*If you are making lots of changes to CMakeLists.txt, or if you want to be sure that you are running a clean build.


=== A Note About Compilers ===

Sim Mobility has been tested on GCC 4.4, 4.5, 4.6, 4.7, and Clang, and has been shown to build with no errors. The project currently uses no new features of C++11, so it should build in earlier versions of GCC as well. However, these versions are currently untested.

=== A Note About CMake Build Flags  ===

There are some flags in CMakeLists.txt, like "SIMMOB_DISABLE_MPI", which you may want to change. It is important that you '''do not edit''' CMakeLists.txt to change these. Instead, browse to dev/Basic/Debug or dev/Basic/Release and change CMakeCache.txt. Then, re-run CMake. This way, no-one else will be affected by your changes (since the cache is not part of the repository). The only time that CMakeLists.txt should be changed is if a feature becomes stable, and that flag should now be permanently on. 

As a side note, do not edit GenConfig.h; either edit GenConfig.h.in or re-run CMake to re-generate the header file.

== Running Sim Mobility  ==

To test that everything is working, click on "Run-&gt;Run", or click the green arrow button in the main toolbar. You should see the following output: 

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
No config file specified; using default. 

Using config file: data/config.xml

No output file specified; using cout.

Random Seed Init: 1320047829

Config parameters:

------------------

  Base Granularity: 100 ms

  Total Runtime: 1800 ticks

  Total Warmup: 100 ticks

  Agent Granularity: 1 ticks

  Signal Granularity: 10 ticks

  Paths Granularity: 100 ticks

  Decomp Granularity: 600 ticks

  Agents Initialized: 0

------------------

XML config file loaded.

Configuration complete.

Server is configured.

Network has been loaded.

Beginning Initialization

  Starting threads...

  Closing all work groups...

  Initialization done

  ...Sanity Check Passed

Approximate Tick Boundary: 0, 0 ms

  Warmup; output ignored.

Approximate Tick Boundary: 1, 100 ms

  Warmup; output ignored.

...
...
Approximate Tick Boundary: 1798, 179800 ms

Approximate Tick Boundary: 1799, 179900 ms

Simulation complete; closing worker threads.

NOTE: No agents were processed.

Done

</nowiki> 
|}

If you get an error about run configurations, don't worry: just go to the next step. 

=== Creating a Run Configuration  ===

The previous output was just a test run of the simulator. No agents were created, and no actual simulation took place. You should take the time now to create a "Run Configuration", which will help you manage your own experiment runs. 

Click on "Run-&gt;Run Configuations...". You should see a box with several options. Double-click on "C++ Application" and Eclipse will try to guess the configuration you want. 

<p align="left">
  <img src="images/400px-Eclipse_runconf.png" alt="framework image" height="400" width="400"/>
</p>

If you see something similar (or anything sensible, really), click on "Run" and you should see the same output as in the previous section. Now, go back into the Run Configurations dialog, select your "Basic Debug" configuration, and click on the "Arguments" tab. Here, you can specify the command-line arguments the simulator will receive using the "Program Arguments" box. Sim Mobility has two command-line paramaters, both optional: 

*The first parameter specifies the config file to use to set up the simulation. 
*The second parameter specifies where to save "relevant" output data. Non-essential data are simply displayed in the console.

Add the following two parameters to your Program Arguments tab and run the simulation again: <source lang="email">
data/simrun_basic.xml
</source> 

<p align="left">
  <img src="images/400px-Eclipse_args.png" alt="framework image" height="400" width="400"/>
</p>

'''NOTE:''' The test_road_network.xml file uses a road network stored in the database, so you will have to be connected to the VPN in order to run this code. Otherwise, the program will hang at the line ''Attempting to connect to remote database...''. 

At this point, the simulation should run to completion. You will see much of the same output on the console, but you will also have a new file called out.txt which contains much more detailed output of each time step and each agent. (If you do not have a file named out.txt anywhere, check your configuration file for a flag called "merge_log_files" and make sure it is set to "true".)

Have a look in the '''data''' folder inside the Basic project; it contains a lot of other configuration files you can try out. 

== Distributed Version: SimMobility-MPI  ==

*Assumptions: 
**You are familiar with the process to download, install, compile, run and visualize SimMobility. 
**You are familiar with Ubuntu, SSH, Eclipse. 
**You have basic knowledge about MPI and OpenMPI. 
*Notes: 
**SimMobility-MPI has been merged into SimMobility, so SimMobility-MPI is just the same code with SimMobility, but with different configurations. 
**SimMobility-MPI can be run on one PC. 
**SimMobility-MPI can be run by command: mpiexec -n 2 ./Debug/Basic data/test_road_network data/output mpi 
**SimMobility-MPI also can be run by command: ./Debug/Basic data/test_road_network.xml output.txt 
**SimMobility-MPI can not run on more than 2 computers. (sorry, and will be solved soon)

=== Step 1: Additional Package  ===

You need some addition packages to compile and run SimMobility-MPI. 

*libboost-mpi-dev
*openmpi-bin
*ssh (If you want to test SimMobility-MPI in one PC, no need to install ssh )

=== Step 2: MPI configuration  ===

By default, MPI is disabled. In order to enable MPI, you need to set the falg SIMMOB_DISABLE_MPI to be OFF; 

*Step 1: Run CMake to generate the makefile. Assume we are using CMake_Debug, you will find the make file as Debug/CMakeCache.txt. 
*Step 2: Find the line with "SIMMOB_DISABLE_MPI:BOOL=ON" 
*Step 3: Change the flag to be "SIMMOB_DISABLE_MPI:BOOL=OFF" 
*Step 4: Run CMake again. (for example CMake_Debug in my case) 
*Step 5: Compile and Build Project SimMobility-MPI. 
*Step 6: Run SimMobility-MPI. (explain later)

=== Step 3: Run SimMobility-MPI ===
In this section, we introduce how to:
*test SimMobility-MPI on only 1 PC. (for testing)
*run SimMobility-MPI on more than 1 PC.
*run SimMobility-MPI on a Cluster.
*run SimMobility-MPI on Tilera Servers.

=== Step 3 (1): Run SimMobility-MPI on 1 PC ===

<p align="left">
  <img src="images/400px-SimMobility-MPI_Eclipse_Setting_One.png" alt="framework image" height="400" width="400"/>
</p>
<p align="left">
  <img src="images/400px-SimMobility-MPI_Eclipse_Setting_Two.png" alt="framework image" height="400" width="400"/>
</p>

*You can run SimMobility-MPI just like SimMobility. (MPI will not be started) 
**command: ./Debug/Basic data/test_road_network.xml output.txt 
**Notes&nbsp;: ./Debug/Basic -&gt; executable program 
**Notes&nbsp;: data/test_road_network.xml -&gt; input configuration file, include database information 
**Notes&nbsp;: output.txt -&gt; output file, (If not set, the output will be displayed on screen) 
*You can also run SimMobility-MPI with MPI on 1 PC. 
**command: mpiexec -n 2 ./Debug/Basic data/test_road_network data/output mpi 
**Notes&nbsp;: mpiexec -&gt; Start MPI 
**Notes&nbsp;: -n 2 -&gt; define 2 processors are started. (currently, &gt; 2 is not supported, to be solved soon) 
**Notes&nbsp;: ./Debug/Basic -&gt; executable program. 
**Notes&nbsp;: data/test_road_network -&gt; input configuration file, different input files for different processors. (should be the same in future) 
**Notes&nbsp;: data/output -&gt; output file, different output files for different processors 
**Notes&nbsp;: mpi -&gt; one flag to tell program to start MPI. (in order to support non-MPI program)

*If you want to use Eclipse GUI to run SimMobility-MPI, you need to do 3 steps.
**(1) New A Run Configuration
**(2) Set start application. as shown in Figure 3-1-1: SimMobility-MPI Eclipse Setting One
**(3) Set the parameters. as shown in Figure 3-1-2: SimMobility-MPI Eclipse Setting Two
**Now, you can run SimMobility-MPI using Eclipse

=== Step 3 (2): Run SimMobility-MPI on more PCs ===
In order to explain the PC configurations, we take 2 PCs as one example.

Image to run SimMobility-MPI on 2 PCs. (Note: you should have root access to the PCs)
*PC 1: IP(192.168.0.1) name(smart_user_01)
*PC 2: IP(192.168.0.2) name(smart_user_02)

There are 4 steps to run SimMobility-MPI on 2 different PCs. 

*Firstly, update /etc/hosts of PC 1 and PC 2, add 2 records as below. So that PCs can know each other.
**192.168.0.1 smart_user_01
**192.168.0.2 smart_user_02
**restart setting using command: sudo /etc/init.d/networking restart

*Secondly, you need to perform SSH login without password
**Create public and private keys using ssh-key-gen
**Copy the public key to remote-host using ssh-copy-id
**Test login to remote-host without entering the password
**(More information available in http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id/)

*Thirdly, create a file "ipserver" in project, which shows the PCs you want to run SimMobility-MPI on. In this example. the file looks like:
**File name: ipserver
**Line 1: 192.168.0.1 
**Line 2: 192.168.0.2

*Finally, you can run SimMobility-MPI using command:
**mpiexec -hostfile ipserver -n 2 ./Debug/Basic data/test_road_network data/output mpi

=== Step 3 (3): Run SimMobility-MPI on Cluster ===
To be continue ...

=== Step 3 (4): Run SimMobility-MPI on Tilera Server===
To be continue ...

=== Step 4: Output Display  ===
[[Image:SimMobility-MPI Results.png|thumb|400px|Figure 4: UI to display SimMobility-MPI on 2 PCs]]

If you succeed to run SimMobility-MPI, you will get N output files (N: number of processors) 

*data/output1.txt 
*data/output2.txt 
*data/...... 
*data/outputN.txt

Then, you need to start many UI to display them. One example is shown in Figure 4;

== Installing the Sim Mobility XML Library  ==

'''Who needs this:''' If you are developing something that uses Sim Mobility's Road Network data structures, and you need access to our XML parser, you need to install the Sim Mobility library. This includes the Qt visualizer team, and perhaps others, but does '''not''' include normal Sim Mobility developers.

'''What this does:''' This will "install" Sim Mobility, putting the header files and shared object (library) files in a place where your compiler can find them. After installation, you can treat Sim Mobility like any other shared library (TinyXML, Xerces, etc.)

=== Installation ===

First, run either a Debug or Release build, and make sure it completes successfully. The library component of Sim Mobility is built automatically, and located in '''Debug/libsimmob_geoxml.so''' (or '''Release/libsimmob_geoxml.so'''). At this point, you can simply open a terminal and type the following to install the library:

<source lang="email">
cd Debug
sudo make install
</source> 

Optionally, if you have [http://maestric.com/doc/unix/ubuntu_sudo_without_password auto-sudo] set up, you can click on the '''Install [Debug]''' target in the "Make Targets" window in Eclipse. (In general, though, you should prefer the command line for administrative work.)

<p align="left">
  <img src="images/500px-Eclipse_make_install.png" alt="framework image" height="400" width="400"/>
</p>


=== Using the Library ===

At this point, Sim Mobility's header files have been copied to '''/usr/local/include''', and the library file has been copied to '''/usr/local/lib'''. In order to find the header files, you'll have to add '''/usr/local/include''' to your include paths (how you do this differs between CMake and QMake). 

To get the library to load, edit '''/etc/ld.so.conf''', and add the following line at the end of the file
<source lang="email">
/usr/local/lib
</source>

...then run the following command:
<source lang="email">
sudo ldconfig
</source>

Now, you can use the Sim Mobility library:
<nowiki>
#include "simmobility/geospatial/xmlLoader/geo10.hpp"
#include "simmobility/geospatial/RoadNetwork.hpp"

using namespace sim_mob;
using namespace sim_mob::xml;

RoadNetwork res;

InitAndLoadXML("SimMobilityInput.xml", res);
</nowiki> 

'''NOTE:''' You might have to #include <simmobility/'''shared'''/geospatial/whatever> for now, just due to how we structured our library code. This will change in the future.

Of course, there are a few complications. First, you can get the SimMobilityInput.xml file from '''dev/Basic/data''' in the main simmobility git repository. Open the file in a text editor, and check the top lines:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
<?xml version="1.0" encoding="utf-8" ?>
<geo:SimMobility 
	xmlns:geo="http://www.smart.mit.edu/geo" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xsi:schemaLocation="http://www.smart.mit.edu/geo   ../shared/geospatial/xmlLoader/geo10.xsd">
...
</nowiki>
|}

You should copy '''geo10.xsd''' from '''dev/Basic/shared/geospatial/xmlLoader''' and put it in the same directory as SimMobilityInput.xml. Then, change the first few lines of SimMobilityInput.xml to:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>
<?xml version="1.0" encoding="utf-8" ?>
<geo:SimMobility 
	xmlns:geo="http://www.smart.mit.edu/geo" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xsi:schemaLocation="http://www.smart.mit.edu/geo   geo10.xsd">
...
</nowiki>
|}

We're working on a way to automate the '''xsi:schemaLocation''' tag, but for now this way is easiest for Sim Mobility's developers.

Finally, make sure you have installed all of the libraries recommended in this (New Developer's) guide. Otherwise, Sim Mobility won't link correctly.

=== A note about -fPIC ===

You may need to be aware of the fact that Sim Mobility now uses Position-Independent Code (PIC) as a default in the Debug build. This is mostly relevant on 64-bit systems, as 32-bit instruction sets had a few ways of getting around the need for PIC. What this means is that Debug builds ''may'' run slower (although I haven't noticed any difference), and Release builds are now twice as long. This shouldn't really matter; if you're building a Release build then you're probably not on a tight time constraint anyway.

== Building the (Qt) GUI  ==

The latest visualizer is written in Qt, and is stored in a separate repository. You'll need to retrieve it:

<nowiki>git clone ssh://USER@172.25.184.11/home/git/repositories/dynavis2</nowiki>

Following that, you'll need to install a few more dependencies:

<nowiki>sudo apt-get install libqt4-dev qtcreator</nowiki>


=== Building the Project in Qt Creator  ===

Start Qt Creator and then click on "File -> Open File or Project...". In the dialog box that opens, browse to the ''dynavis/visual'' directory. At this point, you have two options:

#visual.pro --- This is the current project file (using qmake), and is fully-featured.
#CMakeLists.txt --- This cmake-based project file adds support for building .deb packages.

If you choose the qmake project file, you will have to Configure the project the first time you load it. In the menu screen that opens, just click "Configure Project". This should cause the "visual" project to load in the "Projects" tab on the left. At this point, you should choose "Build -> Run qmake" from the menu. (It is sometimes necessary to run qmake before building the project.)

If you choose the cmake project file, you will be presented with the following window. The default location for project builds is the "visual-build" directory, which will be placed at the same level as "visual". There is no need to change this. Click "Next".

<p align="left">
  <img src="images/300px-cmake_choose_output.png" alt="framework image" height="400" width="400"/>
</p>

At this point, you will be asked to run CMake. Click the "Run CMake" button, and ensure that the generated text looks something like the following:

{|style="border-style: solid; border-width: 10px 20px 100px 0"
|
<nowiki>-- The C compiler identification is GNU 4.7.3

-- The CXX compiler identification is GNU 4.7.3

-- Check for working C compiler: /usr/bin/cc

-- Check for working C compiler: /usr/bin/cc -- works

### Some more libraries...

-- Found TinyXML: /usr/include  

-- XSD found.

-- XercesC was found

-- Found the SOCI library at /usr/local/lib64/libsoci_core.so

-- Found the SOCI headers at /usr/local/include/soci

-- Found the SOCI PostgreSQL library at /usr/local/lib64/libsoci_postgresql.so

-- Found the SOCI PostgreSQL headers at /usr/local/include/soci/postgresql

-- Configuring done

-- Generating done

-- Build files have been written to: /home/sethhetu/dynavis/visual-build
</nowiki>
|}

If you see the line "Build files have been written to..." then your cmake configuration succeeded. Click "Finish". You will have to re-run cmake (from "Build -> Run CMake") after adding a new file or promoting a class to a QOBJECT.
350px-cmake_build
<p align="left">
  <img src="images/350px-cmake_build.png" alt="framework image" height="400" width="400"/>
</p>

Regardless of if you are using qmake or cmake, your next step is the same. Click "Build -> Build Project visual" (or "Build -> Build Project simmob_gui" if you are using cmake), and click on "Compile Output" in the lower window. Eventually, you should see "[100%] Built target simmobility_gui". You can then run the visualizer by clicking on the green triangle button on the left of the screen, or by clicking "Build -> Run".

== Building the old (Java) visualizer  ==

The older visualizer, written in Java, still has some useful features that may not be incorporated into the new GUI. The source is in the '''simmobility''' repository, in the folder ''dev/visualizer''. The following directions can be used to build this as an Eclipse project:

#Open Eclipse. 
#Click File-&gt; Import...
#In the window that pops up, expand the "General" folder and choose "Existing Projects into Workspace". Click "Next"
#In the next window, click the "Browse..." button next to "Select root directory". Browse to the location of your "simmobility" repository and press "Ok". (You do not need to browse to ''dev/visualizer'', but you can if you want to.
#This will cause a large number of projects to appear. Click "Deselect All", and then click once on the check box next to "Large Network Visualizer". (Note: Make sure you do '''not''' select the version "With Piccolo 2D", unless you specifically want that version.)
#On the left hand side, in the Package Explorer panel, right click on Large Network Visualizer, click Debug As, and click on Java Application. 
#If multiple choices are presented, click Main-sim_mob.vis.Main to build and run the visualizer.



== Building Packages on the Tilera Server  ==

Sim Mobility runs fine on the Tilera servers. If you are adding new functionality, though, you may need a library that Tilera does not have. In that case, here is how you can build a compatible package:

# It is easiest (and safest) to build from "RPM" format. Tilera runs Cent OS 6, which is equivalent to Red Hat Enterprise Linux 6 (RHEL6) and Scientific Linux 6.0. If you can find a "source rpm" for any of those distributions, download it to your home directory on Tilera and go to step 2. Otherwise, you'll have to try compiling from source.
# Perform a full rebuild (rpmbuild --define "debug_package %{nil}"  --rebuild   <package_name> 2>&1 | tee build_log.txt)
# If the rebuild completes successfully, then check through the output (saved in "build_log.txt") to see if there are any errors or warnings which might indicate that this package won't work on Tilera. For example, if you see any "alignment" warnings, there's a good chance that something is wrong. In this case, you will have to scan the relevant lines of source code and assess to what degree this will affect your own code. A reasonable rule of thumb states that if the repository distributes both 32 and 64-bit versions of the package, then it will probably work on Tilera too.
# The binary RPMs you just build are located in "~/rpmbuild/RPMS/tile/". Contact a sysadmin to have them installed.
# You can also try to install them locally (maybe? I'm not sure how RPMs work) and test them. One trick if you're running up against a deadline is to eliminate the "debug_package %{nil}" line from the package build step; this will cause the build to fail, but it will leave you with a local copy of /usr/lib and /usr/include (somewhere in your home directory) that you can link manually in the CMakeLists.txt file. Again, this step is really just a workaround; if you were able to build stable RPMs, just ask to have them installed.

[[xuyan|xuyan@Apr 27, 2012]]
<p align="left">
  <img src="images/400px-SimMobility-MPI_on_Tilera.png" alt="framework image" height="400" width="400"/>
</p>

Temp comments to help others to install package in Tilera Server
*My purpose is to install CGAL and Boost-MPI for SimMobility-MPI.
**Firstly, I check the current version of Boost using "find / -name '*boost*'", and it returns that the current Boost version is boost-1.41.0. And the installed boost libraries are shown in the Figure "Boost Libraries in Tilera @ Apr 27, 2012"
**Then, I checked the version of CGAL and Boost-MPI I need to install to match Boost library.
***CGAL 3.5: depends on libboost-thread-1.40 which is the nearest.
***Boost-MPI-1.41: Match Boost 1-41.0.
**Then, I upload the the source rpm files on Tilera Server using scp.
***"scp CGAL-3.5.1-2.fc13.src.rpm xuyan@172.18.127.138:/home/xuyan"
***"scp boost-1.41.0-7.fc13.src.rpm xuyan@172.18.127.138:/home/xuyan"

[[malong|malong@Mar 4, 2013]]

Temp comments to help others to install package in Tilera Server

I have compiled PROJ/spatialindex/GEOS on Tilera, you may find many version source rpm for different linux distribution, try enterprise linux source rpm firstly (RHEL or CentOS), then Fedora and else.  Sometimes the latest source RPM may not compiled properly, try previous version source rpm.

== Compiling on Other Operating Systems ==

Sim Mobility is developed primarily on Linux. If you are compiling on another operating system, the following guides may be of use:

:[[Windows Compilation Guide]]

:[[OSX Compilation Guide]]

== XML Parsing ==
:[[CodeSynthesis XSD]]


== Binary Packages for Sim Mobility ==

If you simply want to try Sim Mobility out as quickly as possible, we provide binary packages for both the sim_mob library and its GUI. You can use [http://www.hypexr.org/linux_scp_help.php scp] to retrieve the latest packages, or you can use almost any Linux file browser. To access packages from a file browser, type the following into its "location" bar:

<nowiki>ssh://137.132.22.82:15011/home/sethhetu/packages</nowiki>

Replace "137...." with the public URL of the server (if it's changed). '''Do not''' replace "sethhetu" with your username ---I'm currently hosting the packages on my own userspace. After typing in the correct URL, hit "Enter" and you will be prompted to log in, like so:

<p align="left">
  <img src="images/400px-ssh_packages.png" alt="framework image" height="400" width="400"/>
</p>

You should see a list of packages like so:

<p align="left">
  <img src="images/400px-ssh_packages.png" alt="framework image" height="400" width="400"/>
</p>
[[File:list_of_packages.png|400px]]

You'll need two packages from this list:
* simmobility-'''VERSION'''-Linux.deb
* simmobility-gui-'''VERSION'''-Linux.deb

The '''VERSION''' should be the highest number; usually something like "X.Y.Z.DATE" for Debug builds. Also, make sure that the version is the same for both packages (this is not strictly required, but it will minimize the possibility of bugs). 

To retrieve these files, select the ones you want and choose "Copy" and then "Paste" them to your Desktop. Before you install them, it is a good idea to check if soci is available on your system:

<nowiki>apt-cache showpkg libsoci-core-gcc</nowiki>

If you get "N: Unable to locate package libsoci-core-gcc" as a result, you should read [http://137.132.22.82:15012/simmob/index.php/New_Developers_Guide#Installing_SOCI this section] of the install guide. In particular, you probably forgot to use '''equivs''' to create a fake SOCI package after installing from source.

Assuming SOCI is all set, type the following to install the Sim Mobility packages:

<nowiki>cd ~/Desktop
sudo dpkg -i simmobility*.deb

sudo apt-get install -f</nowiki>

To test that the install worked, type the following from any open terminal:

<source lang="email">simmobility_gui</source>

If the Sim Mobility GUI opens, your installation was successful.

You can upgrade your install of Sim Mobility at any time by repeating the above steps (downloading the .deb files and using dpkg -i to install them). Make sure you delete the old .deb packages from your Desktop first, or dpkg will get confused since you are catching multiple package names with the "simmobility*.deb" regex.