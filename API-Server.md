### Express: Router Parameters 

* Middleware that has to run on 10 out of 15 of your routes requires you to either put it on all the routes and make it ignore the requests without a certain parameter or put that special middleware on every route with a that parameter.
* Express lets you run middleware only when certain parameters are present and expected, eliminating that choice.

### Sub documents in Mongoose 
* With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model.
- Useful when a document contains potentially a list of other documents 
* Sub Documents are great for supportive data such as comments on a blog post, but they’re not “populated” unless you do this manually.

### Joining Data/Documents in Mongo
* Note that noSQL Databases don’t really join, and doing so generally is considered an anti-pattern. Ensure that you’re modeling things in the most logical way for this data store.
* populate() is a method we can use in Mongoose to connect 2 collections
Method 1: physically joining using a reference to another collection

