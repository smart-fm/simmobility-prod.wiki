# TODO in this document
* Clearly disinguish Person vs. Role (**@Ravi, can you help us to model it properly?**)
* Try to be as compliant as possible to the previous Taxi controller draft

# CURRENT IMPLEMENTATION STATUS
* Work in progress
   * Akshay is refactoring the code to be compliant with this design document
* Work accomplished
   * Greedy controller is ready
   * Akshay implemented [Ratti] controller algorithm almost completely. It handles sharing up to 2 travellers.
* Work needed
   * Travellers should be able to wait at the requesting node instead of escaping away toward taxi stands
   * Taxi vehicles or drivers should not be created by the BusController

# Introduction
A Mobility Service is a service provided by an organization (either public or private) satisfying trip requests from users. There may be different mobility services running in parallel, e.g. taxi service, Uber, Lyft, ... A single user may have access to different services at the same time and can choose on a trip-base. Actual trips are carried out by drivers. A drivers may join different services at the same time and is thus able to receive communication from any of them. Note that, in case of Autonomous Cars (AVs), we assume that the driver is a robot.
Each service controller receives requests from users, keeps them in a request queue and, periodically, decides a _schedule_ for a subset of drivers under its control, specifying the sequence of pick ps and dropoffs.

# Entities
The classes we use to model mobility services are depicted in the figure above. 


# References
[Ratti] Santi, P., Resta, G., Szell, M., Sobolevsky, S., Strogatz, S. H., & Ratti, C. (2014). Quantifying the benefits of vehicle pooling with shareability networks. Proceedings of the National Academy of Sciences, 111(37), 13290–4. https://doi.org/10.1073/pnas.1403657111