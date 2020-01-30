# Message Queues

## Queue Server

A server that runs independently and handles messaging and routing of events between clients. Any client can publish a message to the server and any client can subscribe to receive messages from specific sources.

## Real-time vs. Queued messaging

Servers can simply receive messages from a client and immediately broadcast those messages to any client that is subscribed. In this system should a client become disconnected the message will still be broadcast causing the message to be missed by the disconnected client and will not be able to retrieve it. 

When you add a queue to this system, messages will be queued. It will keep track of the delivery status of every message and until the message is delivered it will remain in the queue. 