# Combine Reducers
As your application becomes more complex, you will want to make multiple reducers that do specific things, rather than having one large reducer that touches everything. 

The ```combineReducers()``` function creates a single object of multiple reducers that can be given to create store. 

You can provide keys to reducers when passing to them to combineReducers

```
mainReducer = combineReducers({person: personReducer, location: locationReducer});
```

