# Class 1 (2/10/20) 

**Install jest as a dependency **

`npm i -D jest` 

(-D add to dev dependencies, which are things the developer will need for development purposes, but is not required for app to run) 

Minimist parses command line functions 

***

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

***

# Class 3 (2/12/20) 
**Data modeling** 
MongoDB
ORM(Object-Relational Mapping) for MongoDB -- Mongoose 
1) Require library
2) Create a food schema (assign to variable) 

**Write all database operation as asynchronous**

https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-03/LECTURE_NOTES.md

***


# Class 4 (2/13/20) 
Lifecycle method -- method that runs on a mongoose object at a certain point in its lifecycle (CRUD gets invoked on object)

** Mongoose - 2 important lifecycle methods **
* Pre -- runs before we save/before the specified event gets called 
* Post  -- runs after any time we do something 

# Class 5 (2/14/20) 
Linked list is a collection of values in some particular order 

a -> b -> c -> d -> null
head -> tail -------> null

Arrays are random access -- you can access wherever in the array whenever you want
Linked list, you have the head and the tail, you have to traverse to get where you want(think of an audio tape with no rewind). Ever node knows the next node, and no node knows what came before it. 

doubly linked list
null <-> a <-> b <-> c <-> null
each node knows what came before it and what came after it 

** Why would you use a linked list instead of an array? ** 
Arrays leave an empty space, linked list you can just change to have a point to c
Common use -- tail recursive function. It looks at the head and then complete the function and then moves on to the next to complete the next function with a modified list? 

Linked list for fib sequence 
0 -> 1 -> 1 -> 2 -> 3 -> 5 -> 8 ->null 

**Implement a linked list in javascript **
```
class Node {
  constructor (value, next) {
     this.value = value;
     this.next = next;
  }
}

class LinkedList { 
  constructor(head) { 
  this.head = head;
  }
}

const a = new Node (a, new Node(b, null))
a -> b -> null
```
**OR** 
```
const b = new Node (b, null) 
const a = new Node(a, b) 

```
append a node to the end 
```
append(node) {
  if(this.head.next === null) {
    this.head.next = node }
}
```
extend for a linked list of any size 
```
append(node) {
  let current = this.head;
  while(current.next !== null) {
    current = current.next
  } current.next = node;
}

```

**BIG O**
(space & time)
Time complexity is - it's really hard to predict how long a computer program will take to run. We have a concept that lets us predict by how much the time it takes for something to run will grow. How long will this scale? By how much will it grow. O(n) = linear time.Linear correlation between the size of input and the length of time it take to run. The n refers to the size of the input/number of things in input. 

example of a constant -- adding two numbers since it will always take the same number of steps no matter how large the number is. 

How can i write the fib seq as a linked list
```
class LinkedList {
  make fib {
   let current = 0
   let next = 1
   let temp 
   while(true) { 
     temp = current
     current = next
     next += temp
     this.append(new Node(next, null))
   }
}

```
Big O would be O(n^2)because you're making a loop and your running through the loop n times, so it grows exponentially

When you have loop within in a loop you are looking at exponential complexity because your are looking at a 2D object. 

how can we make this faster?? 

```
generateFib () { 
  let current = this.head;
  let previous = null;
  while(current.next !== null) {
     previous = current;
     current = current.next
  }
  this.append(current.val + previous.val);
} 
```

**Space complexity **
What is space complexity? -- How much additional stuff did you create in your algorithm? 
Example of no space complexity O(1): 
`function add(x, y) {return x+y) `

space complexity of generateFib would be O(1) because we only ever create 1 new thing aka only adding one node

On every step of the traversal, set current to the next node and set pervious to current node.

**Semantic Versioning **
What is it? Major, Minor Patch (1.0.0) 
Major - changes that break backwards capability
Minor - backward compatible feature
Patch - bug fixes 

Backward compatible (or sometimes backward-compatible or backwards compatible) refers to a hardware or software system that can successfully use interfaces and data from earlier versions of the system or with other systems.

NOTESY 
most important thing is bin - bin stands for binary (in this context it means executable, this is what will actually run) 

# Class 6/7 (2/18/20) 
HTTP, CRUD, & REST 

HTTP knows nothing about what came before and after it. Everything that happens over HTTP is unique to that one HTTP request 

REST is architecture for using HTTP to do CRUD operations. 

HTTP and REST with Express 

Express allows us to build a server that listens to various routes and for various verbs and then it does stuff with the requested data. 

** CLASS DEMO **

Test Driven Development 

HOW TO WRITE SERVER TESTS 
* modularize your server (module.exports including server and start function) 
* require in the server by destructuring { server } = require('...../server.js');

### Class 8 (2/19/20) 

### Class 11 (2/24/20) 
**Stacks and Queue **
_**Stack**_
* Enter at top, exit at top
* First in Last out (FILO) & Last in First out (FILO)
* Recursive data structure
* Pop - to take something off top
* Push - to add to top 

_**Queue**_
* Enter at the back, wait for everyone forward, eventually you're at the front 
* Last in last out (LILO) & Fist in Last out (FIFO)
* Non recursive data structure 
* Enqueue - to add something to the back of a queue
* Dequeue - to remove from the front 

```
class Stack { 
  constructor() {
     this.top = null;
     this.storage = [];
  }
  peek() {
    return this.top; (too see the top of the stack) 
  }
}

```

```
class Queue {
  constructor() {
    this.storage = [];
  }
}
    
```

**IN CLASS DEMO**
TDD 
Will need to: 
- peek
- push 
- pop 

```
describe ('stack, () => {
  describe('peek()' => {
    let testStack = new Stack()
    describe('when the stack is empty', () => {
      it('returns the stack\'s top element', () => {
        expect(testStack.peek()).toEqual(top element/null)
      })
    })
   describe('when the stack is populated', () => {
    let testStack = new Stack();
    testStack.push('a');
    testStack.push('b');
    testStack.push('c');
    it('returns the top element of the stack', () => {
     expect(testStack.peek()).toEqual('c')
    })
    it('doesn\'t change the length of the stack', () => {
      expect(testStack.storage.length).toEqual(3);
    })
    })
  })
})
```

check coverage open coverage/1
shift and unshift can be used for push and pop methods 

### Class 15 (2/28/2020)
**Binary Trees**

--- Depth First --- 
Travers the tree along its edges until you get as far as you can, go back up and do it again on other branches.
Traditionally uses a stack 
Time is O(n)
Space is O(n)

Algorithm: 
Start at root
check to see if left is populated
if so, traverse from left
else, check if right if populated 
if so, travers from right 
else, 

Easiest way to do a depth first traversal is to do a call stack 
pseudo 
```
function traverse(root) {
  let current = root
  if(current ===null) {
    return
  } 
  output current.value
  if current.left !== null
    stack.push(current)
    traverse (current.left)
  if current.right !==null
    stack.push(current)
    traverse (current.right) 
  traverse (stack.pop())
}
```

```
function preOrder(root) {
output root.value
if root.left!=null
preOrder(root.left)
if root.right !==null
preorder root.right
}
```

**Breadth First Traversal**
Goes level by level (get me everything thats at depth 1, get me everything at depth 2, ...) 
Traditional way to do breadth first traversal is with a queue 
iterative solution, you can do recursive, but you would need to keep track of where you came from and it would be very difficult. 

Time - O(n)
Space - O(n) for worse case if your tree was really wide 

```
  queue = new Queue
function breadthTraversal (root) { 
  queue.enqueue(root) 
 while queue.peek() {
  const current = queue.dequeue();
  output current 
if not null 
  queue.enqueue(current.left)
if not null 
  queue.enqueue(current.right) 
}

}
```
### Class 16 (3/2/2020)
**Event-driven programming**
```
const EventEmitter = require('events'); //requires the built in Node module

const myEmitter = new EventEmitter(); //instantiates a new emitter 

myEmitter.on('event', callback() => {
do something 
}) ///adds event to listen to and what should happen when event happens 

myEmitter.emit('event') //invoke 
```

### Class 17 (3/3/20) 
### Class 18 (3/4/20)
Collaborative whiteboard so that everyone can draw on the same whiteboard app using socket.io

### Class 19 (3/5/20)
AWS! 


### Class 28 
React - build a tool that lets you send reqs to an API 

Fetch - build in method that works a lot like superagent. Returns a raw stream object so you'll need to extract the json form it 

```
constructor () => { 
super()
this.state = {
pokemon: []
}
}

getManyPokemon = async () =< { 
const raw = await fetch(pokemon_url) 
const data = await raw.json()
this.setState({
pokemon: data.results
```

RENDER ONTO PAGE 

```
render () {
  <div className ="app> 
    <Header /> 
    <button onClick={this.getManyPokemon}>Get Many Pokemon</button> 
    <PokemonList content = {this.state.pokemon} />
  </div> 
}
```

ON index.js 
```
return ( 
  <ul> 
   {this.props.content.map(pokemon =>{ 
     <li key={pokemon.name> 
        <a href = {pokemon.url}>{pokemon.name}</a>
     </li>
```

you can write additional props content such as 
``` If (this.props.content.length { 
return the render pokemon function 
} else { 
return ( 
<div> no pokemon yet</div> 

### Class 31 (3/23/20)

maps
```
const myMap = new Map()
myMap.size (will return 0) 
to add something to a map
myMap.set('fruitTypes', ['banana', 'orange', 'cherry])
            ^Key^                 ^ values ^

```