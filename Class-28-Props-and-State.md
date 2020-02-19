# Props and State

## Forms and Input

React forms maintain internal state. Inputs in react are, in every case I can think, stateful components. This mean that we must manage state of inputs through our own components. The parent of the form manages the state of all its children and passes state it requires through the use of properties. Using event triggers, such as onChange we can update the state of our container or parents to handle changing of its state.

## Props

Components have arbitrary inputs called props. Props are passed into components and are the equivalent of functional parameters. Props are technically the name for the object passed into a component constructor and will attached to the component object and accessed through `this.props`