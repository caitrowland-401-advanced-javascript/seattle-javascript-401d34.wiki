## What is a linked lists? 
A sequence of Nodes that are connected/LINKED to each other. Each Node references the next Node. 

2 types of lists 
* singly 
* doubly 

## Terminology 
* Linked lists - data structure that contains notes that links to the next node in the list 
* Singly - the number of references the node has. Singly linked list means that there is only one ref that points to the next node 
* Doubly - there are two refs within the node. It can ref both the next and the previous 
* Node - individual items that live in the linked lists 
* Next - property contains the ref to the next node 
* Head - ref type of Node to the first node in the list 
* Current - the node currently being looked at 

## Traversal 
* Cannot use a foreach or for loop 
* Depend on the ** next ** value 
* Best way to approach is with a while loop 

* Order of operations is extremely important 

## Linear data structures 
* There is a sequence and an order to how they are constructed and traversed
* In non-linear data structures, items don’t have to be arranged in order

## Memory management 
* Biggest differentiator between arrays and linked lists is the way that they use memory in our machines
* Linked lists don't need to take up a single clock of memory. Memory can be scattered throughout. 
* Linked lists are dynamic data structures - an shrink and grow in memory

