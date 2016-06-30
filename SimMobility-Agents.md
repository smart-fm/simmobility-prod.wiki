SimMobility is predominantly a time stepped simulation platform. The interval of time in each step varies drastically between each of short, mid and long term levels.  
Generically speaking, an **agent** is any entity in the simulation which has some task to do in every time step (or periodically every few time steps) of the simulation. The concept of agents is used as a powerful encapsulation technique to model anything which temporally changes  state.   

Software agents are entities which  
* can sense the world around them
* can interact with other agents
* make their own decisions based on data and interaction
* perform actions based on data and interaction

**Disambiguation:** The word _agent_ in this document does not (only) refer to persons making trips and activities in the simulation. The word refers to SimMobility software agents which include a wide range of entities like persons, traffic lights, loop-detectors, bus and train controllers, bus-stop and train-station agents etc.  

### Agent class hierarchy
