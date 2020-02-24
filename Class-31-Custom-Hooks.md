# Custom Hooks

Custom hooks can help to make your code more dry by pulling out logic that is used in multiple places. It also allows you to make use of the useEffect lifecycle.

## Use cases

* Handling forms!
* Pre-fetching API data!
* Connecting to services!

## Conventions

Hooks are exported as a function and should use the convention of useXXX() to signify that they are hooks. Hooks can have unique signatures taking and returning whatever you need them too.  