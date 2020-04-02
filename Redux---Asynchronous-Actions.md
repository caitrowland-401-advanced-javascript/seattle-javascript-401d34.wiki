### Thunking for Data
**Using Redux actions to connect to remote APIs via _Thunk Middleware_**

* The action you dispatch from your React App returns a function, not an actual action object, which is what Redux expects and requires
* Thunk inspects every dispatched action and then either lets it go through (in the case of a normal action that returns an object) or it processes the function and then dispatches what that function returns.
* Middleware is implemented as a curried function that ultimately evaluates the action and determines whether it’s a function or not and if so then they will get invoked with the store's dispatch() and getState() methods