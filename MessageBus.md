# Message Bus

*MessageBus* is a system which aims to facilitate the communication among entities, agents and other components since these are running within *SimMobility* workers. 

The basic idea is to have a simple and static API for communication using messages and events. In this system we are differentiating the concept of message and event where we are considering the following:

* **Messages:** one-to-one communication

     > *e.g AgentA sends a message to AgentB*

* **Events:** one-to-many communication 

     > *e.g BusAgent notifies all passenger agents subscribed to the BUS_STOPPED event*

##How does it work?

 

##Threads & Synchronization
MessageBus is totally thread-safe within *SimMobility* workers. For now, is not recommended to use MessageBus within external threads. The reason for this is that the system uses SimMobility   
A system with facilities

##Limitations
- Boost and threadlocalstorage