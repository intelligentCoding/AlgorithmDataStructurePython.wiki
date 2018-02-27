In linked Lists each node is composed of a data and a reference/link to the next node in the sequence. It is a very simple and common data structure. Linked lists can be used to implement many other data types: stacks and ques. ]

**The principle benefit:** The benefit of linked list over conventional array is that the list elements can be easily inserted or removed without reallocation or reorganization of the entire structure because the data items are not stored in memory or on disk in one block. 
### When to use Linked List or Array?
|                               | LinkedList    | Arrays(Arraylist)|
| ------------------------------|:-------------:| -----------------|
| Indexing                      | O(n)          | O(1)             |
| Insert/Remove at begining     | O(1)          | O(n)             |
| waste space                   | O(n)          | O                |
* Use linked lists if you want to insert/remove elements at the beginning.
* Use linked list if the size is changing frequently...otherwise use arrays. 
* use arrays if you need random access:: it can be done very quickly in O(1) constant time. 
### Advantages of Linked List
* Linked lists are dynamic data structures (arrays are not).
* It can allocate the needed memory in run-time.
* Very efficient if we want to manipulate the first elements. 
* Easy Implementation. 
* Can store items with different sizes: an array assumes every element to be exactly the same size.
* It's easier for a linked list to grow organically. An array's size needs to be know ahead of the time, or re-created when it needs to grow. 