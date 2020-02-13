## JS Data Modeling 
* Data modeling in Javascript is the process of taking a real world or conceptual idea and encoding it into Javascript’s built in data types. 
* Boolean values should be used when the data can have only two states.
* Numbers should be used when the data could support arithmetic operations.
* Strings should be used when the data is representing a natural language. 
* Arrays should be used to bundle multiple pieces of like data. 
* Objects should be used to bundle multiple pieces of different data.

## Modeling Behaviors 
### Implementation 
* The specific means by which a data model interacts with a persistence layer

### Normalization and Validation 
* Sanity checking data to ensure that it conforms to the modeling rules, integrity checks, etc prior to doing any operations with it.

## NoSQL Databases
### SQL 
* Normal/Traditional db's are relational - aka they store data in rows and columns and link related records through keys and pointers 
* Highly structured 
* Tabular data 

### No SQL 
* DB based on document storage - puts all the info into one record 
* Typically keyed by ID so it acts like an object 
* Document databases are great for “Read-Heavy” usage and frequent aggregations.

** NoSQL Data Modeling ** 
* Start by considering what data you NEED
* Work backwards 

