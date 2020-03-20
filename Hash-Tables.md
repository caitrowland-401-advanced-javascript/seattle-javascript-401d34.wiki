### Hash Tables 
* **Hash** is the result of some algorithm taking an income string and converting it into a value that could be used for either security or some other purpose. Hash use it to determine the index of an array 
* **Buckets** is what is contained in each index of the array of the hash table 
* **Collisions** - is what happens when more than one key gets hashed to the same location of the hash table 

### When to use them
* Hold unique values 
* Dictionary
* Library 

### What are they? 
_Data structures that utilize key value pairs_
* The basic idea of a hash table is the ability to store the key into this data structure, and quickly retrieve the value
* A hash is the ability to encode the key that will eventually map to a specific location in the data structure that we can look at directly to retrieve the value
  -- the hash function takes a key and returns an integer


### Hashing 
**Create a Hash**
1) Create an array 
2) Do some sort of logic to turn that key into a numeric number value 
  1) Add or multiply all the ASCII values together.
  2) Multiply it by a prime number such as 599.
  3) Use modulo to get the remainder of the result, when divided by the total size of the array.
  4)Insert into the array at that index

**Collisions**
* A collision occurs when more than one key hashes to the same index in an array.
* Collisions are solved by changing the initial state of the buckets
* Instead of starting them all as null we can initialize a LinkedList in each one!
* Since different keys can lead to the same bucket it’s important to store the entire key/value pair in the bucket, not just the value.

* Hash maps 
**do this to store values** 
  * accept a key
  * calculate a value 
  * Use modules to convert the hash int an array index
  * store the key with the value by appending both to the end of a linked list 
**to read values**
  * accept a key
  * calculate the hast of the key
  * use modules to convert the hast into an array index
  * use array index to access the short LinkedList
  * search through bucket looking for a node with a matching key/value pair

**Bucket sizes**
* if a hash map has only a few buckets it will be densely full and have many collisions
* if a hash map has more buckets it will be more sparsely populated, there will be less collisions, but there may be a lot of extra empty space.

### Internal Methods 
Add() - to addd 
Find() - takes in a key, gets the Hash, and goes to the index location specified. Sees if key exists and return a value
**Contains()** - will accept a key, and return a bool on if that key exists inside the hashtable. 
**GetHash() **- will accept a key as a string, conduct the hash, and then return the index of the array where the key/value should be placed.

