# Context API

## Context 
Context provides a way to pass state down to do components in a 'provider' and 'consumer' relationship. A provider, provides state and methods for manipulating it to consumers. 

Components can opt in to being a consumer to receive the state from the provider.

```<SomeContext.Consumer>```

By wrapping your component in the tag above, your component has then opted in to receiving the state provided by 'SomeContext.


     