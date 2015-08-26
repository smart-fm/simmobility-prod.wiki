= &nbsp;<center>'''Designs White Board'''</center>  =

The Design White Board is a collection of WikiPages that contain the discussions on SimMobility design.&nbsp; 

'''Simulator Components''' 

:[[Long Term Simulator]]

:[[Medium Term Simulator]]

:[[Short Term Simulator]]

:[[Integrated Simulation GUI]]

<br> 

'''General/Shared Components''' 

:[[Agent class hierarchy]] Describes the various agent classes and their relationships.
:[[Road Network classes]] Describes the various classes for road network objects such as intersections, lanes, zebra crossings, etc.
:[[Various Utility classes]] Describes miscellaneous classes which are generally useful but don't fit under any specific category.
:[[The AuraManager (aka BigBrother)]] Describes the <code>AuraManager</code> class and how agents can quickly get a list of nearby agents. 
:[[The EventManager]] Describes the <code>EventManager</code> class and how agents can publish or subscribe for the events.
:[[Messaging]] Describes shared classes that can help to build components capable of exchange messages asynchronously and synchronously.  
:[[Parallel & Distributed SimMobility Framework]] Describes the <code>Framework</code> scalable software framework design in SimMobility. 
:[[The Partition Manager]] Describes how map is partitioned and how computers communicate with each other, in order for distributed transportation simulation.
:[[Driving Behavior]] Describes the Driving Behavior Models <span style="color:#009000"> TEXT </span>

:[[Database Tables]] Describes the relationships and attributes of the Tables in the Database 
:[[Logging Framework]] How to log errors/warnings/output; read this before you type "std::cout" anywhere.
:[[Input Data Format]] Describes the Architecture and Format of SimMobility's Data input. 
:[[Activity Based Modelling]] Describes the Architecture and Format of SimMobility's Data input. 
:[[Trip Chains]] Describes how trips and activities of an agent are chained and used in the simulation.
:[[Trip (Chains) Generation]] Describes how trips and trip chains are generated.
:[[Public Transit]] Describes how the Public Transit (Buses) trips, schedules, drivers & vehicles are associated in the simulation.
:[[Sim-Tree Design]] Describes how Sim-tree supports range queries in the simulation.
:[[NUMA Optimization]] Describes how the simulation is optimised when running on machines with NUMA.
:[[Conflux]] Describes the design and working of confluxes in the mid-term supply simulator
:[[Communication Simulator]] The Simmobility's bridge to External Entities like other Simulators or Applications.
:[[Commsim Serialization Format]] Explains how messages are sent between Sim Mobility agents and "clients" (ns-3, emulators, etc.)
:[[MPI Merged Output]] Explains changes to out.txt relating to MPI, and how to use them.

'''Misc issues''' 

:[[Using Headers Correctly]] Explains how to organize *.cpp/hpp files and #include statements. If you don't know why this is important, you should definitely read this!
:[[Code Organization and Compile Time Speedup]] Covers issues with our current code base's design, particularly those related to slow compile times.
:[[All About Config Files]] Everything you never wanted to know about config files and the "shared/conf" folder.
:[[Traffic condition info across machines]] Describes how traffic condition of the entire road network can still be available even when the network is decomposed across a cluster of computers. 
:[[Interfacing SimMobility and ns3]] A whiteboard discussion on how SimMobility can interoperate with the ns3 project which simulates smart phones.
:[[Coding Consistency]] Looking to start a discussion on coding consistency. (Not the style guide so much as a default Eclipse style.)
:[[Geometry for the SimMobility developers]] Some geometry lessons that may be of use to the SimMobility developers.  Examples include calculating the angle between 2 lines, the point on a line segment closest to a given point, and the intersection point between 2 line segments.
:[[Git Repository Cleanup]] What I removed and why.
:[[CHECK_MPI_THROW]] A brief explanation of the CHECK_MPI_THROW macro and why you might want to use it.
:[[FYP TODO LIST]] Task list for FYP.


'''Performance Analysis''' 

:[[Performance Knowledge]] &mdash; What Is Important for Performance?
:[[Profiling Toolkit]]&mdash; What toolkit to use for profiling?
:[[January 2012 Performance Analysis]] &mdash; Results from the performance tests before/during/after the workshop.
:[[September 2012 Performance Improvement]] &mdash; Improve R* Tree in AuraManager
:[[April 2013 Performance Improvement]] &mdash; SimMobility on Hermes (MIT)
