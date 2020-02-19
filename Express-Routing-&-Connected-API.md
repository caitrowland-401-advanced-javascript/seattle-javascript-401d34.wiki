Routes can be managed in separate modules from the main server which changes 
- the entry point
- hub, exported server
- data models 
- routes and handlers 

** Express Routing ** 

* Routing refers to how an application’s endpoints (URIs) respond to client requests.
* A route method is derived from one of the HTTP methods, and is attached to an instance of the express class.
* Route paths, in combination with a request method, define the endpoints at which requests can be made. 
* Route paths can be strings, string patterns, or regular expressions.
* Route parameters are named URL segments that are used to capture the values specified at their position in the URL.
* Route handlers can be in the form of a function, an array of functions, or combinations of both, as shown in the following examples.
* Use the express.Router class to create modular, mountable route handlers. 
