##FRAMEWORK
SimMobility is being designed to be: activity-based; multi-modal; multi-scale; fully modular; and consistent across levels. Below we further explain each of these concepts. 


###Activity-based

To simulate uncertain future it is essential to estimate travel demand correctly in response to the various changes in the supply of the urban system or changes in the urban policy. In future there can be new infrastructure (e.g. integrated transport hub) or new mode of transportation (e.g. autonomous vehicle) or new policies (e.g. satellite based road pricing) available, which doesn’t exist today. Activity based modeling help us to understand individual’s travel pattern during the day in response to these new changes.

In SimMobility, representation of individuals as agents in the model is necessary for simulating how people will react in the uncertain future. The decision process of the agents is modeled by an activity-based approach. Activity-based modeling improves on single-trip modeling by combining multiple trips and activities into the schedule that drives the demand for transportation networks. 


###Multi-modal 

One of the promising approaches to current mobility problems such as congestion, high accessibility demand at certain places, environmental impacts and energy consumption is considering the transport system from a multi-modal viewpoint. To support multi-modality SimMobility explicitly simulates private traffic, public transit, pedestrian traffic as well as freight transportation, and allows agents to switch between these modes over the course of a given day. SimMobility is also designed in such a way that it can simulate new mode of transportations which doesn’t exist today such as autonomous vehicle, flexible mobility on demand, electric vehicle etc. 
In SimMobility various behavioral models are developed to represent individual’s choice to avail different mode. In today’s time individuals receives various information about the network through various sources like variable message sign, mobile communication or even through social network sites. A policy based adaptive route choice model is also developed to represent individual’s route & mode switching based on the information available about the network and how they react to it.


###Multi-scale
<p align="center">
  <img src="https://raw.github.com/kakalibasak/wiki-images/master/SimMobility Framework.png" alt="Framework image" height="400" width="400"/>
</p>