### Message Queues
* A Queue server runs independently, and is tasked with routing events and messaging between clients.
* Client can publish message into the server
* client can subscribe to receive a message type 
* The Queue server is tasked with receiving any published message and then distributing it out to all connected and subscribed clients

**What is a message** 
*  A package of information, categorized by queue and event. 
  - Queue - which bucket to the message belong to
  - Event - what happened 
  - Payload - data associated with event 

**Real Time v Queued Messaging** 
* **Real Time** - messages are processed and immediately broadcast to subscribers. If subscriber loses connection, they will miss the message 

* **Queued** - keeps track of the delivery status of every event/message. A broadcast will queue up messages until they can be delivered 

