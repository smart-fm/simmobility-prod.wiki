##Description
Agents can communicate with other agents using MessageBus. The MessageBus in SimMobility is an fundamental component that allows agents to communicate with each others. Two kinds of communication exist in Message Bus. First communication is Event: For example, one agent can register for events. When this event occurs, the subscribed agent is informed of this event. Second communication is messaging: one agent can directly send messages to others when the sender definitely know the reference of the receiver.

The more details of implementation about Message Bus is described in the following pages : [Message Bus](https://github.com/smart-fm/simmobility/wiki/MessageBus)
 
##1 Communication via Messages
The Message Bus in SimMobility provides a global pipeline between different active agents, one agent can send messages to others with one frame tick delay or without any delay. The Message Bus can transfer two kinds of messages: instantaneous message and message with one frame-tick delay. The more details of implementation about messaging are described in the page : [Messaging](https://github.com/smart-fm/simmobility/wiki/Messaging).

###1.1 Instantaneous Message without any delay
This kind of message can be sent to others as soon as possible without any delay.  An instantaneous message is a message which is meant to be received by other agents instantaneously (without any delay). This is of course possible only when the sender and the receiver are within the same thread apartment. 

###1.2 Global Message with one frame-tick delay
This kind of message can be post to global messages queue which will be delivered to the target agent in the next frame, for example, if the frame tick is 5 seconds, the message will arrive at the target agent after 5 seconds delay. This is when the sender and receiver are without the same thread apartment. 

##2 Communication via Events
The Message Bus in SimMobility also provide the mechanism of registering or triggering any kinds of event between different active agents. An agent can subscribe a given event and will get notified when this given event is triggered by the publisher.The more details of implementation about events are described in the page: [Event](https://github.com/smart-fm/simmobility/wiki/Event)

###2.1 Instantaneous Event (Local Event)
This kind of event can be triggered to other agents as soon as possible without any delay. An instantaneous event is a event which is meant to be received by other subscribers instantaneously (without any delay). This is of occurrence possible only when the publisher and the subscriber are within the same thread apartment. When instantaneous events are triggered, the publishers and subscribers must be in the same thread context. This event message don't be put into message queue for subsequent distribution and processing.

### 2.2 Global Event.
This kind of event can be triggered to other agents which exists among different thread apartments. An global event is used to trigger events between active agents no matter with different thread contexts. Normally when an event message is triggered, this event message is first put into message queue for subsequent distribution and secondly delivered to the target subscribers in different thread context.

### 2.3 Time-based Event.
This kind of event can be triggered to other in the future. A time-based event includes a temporal time-window which will expire at a given target time. This event message will be delayed to trigger only when the duration time inside time-based event already expires. 