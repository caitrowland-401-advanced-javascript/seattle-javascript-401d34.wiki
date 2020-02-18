### Express Routing 
* Event driven system 
`app.get('/thing', (req, es) => {})`
* Request Object
   * parameters, query strings 

* Response Object 
   * responsible for sending data back to the browser 

### Express Middleware 
* A series of function that 'goes through'
* Types - Application & Route
* Application middleware- 
 - error handing
 - bringing in other routes 
 - applies defaults
 - json, body and form parsing
 - runs on every request

* Route middleware 
 - dealing with specific things for route 

### Modularization & Separation of Concerns 

### CRUD 
* post (create) 
* get (read)
* put (update) 
* get (destroy) 

### Server Teting 
* export server as module 
* you can use supertest to run your tests
* you can wrap superagent in a module which allows you to mock a new agent module 

