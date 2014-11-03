# Introduction
This page discusses the general design, requirements, and usage of Sim Mobility in MPI mode. Unlike multi-threaded Sim Mobility, the MPI module requires a lot of extra effort to use, but it is the only way to scale past a certain simulation size.

## Rationale
Sim Mobility uses two performance mechanisms: multi-threading (using boost::thread and barriers) and distributed computing (using boost::mpi). In general, the first of these is preferred, as it is robust, does not require spatial decomposition, and requires very little from the modelers' point of view. By comparison, MPI is harder to use, but it offers a few key benefits:

* It can be run on a cluster, rather than just 1 machine.
* Spatial decomposition allows it to scale to arbitrary sizes.
* Spatial decomposition can lead to better cache behavior.

The basic intuition is that at some point single-machine computation will fail (usually once RAM is exhausted and we start using swap space). At that point, the cost of running MPI is far outweighed by the performance of the combined system, and the possibility to simulate larger road networks.

## Compiling

Compiling the MPI code is relatively straightforward. First, clone the Sim Mobility repository, and then proceed to do a normal build (to make sure that works). Then, switch the current MPI branch (short-fix-mpi3), or if it has been merged already just switch back to master. Next, make sure the following is set to OFF in your CMakeCache.txt file:

```
SIMMOB_DISABLE_MPI:BOOL=OFF
```

Make sure you have the required libraries installed:

```
sudo apt-get install libboost-mpi-dev
```

Then, re-run the build:

```
cd dev/Basic/Debug
cmake ..
make clean
make -j 4
```

The build should complete like normal, and if you just run Sim Mobility like normal (without mpirun) then everything should still work as expected.

## Configuration

Sim Mobility in MPI mode requires a partitioning file to describe which nodes are located in which "zones" (where an MPI machine manages exactly 1 zone). To generate this, do the following:

```
cd dev/tools/pymetis
./partition.py  my_network_file  X
```

...where **my_network_file** is the network XML file you wish to partition, and **X** is the number of zones to partition this into. For example:

```
cd dev/tools/pymetis
./partition.py  ../../Basic/data/randnet_mpi_small.xml  2
```

Then, copy the resulting simmob.partition.txt file into **dev/Basic/private**, and add the following line to your config file in the generic_props section:

```
<property key="mpi_partition_file" value="private/simmob.partition.txt"/>
```

## Running

To run 2 MPI nodes on 1 machine (which is the easiest way to configure and also makes debugging easier), you can do this:

```
cd dev/Basic
mpirun -np 2 ./Debug/SimMobility_Short  data/your_config_file.xml 
```

Make sure the **2** in the example above matches your partition count. For now, the number of partitions must equal the number of MPI processes.

You can use **top** to ensure that two physical Sim Mobility processes are actually running. You can also look for duplicate console lines for simulation completion percentages, and you can examine the output files that are combined at the end of the simulation (in machine 0).

To run 2 MPI nodes on 2 machines (which is useful for running actual simulations), do something like the following:

```
cd dev/Basic
mpirun --hostfile mpi_hosts.txt -np 2 ./Debug/SimMobility_Short  data/simrun_scal_50k.xml 
```

Here, the file **mpi_hosts.txt** should contain a list of servers (including the current one) that MPI should know about. For example, the file might look like this:

```
mymachine1.smart.mit.edu
mymachine2.smart.mit.edu
```

Be careful! If you only specify one host and run two MPI processes, they will be multiplexed. To make sure that you set up your hosts correctly, you should ssh into each node and ensure that exactly 1 Sim Mobility process is running.

Note that virtual file systems make things more complicated. In other words, you will have to make sure that the Sim Mobility binary and all relevant config files are copied to each node and are accessible from at runtime. Don't worry; MPI will throw an error if it can't figure out how to start your process.

## Example

A complete example is currently on the HPC server. You can run it like so:

```
ssh fmhpc01
simmobility/dev/Basic

#Non-MPI mode (but MPI-enabled binary)
./Release/SimMobility_Short  data/simrun_scal_50k.xml

#MPI mode, 2 mpi nodes, 1 machine
mpirun -np 2 ./Release/SimMobility_Short  data/simrun_scal_50k.xml

#MPI mode, 2 mpi nodes, 2 machines
mpirun --hostfile mpi_hosts.txt -np 2 ./Release/SimMobility_Short  data/simrun_scal_50k.xml
```

**Warning**: Make sure that the "-np" number matches that of the config file you are using:

```
$ cat data/simrun_scal_50k.xml | grep partition_large

<property key="mpi_partition_file" value="private/simmob.partition_large_2regions.txt"/>
```

Note that we are using the 2region partition file, so we have to use -np 2. 

**Warning**: Also make sure you have enough nodes in the mpi_hosts file:

```
$ cat mpi_hosts.txt | grep -c fmhpc

2
```


## Expected output

The output mechanism of Sim Mobility with MPI is a bit buggy. If you run every MPI process on one machine, your output files will all be merged correctly into an out.txt file. If you use multiple machines, you will have to manually copy all the files to one machine and then concatenate the files yourself.


# How It Works

The best way to understand how the MPI partition management works is to read through the code. The most relevant files are:

* **shared/partitions/PartitionManager.hpp** --- This is the central MPI management class for Sim Mobility as a whole. A single instance of this exists if MPI is enabled and the program was started using mpirun on at least 2 nodes. This class dispatches most of its functionality, since we expect the mid and long term to have radically different distributed computation assumptions than the short term.
* **shared/partitions/[CutLine|RoadNetLookup|SegPartInfo].hpp** --- These files contain the raw data from the partitioning file, as well as some secondary information that is calculated at runtime. In particular, they describe how the road network is being partitioned.
* **short/partitions/ShortTermBoundaryProcessor.hpp** --- This implements most of the functionality for transferring agents between MPI nodes and mirroring them back. It is the central MPI management class for the short-term simulator.
* **short/partitions/Serializables.hpp** --- This file contains several minimal classes that can all be serialized through boost::serialization.
* **short/partitions/Transmute.hpp** --- This describes how to marshall data between normal Sim Mobility classes and those defined in the previous file. This is necessary, as we have several different serialization options in Sim Mobility, and some things (such as Road Network classes) do not need to be transferred directly.

We will now cover each of these files (and some macros) in turn, but, as always, the code is the best place to look for clarifications.


## The SIMMOB_DISABLE_MPI macro

The SIMMOB_DISABLE_MPI macro is defined in shared/conf/settings/DisableMPI.h. It is generated from your cmake options, and is needed because we don't want to require MPI as a dependency unless the user wants it. There is nothing more frustrating than compiling and configuring a library (like openMPI) on a machine just to satisfy a dependency that you don't even need.

The key thing to remember about SIMMOB_DISABLE_MPI is that it should be used as **little** as possible. In particular:

* It should be used in header files to block out MPI-only includes (like #include <boost/mpi/communicator.hpp>).
* It should be used in header files to block out MPI-only classes and structs (like boost::mpi::environment).
* The MPI-related classes (like PartitionManager) should use something like CHECK_MPI_THROW to disable functionality, but the constructor/destructor of these classes should usually not throw.
* The CPP files for our own MPI classes (like PartitionManager) can block out the entire implementation (except the constructor/destructor).

Note that the CHECK_MPI_THROW macro is often used like this:

```
//In the *.hpp file:
class Whatever {
  void startMPIEnvironment() CHECK_MPI_THROW ;
};
```

This will expand to the following:

```
//If MPI is enabled:
class Whatever {
  void startMPIEnvironment()  ;
};

//If MPI is disabled:
class Whatever {
  void startMPIEnvironment() { throw std::runtime_error("MPI function called in a non-mpi context"); } ;
};
```

There are other ways to do this (pure abstract classes and null pointers, the private-implementation pattern, finagling cmake to hide the directory, etc.), but this is probably the easiest to understand while still being fairly convenient. 


## The PartitionManager

The PartitionManager exists at the **shared** level, which means it is generic in its assumption that "MPI should be used", but also "we don't know how it will be used". So, it basically dispatches everything to a BoundaryProcessor, which has sub-classes in **short**, **medium**, and **long**. This is assigned to the PartitionManager in main_impl.cpp using setBoundaryProcessor().

In terms of lifecycle methods, the PartitionManager is very simple:
* Some time after the config file is parsed, loadHmetisPartitioning() is called, which loads the hmetis partition file generated using our Python script, and generates some additional bookkeeping information using generateHMetisSecondaryInformation(). Then, it calls initialize() on the current BoundaryProcessor, which causes even more information to be generated by the given BoundaryProcessor subclass.
* Directly before the AuraManager updates, **one** of the WorkGroups will call postAgentUpdateTick(), which performs all the agent movement and mirroring tasks. Note that, as a result of this, the PartitionManager currently ONLY works for Agents on the WorkGroup that calls postAgentUpdateTick(). Thus, if TrafficSignals were to be mirrored (which will be required eventually), there will need to be some code restructuring. However, Drivers, Pedestrians, and other Person-related Roles will work with no additional changes.
* After loading the road network, printToFile() is called to ask **each** MPI node to print its bounding-box and cut-line information to files named out.network_M0.txt, out.network_M1.txt, etc. These files are typically small, and the rest of the non-MPI road network items are still located in out.network.txt (they are put there by MPI rank 0).
* getMpiRank() returns the rank of the current MPI process, and getMpiSize() returns the total count. Many tasks need to be done "by only 1 MPI process", so we often let MPI rank 0 handle these. Also, things that need to be written to files often append the MPI rank of the writer, such as the dynamic road network items in printToFile(), or the mirrored agents in the normal output file.
* Once the entire simulation is done, MPI rank 0 collects and merges all output files into out.txt. This works flawlessly **IF** the MPI processes are using a shared filesystem (like on the HPC cluster). To ensure that all processes are finished writing to their respective log files, the function sendEmptyTimeTick() is called once all output files have been closed. This performs an mpi::gather operation (centered on rank 0) and can be thought of as an empty synchronization tick.
* getSegmentPartInfo() and getFullSegmentMap() relate to the secondary bookkeeping information, which is stored in the SegPartInfo struct, described below.


## The SegPartInfo

Each RoadSegment that starts in one MPI zone and ends in another zone has a SegPartInfo instance that describes its positioning. This describes the upstream/downstream zones (where "upstream" means "fromNode"), and the CutLines used to determine when an Agent has crossed over into the downstream zone. The BoundingBox information is used to request Agents from the AuraManager that **might** have crossed over, after which a CutLine check is performed. 

Note that this class is technically a fusion of **shared** data (the upstream/downstream zones) and **short** data (the cut lines and bounding boxes). You might want to separate it into two classes once we add a BoundaryProcessor for the medium term.


## The CutLines

A CutLine provides an efficient, sensible way of asking "is this position upstream or downstream of the cut line?". It does this using basic math (and probably needs some unit tests). 


## The RoadNetLookup

Consider this: at some point, one MPI zone will have to tell the other "an Agent has a destination **Node** of <something>". The challenge here is that <something> is usually a pointer, and pointer equality does not work between different machines.

There are several solutions to this. If you are 100% sure that your Nodes, Segments, etc. all have unique IDs (like in the XML format), then you can treat <something> as the Node ID. However, we currently do not enforce this (we should!), so the RoadNetLookup class exists to map Nodes from one machine onto those from another machine.

Essentially, this is done by assigning IDs (starting from 1) to road network objects at they are needed. So, if an Agent crosses the CutLine with the path <0x10, 0x20, 0x70, 0x80>, and the RoadNetLookup knows that the MPI zone it is going to already knows about 0x20 and 0x80 (which have IDs 2 and 3), then it will assign the following IDs to the path: <4, 2, 5, 3>, and will serialize 0x10 and 0x70 and send them to the zone **first**.

Road Network classes are serialized by using a matching technique: Nodes are unique on their (x,y) positions, RoadSegments are unique on their (from,to) Nodes (again, using the "translated" IDs, not the pointers), etc.

Complicating this, the IDs of objects you are _sending_ differs from those you are _receiving_. Anyway, the whole thing works quite well, and is templatized to add make adding new classes easy. However, it should **definitely** be replaced as soon as we can guarantee unique **AND REPEATABLE** node, segment, link, and lane IDs.


## The BoundaryProcessor

This will be described in detail when we discuss the ShortTermBoundaryProcessor. However, the function verifyAgentsByRank() should be described now: basically, it is (optionally) called when we want to ensure that we are not currently managing any Agents that are already past their cut lines. This can be very useful when tracking down MPI-related errors.


## The ShortTermBoundaryProcessor

The ShortTermBoundaryProcessor is the short-term simulator's implementation of the BoundaryProcessor abstract class. Its boundaryProcessing() method performs the following tasks:

* Calls clearFakeAgentFlag(), which scans the fakeAgents array. Any fake agents have their "fake" flags set to false. This flag will be toggled back to true later in the update loop if a fake agent with the same ID is sent by a neighbor zone. Thus, any agents in the fakeAgents array with their flags set to false when clearFakeAgentFlag() is called are clearly leftover, and are deleted.
* Calls checkBoundaryAgents(), while collecting the results in a BoundaryUpdateStatus object. This method processes downstream and upstream nodes of relevant Segments, and determines if this MPI process should send or mirror an Agent to another zone. This, in turn, will serialize Road Network objects using the RoadNetLookup.
* Calls performMpiCommunication(), which does exactly what you would expect. Note that communication is done by performing isend() and irecv() on all **neighbor** MPI nodes, NOT on **all** MPI nodes in existence. This should allow the system to scale evenly past 7 MPI nodes. After isend() and irecv() are called, wait_all() is called on all the pending requests.
* Calls processPackageData() for all neighbors. This creates real and fake Agents based on the information received from the other neighbor nodes. It also updates the RoadNetLookup as appropriate. If a fake Agent already exists, it is not re-created, but is rather updated and has its "fake" flag set back to "true".
* Calls removeStaleFakeAgents(), which is badly named. This function merely signals to the parent WorkGroup that any non-fake Agents that are still non-fake at the end of this time tick should be removed from the all_agents set.

The ShortTermBoundaryProcessor's update phase returns a BoundaryUpdateStatus object to the parent WorkGroup. This object contains a list of Agents to add to Workers (these are the Agents that crossed the main cut line), a list of Agents to remove from Workers (these are also Agents that crossed the main cut line, but from this MPI process's point of view), and a list of Agents to remove from the all_agents list only (these are the fake agents that no longer exist).


## Transmute.hpp and Serializables.hpp

These short-term classes exist to help marshal data from the actual objects we are used to (such as RoadSegments, TripChainItems) to simpler classes that are more efficient and unambiguous to serialize (such as SegmentSkel and TripChainItemSkel). 

Some parts of this process are needlessly confusing, such as the way we handle null pointers, or the fact that a DriverSkel can be **either** a real driver or a fake driver, and serializing the wrong one will cause the program to crash. So be careful when modifying these files, and make sure you test your changes early and often. 
