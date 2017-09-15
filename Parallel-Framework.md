SimMobility features a robust, relatively novel approach to massive scalability that is designed to take advantage of the processing power of modern hardware. The majority of computations performed by SimMobility are done by Agents in their `update()` functions. Agents with a similar update frequency are grouped into the same **WorkGroup**, wherein they are distributed among a number of **Workers**. This structure enables a number of optimizations in parallel processing, discussed later.

The diagram below depicts the idea of WorkGroups, Workers and agents within the workers.

![work groups](images/workgroups.png)

Agents can generally remain ignorant of the Worker they are assigned to. They can communicate with other Agents on any other Worker thread through the use of `Shared<>` variables or the message bus, which are described in detail later.

### Parallelism
As mentioned previously, SimMobility achieves parallelism by packing Agents into Worker threads and then running through each Worker's list of agents in parallel. An agent is added to a Worker automatically based on its `startTime`, and is removed and deleted if it returns `UpdateStatus::RS_DONE` at the end of its update tick. Agents can also move between Workers in the same WorkGroup using mechanisms which are relatively straightforward. 

To enforce time synchronization, each worker, after processing all its agents for the given time step, waits for all other threads to complete. No worker can proceed to the next time step before all workers have finished for the current time step. After all workers finish the processing of a time step, they can start together the processing of the next.

### Communication
Given this design, the main concern with Workers is communication. Specifically: how do Agents on different Workers communicate with each other in an error-free, repeatable and performant way?

The typical intuition to use locking (mutex-based) communication has some potential pitfalls. First, it limits the repeatability of the simulation. If Agents [0..100] are reading a value that Agent 50 is updating during that time tick, then both the update order of the Agents and the inherent parallelism of the system will ensure that not every Agent sees the updated value. This can introduce a large amount of nondeterminism into the system without any practical way of dealing with it. Second, locking can lead to poor performance on many-cored systems, especially in traffic simulation with its high degree of inter-agent data dependency. As the number of discrete processing units on a system increases, this becomes more of a problem.

SimMobility solves this problem in three ways:
* buffered variables
* messaging system
* events

#### Buffered variables
Instead of locking, SimMobility uses _buffering_ to handle inter-agent communication wherever feasible. A typical _shared_ variable is defined for an agent using the syntax `Shared<int> x;`. Shared variables must only be updated (using `x.set(<value>)`) by one agent in one time tick, but can be read by any number of Agents simultaneously (using `x.get()`). After each time tick, all Shared variables are set to the value that they were assigned in `.set()` of that time tick. Thus, if one of these variables is updated during a certain time step, every read operation on it will return the non-updated value. The updated value will be available only starting from the next time step, i.e., after the .set() function of the current time step has run. In other words, `Shared<>` variables are always one time tick delayed, but they introduce no additional cost in terms of synchronization. 

Note, also, that an Agent's `Shared<>` variables must be announced to the system in the function `Agent::buildSubscriptionList();` see the code and inline comments for more explanation. Agents can modify the subscription list using the variables `toAdd` and `toRemove` inside the class `UpdateStatus` (which is returned by `Agent::update()`).

WorkGroups can exist at different granularities. For example, the “Person” work group (for Drivers, Pedestrians, and other general Agents) can tick every 100ms, while the “Signal” work group ticks every 1s. In terms of interacting time granularities, the `Shared<>` variables inside the Signal class are updated 100ms after they are set ― not 1s later. This allows Drivers to interact with Signals at the highest time resolution,
without adding needless busy-waiting on the part of the Signal. Note that, due to the way interacting time granularities work, two Signals will see each others' `Shared<>` variables update at a 1s interval, even though the update effectively happens after only 100ms.

#### Messaging
In some cases, immediate interaction between agents may not be necessary. The messages can be asynchronous without any impacts. SimMobility has an in-built asynchronous messaging system that can help in such scenarios. All agents are registered as message handlers. Therefore, any agent can send any notification with a message payload to any other agent irrespective of which worker they belong to. 

The messaging system, known as the [Message Bus](MessageBus), works closely with the worker threads. Each worker consists of an input queue and an output queue. The diagram below shows the components of the message bus. 

![message bus](images/message_bus.png)

When an agent sends a message to another agent, the message is dropped in the output queue of the sender's worker right away. At the end of the time step, before proceeding to the next time step, the message bus kicks in to collect all messages from the output queue of every worker and dispatches  the message to the input queue of the receiver's worker. Later in the subsequent time step, every worker does a thread-local dispatch of the message to the receiver agent. It is guaranteed that if a message was sent in the current time step, the recipient agent will receive the message before it updates for the next time step. 

#### Events
Please, refer to [this page](https://github.com/smart-fm/simmobility-prod/wiki/Event).

#### Barriers
In the parallel computing terminology, a barrier is a point in the computation at which all the workers must wait. Only after all the workers have arrived to that point, they can proceed all together. In other words, a barrier is a synchronization point.

The diagram below shows the workers and barriers that work together in each time step of the simulation. 
![workers and barriers](images/workers_and_barriers.png)

**NOTE**  
* Boxes in orange color execute in parallel
* Boxes in purple color execute serially
* Barriers operate across work groups. Workers from all work groups wait at each barrier until all other workers have finished executing till that point. 

There are four barriers in each time step to force the workers to synchronize.  
* **Frame tick barrier**: Majority of computations take place before the this barrier. Every worker goes through its own list of agents and allows them to update for that time step. 
* **Flip buffers barrier**: The buffered variables are flipped in this barrier. Staging of new agents for simulation and un-staging of finished agents from the simulation also takes place in this barrier. 
* **Distribute messages barrier**: All asynchronous messages are collected from the output queues of each worker and distributed to appropriate input queue of the target workers managing the message recipients. This barrier is also used for any post-processing that needs to take place in the main thread after all agents have been processed. Examples of such post-processing tasks are the update of spatial index tracking agent locations in each time step in short-term and virtual queue processing in mid-term supply. 
* **Macro tick barrier**: It is possible to set-up work groups to operate at a larger time resolution. The macro-tick barrier helps to synchronize the frequency of the macro-ticks. 

After the last barrier for the current time step, the simulation repeats the same sequence of execution through the barriers for the subsequent time step. The workers go through this cycle indefinitely as long as the simulation is active. The main thread serves as the timekeeper and keeps the simulation active for precisely the duration of the configured simulation run-time.  

### Eliminate Parallelism
For debug reasons, it may be useful running SimMobility with only one core, to have all the operations accomplished in a simple order, which is simple to check.

If you want to remove parallelism, put to 1 the following values:
 * `<preday>/<threads>` in `data/simrun_MidTerm.xml`
 * `<workers>/<person>`, field `count` and `<preday>/<threads>` in `data/simrun_MidTerm.xml`
 * `<pathset>/<thread_pool>` in `data/pathset_config.xml`
 * In `medium/main_impl.cc` in the `performMain()` you should set something like:
```
	WorkGroupManager wgMgr;
	wgMgr.setSingleThreadMode(false);
```

and recompile again

In Short Term:
 * in `data/simrun_ShortTerm.xml` workers/person and io threads
 * In `short/main_impl.cc` in the `performMain()` you should set something like:
```
	WorkGroupManager wgMgr;
	wgMgr.setSingleThreadMode(false);
```

and recompile again