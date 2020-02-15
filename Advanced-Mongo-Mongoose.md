## Testing Mongo

### In-memory database pros & cons 
Pros: 
* no need for mocks - code is directly executed 
* faster development - since you don't have to build a mock for every operation, the process is faster and more straightforward 
* more reliable tests - you're testing the actual code 
* tests are easier to build

Cons: 
* probably need seeing
* more memory usage
* tests take longer to run 

## Coding 
1. Run npm init to set up project 
2 Add dependencies with npm install -- save mongoose & npm install -- save-dev jest mongodb-memory-server 
3. write code to test 
4. configure jest 
5. In-memory db handling 
6. write some tests 


## Interface & Repositories 
* A design pattern is a reusable solution to a general problem
* Repository pattern is a kind of container whee data access logic is stored. It hides the details of data access logic from business logic 

The separation of data access from business logic have many benefits. Some of them are:
* Centralization of the data access logic makes code easier to maintain
* Business and data access logic can be tested separately
* Reduces duplication of code
* A lower chance for making programming errors

