### HTTP 
* Hyper Text Transfer Protocol - a stateless request-response application layer protocol 
* Used to build distributed, collaborative, hypermedia information systems
* Clients are hosts that make requests to that service

### HTTP Requests 
* First line of the request contains the method, URL, and http version
* Following lines are requests headers 
* A header is a key value pair separated using a colon 
* Safe methods should only be used for info retrial and should not change the server state
* Idempotent method means if two identical requests are made they should get an identical response 
* Cacheable means the client should be able to cache the response 

### HTTP Response 
* The first line contains the HTTP version, status code, and status message 
* Following lines are requests headers and are formatted exactly the same way as the headers 

### REST 
* REpresentational State Transfer 
* Can reference, manipulate and transfer state
* A “RESTful Endpoint” is a URI that identifies the resource
* Generally speaking, RESTful endpoints deliver data in JSON format
* an architecture for preforming RUD operations over HTTP

### REST Documentation (Swagger) 
* The standard for documenting REST APIs is with a “live” documentation system: Open API (formerly “Swagger”)
* Present developers a way not only see how to use an API, but to actually use it
