# React Testing and Deployment

## React Testing
### Snapshots
Making assertions on rendered content in a specific state of an application
### Render Testing
Making assertions based on inspection of the DOM tree
### Shallow Testing
Testing against the container component, but not it's children
### Mounting
Testing against the full component and it's children. Allows inspection of the DOM and state.

## Deployment 

React uses a node service to create a live website that refreshes as you write code. This is different from a deployment and is only there to aid you in development.

`npm run build`

This command outputs a static website containing on the HTML, JS and CSS files required by your application, similar to the 'live-server' from 201.


