Every person, at any given point during the simulation, has a role. The role defines what the person will do in each time step of the simulation. The role is aligned with the person current trip chain item.  

The following roles are implemented in the Short-term simulator:  
* Driver
* Bus driver
* Passenger
* Pedestrian
* Wait bus activity
* Activity performer

For every role, we create a specific class derived from the generic `Role` class. This class is used to capture the properties of the role. Additionally, we create movement facet classes derived from the `MovementFacet` class for every role. These are used to capture the movement behaviours for the respective roles.  

The details of the implementation of each role are given below.

## Driver
## Bus Driver
## Passenger
## Pedestrian
## Wait Bus Activity
## Activity Performer