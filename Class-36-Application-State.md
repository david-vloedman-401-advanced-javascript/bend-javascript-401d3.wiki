# Redux

The main advantage of Redux is the efficiency it provides. It allows you to store your state in what is called a "Redux Store" and uses actions to call reduces, which in turn manipulate your state however you see fit.

## Redux Store

```const store = createStore(reducer)``` 

Creates a redux store, very similar to the context API. In the same vein, you wrap your application with the store like you would with a context you created.

```
   <Provider store={store}>
     <App />
   </Provider>
```

You do this by passing in a store to the "Provider" component.

## Reducer
A reducer typically consists of two things: the initial state, and the reducer itself. The reducer essentially, can be passed an action and a state. Within the reducer rules and logic are applied to handling the state.
