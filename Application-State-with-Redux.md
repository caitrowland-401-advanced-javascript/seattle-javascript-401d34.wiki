## Redux
3 Main components 
* State
* Reducers
* Actions

### Store
**Where your application state is stored**
* Identifies the various reducers and middleware that need to be made available and used globally 

### Reducers 
**hold and manage state**
* Typically manage just one part of the larger application state

### Actions
**are like an event with a payload**
* Action creator function returns an action object with the action type to preform and data to preform it with

* When an action is dispatched, a reducer responds to it and receives that payload back where it then operates on the stat using it. The store brings it all together. 
