# Class 1 (2/10/20) 

**Install jest as a dependency **

`npm i -D jest` 

(-D add to dev dependencies, which are things the developer will need for development purposes, but is not required for app to run) 

Minimist parses command line functions 

# Class 2 (2/11/20) 
**test**
```javascript 
describe('Addition functions`, () = > { 
 it('2+2 should equal 4', () = > {
expect (2+2).toEqual(4)
})
 if( '2+2 should not qual 5', () => {
expect (2+2).not.toBe(5);
})
```
https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-02/LECTURE_NOTES.md 

# Class 3 (2/12/20) 
**Data modeling** 
MongoDB
ORM(Object-Relational Mapping) for MongoDB -- Mongoose 
1) Require library
2) Create a food schema (assign to variable) 

**Write all database operation as asynchronous**

https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-03/LECTURE_NOTES.md


# Class 4 (2/13/20) 
Lifecycle method -- method that runs on a mongoose object at a certain point in its lifecycle (CRUD gets invoked on object)

** Mongoose - 2 important lifecycle methods **
* Pre -- runs before we save/before the specified event gets called 
* Post  -- runs after any time we do something 
