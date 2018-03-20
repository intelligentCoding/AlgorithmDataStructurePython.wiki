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
