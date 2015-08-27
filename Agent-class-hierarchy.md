<center><font size="+3">The Agent class hierarchy</font></center>

== Top Level classes ==

<uml>
skinparam classAttributeIconSize 0

class Entity {
    +update()
}

Entity <|-- Agent
Entity <|-- Vehicle
Entity <|-- Signal
Entity <|-- LoopDetector
Entity <|-- ERP_Gantry
</uml>

An <code>Entity</code> object has an <code>update()</code> function which runs during every
simulator time-step.  Subclasses must implement the <code>update()</code> function.

[[User:Fclim|Fclim]] 04:12, 20 October 2011 (UTC): The <code>LoopDetector</code> and <code>ERP_Gantry</code> classes are also described in
[[Road Network classes]].  Both
classes should become subclasses of <code>Entity</code> since
they are not passive road network objects but are active objects which require an
<code>update()</code> function.  Loop detectors count passing
vehicles and ERP gantries charge them.  They are also subclasses of <code>RoadItem</code> so that
they can be listed in the <code>RoadSegment</code>'s <code>obstacles</code> list.

== Agent and Role classes ==

<uml>
Agent <|-- Person
Person "1" o- "1" Role
Role <|-- Driver
Driver <|-- PrivateCarDriver
Driver <|-- BusDriver
Role <|-- Pedestrian
Role <|-- Passenger
Role <|-- Cyclist
</uml>

A <code>Person</code> object has a <code>Role</code> object which changes during the simulation
session.  When a pedestrian boards a bus, the <code>Pedestrian</code> object is deleted and a
<code>Passenger</code> object is created.

== Vehicle classes == 

<uml>
Vehicle <|-- PrivateCar
Vehicle <|-- Bus
</uml>

[[User:Fclim|Fclim]] 04:12, 20 October 2011 (UTC): We can extend this hierarchy by adding a <code>Rickshaw</code> class.  Is this object
driven by a <code>Driver</code> object or <code>Cyclist</code> object?

[[User:Fclim|Fclim]] 04:12, 20 October 2011 (UTC): Should we have a <code>Car</code> subclass of <code>Vehicle</code> and have
<code>PrivateCar</code> and <code>Taxi</code> subclasses of <code>Car</code>?

== Relationship between <code>Vehicle</code>, <code>Driver</code>, and <code>Passenger</code> ==

<uml>
skinparam classAttributeIconSize 0

class Vehicle {
    -driver : Driver*
    -passengers : vector<Passenger*>
    -capacity : unsigned int
    +board(driver : Driver*) : bool
    +alight(driver : Driver*) : void
    +board(passenger : Passenger*) : bool
    +alight(passenger : Passenger*) : void
}

Vehicle "1" o- "0 or 1" Driver : driven by
Vehicle "1" o-- "*" Passenger : carries

note "board() fails if the vehicle already has a driver." as N1
note "board() fails if the number of passengers is equal to its capacity." as N2

Vehicle .. N1
Vehicle .. N2
</uml>

[[User:Fclim|Fclim]] 04:12, 20 October 2011 (UTC): <code>Driver</code> and <code>Vehicle</code> are separate objects with the same location
when the driver is using the vehicle.  Both objects should be returned by the <code>AuraManager</code>.
Should pedestrians and other drivers query the <code>Driver</code> or <code>Vehicle</code> object
or both in their collison avoidance code?  The <code>Driver</code> object should have zero or
little width and length while the
<code>Vehicle</code> object takes up significant space.