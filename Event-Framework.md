##Description
The Message Bus in SimMobility is an fundamental component that allows agents to register for events, which are well-defined occurrences such as the arrival at a node, the passage of a certain amount of time, or communication from another agent. When an event occurs, the agent is informed of this event. 

The current implementation of the Message Bus is a specialization of the Publisher-Subscriber design pattern. In addition, it has capabilities for time events during the simulation based on the simulation time. Publish-Subscriber is design pattern derived from the well-known Observer design pattern. Normally, it is useful when it is necessary to have software components which are capable to produce events and notify subscribers when an event is fired.
 
##Communication via Messages
The Message Bus in SimMobility provides a global pipeline between different active agents, one agent can send messages to others with one frame tick delay or without any delay. The Message Bus can transfer two kinds of messages: instantaneous message and message with one frame tick delay.

###Instantaneous Message
This kind of message can be sent to others as soon as possible without any delay.  An instantaneous message is a message which is meant to be received by other agents instantaneously (without any delay). This is of course possible only when the sender and the receiver are within the same thread apartment. 

###Message with one frame-tick delay
This kind od message can be post to global messages queue which will be delivered to the target agent in the next frame, for example, if the frame tick is 5 seconds, the message will arrive at the target agent after 5 seconds delay. This is when the sender and receiver are without the same thread apartment. 