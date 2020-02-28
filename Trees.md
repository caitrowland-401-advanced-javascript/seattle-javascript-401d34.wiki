**Binary Trees** && **Binary Search Trees**

**Common Terminology** 
* Node - node is the individual item/data that makes up the data structure
* Root - the root is the first/top Node in the tree
* Left child - the node that is positioned to the left of a root or node
* Right child - the The node that is positioned to the right of a root or node
* Edge - edge in a tree is the link between a parent and child node
* Leaf - a node that does not contain any children
* Height - determined by the number of edges from the root to the bottommost node

### Traversals 
* Traversing a tree allows us to search for a node, print out the contents of a tree, and much more! 

**Depth First**

* Prioritizing going through the depth (height) of the tree first.
* methods include:
- pre-order - the root has to be looked at first, then read preorder function code from top to bottom
- in-order
- post-order 
* The most common way to traverse through a tree is to use recursion

**Breadth First** - iterates through the tree by going through each level of the tree node-by-node
- Traditionally uses a queue

### Binary Trees 
* Binary Trees restrict the number of children to two
* There is no specific sorting order
### Binary Search Trees 
* type of tree that does have some structure attached to it
* nodes are organized in a manner where all values that are smaller than the root are placed to the left, and all values that are larger than the root are placed to the right
* searching a BST can be done quickly, because all you do is compare the node you are searching for against the root of the tree or sub-tree.
