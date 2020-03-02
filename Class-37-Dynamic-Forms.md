# Dynamic Forms in React

## Controlled Components
Input elements that make up the form are rendered inside of a component with callbacks that then allow the state of its container component to manage state and data from the forms.

## Uncontrolled Components
Another way of handling forms is called Uncontrolled Components. It is more like the traditional way of implementing form because the input form data is stored within the DOM and not within the components state. Each input element maintains its own state which is update when the input values change. You can then query the DOM for the value of a specific input field. 