# API Server

## Routing and Middleware

When routing in express parameters given through the route can be read. 

How can we use these parameters to determine whether or not a piece of middleware should be run?

Some requests may not have all the data or simply not meet the needs or require a piece of middleware to be run on it. 

### Router

In express, we can use the router to use a specific piece of middleware when certain parameters exist within the request. 

By using the `router.param()` function, we can pass in a parameter, that if exists in a request, run this function.

`router.param('isDavid', (req, res, next, id) => console.log('Nice, you're David'));`