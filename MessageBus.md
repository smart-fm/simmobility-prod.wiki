# Message Bus

*MessageBus* is a system which aims to facilitate the communication among entities, agents and other components since these are running within *SimMobility* workers. 

The basic idea is to have a simple and static API for communication using messages and events. The system differentiates the concept of message and event and it uses the following assumptions:

* **Messages:** one-to-one communication

     > *e.g AgentA sends a message to AgentB*

* **Events:** one-to-many communication 

     > *e.g BusAgent notifies all passenger agents subscribed to the BUS_STOPPED event*

![Figure 1: MessageBus architecture.](http://137.132.22.82:15012/simmob/images/7/7e/MessageBus.png)

##How does it work?

As the figure above shows MessageBus is a system which is integrated within SimMobility components. Internally, MessageBus creates for each SimMobility worker the following components:

* **Input Queue:** Messages to be handled on the current thread context.
* **Output Queue:** Messages to dispatch to the correct thread context.
* **Event Publisher:** Used internally to manage events within the thread context.

- Internally, Events are treated as messages
- Explain flow
- No locking.

_(**NOTE:** These components are injected automatically using **thread local storage** which means that developer does not need to do nothing special to create/setup them.)_

##Threads & Synchronization
MessageBus is totally thread-safe within *SimMobility* workers. For now, is not recommended to use MessageBus within external threads. The reason for this is that the system uses SimMobility   
A system with facilities

##Limitations
- Boost and threadlocalstorage