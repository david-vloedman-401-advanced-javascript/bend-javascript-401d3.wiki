# Async

## Hoisting
Certain declarations are hoisted to the top of the code and declared prior to other code regardless of where the functions exist in the actual file.

## The call stack
Every asynchronous function in javascript is put into what is referred to as a call stack. When functions return they are removed from the stack. 

## The callback queue
Async functions use callback functions that are fired. When the async function returns the callback is fired and removed from the queue and the next can be fired. When the async function has not returned and is waiting, other code can be run. 