# Event Driven Applications

## Event Driven Programming

Events drive a lot of our lives. Cause and effect relationships are everywhere. 

Software can be event driven and respond to events as well.

## Emitting an Event

Node.js comes with a module called EventEmitter. We can create an object to append events and handlers to. With the same object we can fire or 'emit' the events and in turn run any functions listening for that event.

This module can also remove or unsubscribe specific functions from certain events or remove all subscribers from a particular event.

The EventEmitter is a fairly simple module and is basically an implementation of the observer pattern. It is very useful for having all your events handled by a central point.

