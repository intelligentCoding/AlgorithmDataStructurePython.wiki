## Singly Linked List
* A **Singly Linked List**, in it's simplest form, is a collection of **nodes** that collectively form a linear sequence. 
* Each Node stores a reference to an object that is an element of the sequence, as well as a reference to the next node of the list. 
* Airport codes in example figures.

![](http://i63.tinypic.com/16bk4r7.png)

* The list instance maintains a member name **Head** that identifies the first node of the list.
* In some applications another member named **Tail** that identifies the last node of the list. 
![](http://i67.tinypic.com/bezgrd.png)

* Nothing points to head because it is the beginning of the list. 
* We can identify the tail as the node having none as it's next reference. 
* This process of going throughout the nodes is commonly known as **Traversing** the linked list. 
* Because the next reference of a node can be viewed as a **link** or **pointer** to another node, the process of traversing a list is also known as **link hopping** or **pointer hopping**. 
* Each node is represented as a unique object, with that instance storing a reference to it's element and a reference to the next node (or None) 
* Note the change of the diagram for simplicity. 

![](http://i67.tinypic.com/10p6l49.png)

* An **important property** of a linked list is that it does not have a predetermined fixed size. 
* It uses space proportionally to it's current member of elements. 
### Insertion to head
* To insert a new element at the head of the list:
* * We create a new node
* * Set it's element to the new element.
* * Set it's next link to refer to the current head.
* * Then set the list's head to point to new node. 
* 1. **Before the Insertion**
![](http://i67.tinypic.com/bhm9du.png)
* 2. **After creation of a new node.**
![](http://i66.tinypic.com/i2m6nl.png)
* 3. **After reassignment of the head reference.** 
![](http://i63.tinypic.com/5cej9i.png)

### Insertion of tail
* We can also easily insert an element at the tail of the list, provided we keep a reference to the tail node. 
* * Create a new node.
* * Assign it's next reference to None
* * Set the next reference of the tail to point to this new node.
* * Then update the tail reference itself to this new node. 
* 1.** Before the insertion**
![](http://i63.tinypic.com/2pso935.png)
* 2. **After creation of a new node.**
![](http://i67.tinypic.com/juj18h.png)
* 3. **After reassignment of the tail reference.**
![](http://i65.tinypic.com/fuvnnr.png)
* **Note** that we must set the next link of the tail in (2) before we assign the tail variable to point to the new node in (3). 

### Removing  an Element from Singly Linked list
* Removing an element from the **head** of a singly linked list is essentially the reverse operation of inserting a new element at the head.
* 1. **Before the removal**
![](http://i68.tinypic.com/25i0mc7.jpg)
* 2. **After linking out the old head**
![](http://i65.tinypic.com/2qnr28z.jpg)
* 3. **Final Configuration.** 
![](http://i66.tinypic.com/5e8i7n.jpg)

### Removal of element at tail
* We cannot easily delete the last node of a singly linked list.
* Even if we maintain a tail reference directly to the last node of the list, we must be able to access the node before the last node in order to remove the last node.
* But we cannot reach the node before the tail by following next links from the tail.
* If we want to support such an operation efficiently, we will need to make our list **Doubly Linked**. 
### Implementation of Singly Linked List
```python
class Node(object):

    def __init__(self, value):

        self.value = value
        self.nextNode = None

a = Node(1)
b = Node(2)
c = Node(3)

a.nextNode = b
b.nextNode = c
```
### Pros
Linked Lists have constant-time insertions and deletions in any position, in comparison, arrays require O(n) time to do the same thing.

Linked lists can continue to expand without having to specify their size ahead of time (remember our lectures on Array sizing form the Array Sequence section of the course!)

### Cons
To access an element in a linked list, you need to take O(k) time to go from the head of the list to the kth element. In contrast, arrays have constant time operations to access elements in an array.

## Doubly Linked List
 * In a double linked list, we define a linked list in which each node keeps and explicit reference to the node before it **and** a reference to the node after it.
* These lists allow a greater variety of O(1)-time update operations, including insertions and deletions.
* We continue to use the term "**Next**" for the reference to the node that follows another.
* We have a new term "**prev**" for the reference to the node that precedes it. 
### Sentinel Node
* We add special nodes at both ends of the list.
* A **header** node at the beginning of the list.
* A **Trailer** node at the end of the list.
* These "Dummy" nodes are knows as **Sentinels** (or guards).
![](http://i63.tinypic.com/24lmx75.jpg)
 
### Insertion into Doubly linked List
* Every insertion into our doubly linked list representation will take place between a pair of existing nodes.
* When a new element is inserted at the front of the sequence, we will simply add the new node between the header and the node that is currently after header. 
![](http://i65.tinypic.com/2e5mveu.jpg)

### Insertion of a Node to front
* 1. **Before the operation**
![](http://i66.tinypic.com/2is9zl2.jpg)
* 2. **After Creating the new node**
![](http://i67.tinypic.com/6pckyc.jpg)
* 3. **After linking the neighbors to the new node.** 
![](http://i66.tinypic.com/15oszso.jpg)

### Deletion of Node
* The two neighbors of the node to be deleted are linked directly to each other.
* As a result, that node will no longer be considered part of the list and it can be reclaimed by the system.
* Because of sentinels, the same implementation can be used when deleting the first or the last element of sequence. 
![](http://i64.tinypic.com/2dt7k7a.jpg)