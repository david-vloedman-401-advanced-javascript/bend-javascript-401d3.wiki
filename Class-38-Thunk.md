# Asynchronous Redux Actions Using Thunk
Redux actions are dispatched synchronously by default, which is a problem for any applications that require communication to the outside world with remote API calls. 

## Thunk
Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store's dispatch method, which is then used to dispatch regular synchronous actions.

With redux, there is a function that can be passed into create store called applyMiddleware();

To use thunk as the middle ware it looks like this:

```const store = createStore(reducer, appliyMiddleware(thunk));```