# Component Composition

## Routing
In react you can use a 'react-router' to toggle the visibility of components based on the url/route the user engages; this facilitates creating a SPA, or single-page application.

When creating elements that would traditionally allow navigation and linking between pages of a web application you use anchor tags `<a>`.

When using the react-router you have to use the built in component `<Link />` in place of any anchor tags. 

## Composition
### Logical
One of two ways of composing your objects is called logical. This entails sending data down to the child components and having those children possess the logic of rendering the output.

### Logic-less Children
The other side of the coin is creating children that simply consist of JSX with the data passed down from the parent embedded.