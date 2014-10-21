# Introduction
This page discusses the general design, requirements, and usage of Sim Mobility in MPI mode. Unlike multi-threaded Sim Mobility, the MPI module requires a lot of extra effort to use, but it is the only way to scale past a certain simulation size.

# Rationale
Sim Mobility uses two performance mechanisms: multi-threading (using boost::thread and barriers) and distributed computing (using boost::mpi). In general, the first of these is preferred, as it is robust, does not require spatial decomposition, and requires very little from the modelers' point of view. By comparison, MPI is harder to use, but it offers a few key benefits:

* It can be run on a cluster, rather than just 1 machine.
* Spatial decomposition allows it to scale to arbitrary sizes.
* Spatial decomposition can lead to better cache behavior.

The basic intuition is that at some point single-machine computation will fail (usually once RAM is exhausted and we start using swap space). At that point, the cost of running MPI is far outweighed by the performance of the combined system, and the possibility to simulate larger road networks.

# Compiling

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


# Running
