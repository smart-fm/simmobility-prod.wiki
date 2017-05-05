Figures can be modified from this [google folder](https://drive.google.com/drive/folders/0B6ZsLaCJRtpfRWhpcDlEZEJzVEU?usp=sharing).

# TODO in this document
* Understand what `User` and  `Driver` are in Mid and Short term. (**@Ravi, can you help us in this?**)
* Try to be as compliant as possible to the previous Taxi controller draft
* Not urgent
   * Think about a cookbook of functionalities decoupled from the classes. Have a look at [Builder](https://www.tutorialspoint.com/design_pattern/builder_pattern.htm) or [Decorator](https://www.tutorialspoint.com/design_pattern/decorator_pattern.htm) or other design patterns.

# CURRENT IMPLEMENTATION STATUS
* Work in progress
   * Akshay is refactoring the code to be compliant with this design document
* Work accomplished
   * Greedy controller is ready
   * Akshay implemented [Ratti] controller algorithm. It handles sharing up to 2 travellers.
* Work needed
   * Travellers should be able to wait at the requesting node instead of escaping away toward taxi stands
   * Taxi vehicles or drivers should not be created by the BusController

# Introduction
A Mobility Service is a service provided by an organization (either public or private) satisfying trip requests from users. There may be different mobility services running in parallel, e.g. taxi service, Uber, Lyft, ... A single user may have access to different services at the same time and can choose on a trip-base. Actual trips are carried out by drivers. A driver may join different services at the same time and is thus able to receive communication from any of them. Note that, in case of Autonomous Cars (AVs), we assume that the driver is a robot.

We distinguish two types of mobility service:
* **On Hail Taxi Service**: This service represents the classic urban taxi service, in which each driver acts independently, without any centralized controller. The users of this service are `OnHailTaxiUsers` and the drivers are `OnHailTaxiDrivers`. Each `OnHailTaxiUser` can be picked up by any `OnHailTaxiDriver` at any point of the street. If taxi stands are present, the `OnHailTaxiUser` walks to the closest one and waits there. `OnHailTaxiDrivers` take autonomous decisions about whether to pick up or not any user on the street or at the taxi stand, and about where to go while cruising.

* **On Call Mobility Service**: Users of this service are `OnCallMobilityServiceUsers` and drivers are `OnCallMobilityServiceDrivers`. Moreover, a centralized `Controller` is needed to manage both users and drivers. In this service, users do not communicate directly with the drivers in the street, but send messages to the controller, which assigns to them a specific driver. In this service, the users do not move toward the closest taxi stand, but go to the pick up node that the controller has decided, which in the simplest case is the same node where the user is when she generates her request. Moreover, `OnCallMobilityServiceDrivers` are restricted to only pick up the `OnCallMobilityServiceUsers` the controller has decided.


# On Call Mobility Service
Each service controller receives requests from users, keeps them in a request queue and, periodically, decides a _schedule_ for a subset of drivers under its control, specifying the sequence of pickups and dropoffs.

The classes we use to model mobility services are depicted in the figure below. 
![](https://github.com/smart-fm/simmobility/raw/mid-ftr-taxi-controller/images/classes.png)

## Interactions
The sequence diagram below is an example of typical sequence of interactions between the entities specified so far.
![](https://github.com/smart-fm/simmobility/raw/mid-ftr-taxi-controller/images/sequence.png)
`MobilityServiceControllerManager` (or, briefly, `Manager`) (i) reads from the input (**DB or XML?**) the mobility services that must be instantiated, (ii) instantiate the relative `MobilityServiceController`s (or, briefly, `Controller`s) and (iii) keeps a `map` of the pointers to them vs. their identifiers. The meaning of the other classes will is specified in the following sections. Whenever a `OnCallMobilityServiceUser` (or, briefly `User`) is constructed in the simulation, she gets from the `Manager` a list of pointers to the `Controllers` to which that user has access (**How do we choose the subset of services that we want to make accessible to each `User`**?). Note that `Manager` is an pure simulation abstraction and it does not match any entity in reality. Indeed, in reality users already knows a list of services that they can access (they can browse the web, make a call on the phone, use an application to contact those services) and do not need any external entity that tells them. Moreover, there is no entity that "creates" services, as they are run by independent organizations.

Each `OnCallMobilityServiceDriver` (or, simply, `Driver`) chooses (**from where do we take this information?**) with which on call service she wants to work. At any moment, she can send a `joinMsg` or `leaveMsg` to the different controllers. If she is currently joining a certain service, she will receive the `schedulePropositionMsg`s from the respective controller. 

`OnCallMobilityServiceUsers` send `TripRequestMsg`s to different controllers, which keep those in a pending list. Every `scheduleComputationPeriod`, a `Controller` calls on itself `satisfyRequests()`, which retrieves the position of all the Drivers and calls `computeSchedules()`, which computes a list of `Schedule`s. Note that, while `satisfyRequests()` does the same operations for all the controllers, `computeSchedules()` is an algorithm that is specific of the kind of service (this is why it is `abstract`). A schedule defines the sequence of operations the `Controller` wants the `OnCallMobilityServiceDriver` to perform, e.g., moving from a node to another (either leaving to the `Driver` the freedom to choose the path or specifying it), stopping at a certain node to recharge energy, to have a break or to pick `OnCallMobilityServiceUsers` up or drop them off. Based on the computed schedules, the controller generates `TripProposition`s to the users, specifying the exact pick up and drop-off location, a time window in which the user must wait at the origin location to be picked up, a time window in which she is expected to arrive to the drop-off location and a price. A `OnCallMobilityServiceUser` may accept one of the propositions or decline all. In case it accepts, the controller selects a `OnCallMobilityServiceDriver` and a `Schedule`, among the precomputed ones, to satisfy the selected trip proposition. Then, the controller sends this Schedule to the Driver. The `OnCallMobilityServiceDriver` evaluates the `Schedule` and can accept or refuse. If it accepts, the driver starts to obey to the schedule. Otherwise, the controller must find another schedule to satisfy the proposed trip.
While the driver performs her schedule, she notifies to the controller every time she drops off a user.

For simplicity, for the moment, we assume that the controller only computes one TripProposition per TripRequest, it just computes one `Schedule`, the `User` always accepts the TripProposition and the Driver always accepts the ScheduleProposition.

## Subtypes of On Call Mobility Services

### Uber-like
In this kind of service, the `Driver` is free to decide the path to reach the next pick up location from its current one, the drop off location and what to do, e.g. where to cruise, in case no passengers are in. The schedules of a Uber-like service are a sequence of `ScheduledPickUps` and `SchedulingDropOffs`. In general, the same `SchedulePickup` may concern more than one user. The same applies to a `ScheduledDropOffs`. In general, more than one user can be in the vehicle at any moment, as long as the capacity of the vehicle is not exceeded. The parameter `maxSharing` of the controller determines the maximum number of people that can be present at a moment, subject in any case to the maximum capacity of the vehicle. If a controller has `maxSharing=1`, then no sharing is possible and a pickup up can only be followed by a drop-off (and not another pickup). In this case, the service represent an on-call taxi service (**how to model the situation when I am with my friends and we decide to take a taxi together?**). 

### AMOD-controller
Like the Uber-like service, except that the `Controller` decides the exact paths that the vehicle has to traverse.

# Input-Output
## Output
At the end of the simulation we will find a `mobilityService.csv` with a row for each trip request with the following columns (**@Akshay, if some of them are not needed, please tell me. If some of them are not used now to get your result, you do not need to compute them, just write am empty field, like `, ,` at their place**):
* request id
* user id
* service id
* request creation time
* origin location center
* origin location radius: the `Users` who issued this request was accepting to be picked up in a circle centered in the origin location center and with radius specified in this column. If the user wants to be picked up exactly at the location center, the radius will be 0.
* destination location center
* destination location radius
* earliest pick up time
* latest pick up time: the user was accepting to be picked up in the interval between the earliest and the latest pick up time
* earliest drop off time
* latest drop off time
* actual start location
* actual destination location
* request processed timestamp: the first time that the controller reads this request from its request queue
* actual pick up time
* actual droop off time

# References
[Ratti] Santi, P., Resta, G., Szell, M., Sobolevsky, S., Strogatz, S. H., & Ratti, C. (2014). Quantifying the benefits of vehicle pooling with shareability networks. Proceedings of the National Academy of Sciences, 111(37), 13290–4. https://doi.org/10.1073/pnas.1403657111