### Combined Reducers 
**Pulling in more than one reducer from the source and created a keyed object from them**

Why? 
* Each reducer should only have 1 part of the state to manage
* Each reducer should have its own actions and creators, but they can cross over and both be dispatched 

Example: If two reducers have a 'RESET' action type, if it is ever dispatched by an action creator, both of the reducers would respond. 