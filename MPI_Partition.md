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



