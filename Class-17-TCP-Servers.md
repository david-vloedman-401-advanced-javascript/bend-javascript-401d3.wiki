# TCP Servers

## Event Queues

Utilizing a central hub for emitting events creates a single queue for event firing and subscribing.

## TCP

The transmission control protocol is a protocol commonly used for 2-way communication between to hosts. It uses packets of data to transfer information. Within this protocol certain things exist to keep the stream error-free and ordered. It has means of traffic control to keep things from being congested and transmission limits to ensure a reliable delivery of data between hosts.

## TCP Packets and Headers
Within a TCP packet, the first few bytes are designated as headers which contain address information, redundancy checks for integrity, sequencing number of the packet in the stream, acknowledgement number signifying the next packet in the sequence to expect, etc. 

 