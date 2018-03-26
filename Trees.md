* A tree Data structure has a root, branches, and leaves. 
* The difference between a tree in nature and a tree in computer science is that a tree data structure has it's root at the top and it's leaves on the bottom. 
![](http://i65.tinypic.com/ofvb04.jpg)

* The picture above demonstrate that **Trees** have hierarchy and more General things are at the top and more specifics are near the bottom. 
*  A second property of trees is that all of the children of one **Node** are independent of the children of another node.
* A third property is that each leaf *Node** is unique. 
* Another example of Trees is file system.
* * ![](http://i64.tinypic.com/angg37.jpg)

### Node
* A node is fundamental part of a tree. it can have a name, which we call the **"Key"**. 
* A node may also have additional information. We call this additional information the **"Payload"**.
* While the **Payload** information is not central to many tree algorithms, it is often critical in applications that make use of trees. 
### Edge
* An edge is another fundamental part of a tree. 
* An edge connects two nodes to show that there is a relationship between them.
* Every node (except the root) is connected by exactly one incoming edge from another node.
* Each node may have several outgoing edges. 
### Root
* The rot of the tree is the only node in the tree that has no incoming edges. 

![](http://i67.tinypic.com/102o6kz.jpg)

### Path
* A path is an ordered list of nodes that are connected by edges.
* For example:
* * Mammal ----> Carnivora ----> Felidae ----> Fellis is a path.
### Children 
* The set of nodes **"c"** that have incoming edges from the same node to are said to be the children of that node. 
### Siblings
* Nodes in the tree that are children of the same parent are said to be siblings. 
### Sub Tree 
* A sub tree is a set of nodes and edges comprised of a parent and all the descendants of that parent. 
### Leaf Node
* A leaf node is a node that has no children. 
### Level
* The level of a node **"n"** is the number of edges on the path from the root node to n. 
### Height
* The height of a tree is a equal to the maximum level of any node in the tree. 
## Full definition of a Tree
We have described all the parts of a tree, now let's bring them together for a full formal definition!
* A tree consists of a set of nodes and a set of edges that connect pairs of nodes. A tree has the following properties:
* * Once node of the tree is designated as the root node.
* * Every node **n**, except the root node, is connected by an edge from exactly one other node **p**, where **p** is the parent of **n**.
* * A unique path traverses from the root to each node.
* * If each node in the tree has maximum of two children, we say that tree is a **binary tree**. 
## Recursive Definition of a Tree
* A tree is either empty or consists of a root and zero or more sub trees, each of which is also a tree.
* The root of each sub tree is connected to the root of the parent tree by an edge. 
![](http://i63.tinypic.com/2colls8.jpg)

## Tree Representation Implementation
Let's look at the implementation of Tree as a list of lists. This is the simplest way we can implement a tree in Python. **This is not the standard way of implement a tree**.
* In a list of lists tree, we will store the value of the root node as the first element of the list.
* The second element of the list will itself be a list that represents the left sub tree.
* The third element of the list will be another list that represents the right sub tree. 
![](http://i66.tinypic.com/24gufde.jpg)

```python
def BinaryTree(r):

    return [r,[],[]]

def inserLeft(root, newBranch):
    t = root.pop(1)

    if len(t) > 1:
        root.insert(1, [newBranch,t,[]])
    else:
        root.insert(1,[newBranch,[],[]])

    return root

def inserRight(root, newBranch):
    t = root.pop(2)

    if len(t) > 1:
        root.insert(2, [newBranch,[],t])
    else:
        root.insert(2,[newBranch,[],[]])

    return root

def getRootVal(root):
    return root[0]

def setRootVal(root, newVal):
    root[0] = newVal

def getLeftChild(root):
    return root[1]

def getRightChild(root):
    return root[2]




r = BinaryTree(3)

print(inserLeft(r,4))
print(inserLeft(r,6))
print(inserRight(r,7))
print(inserRight(r,8))

l = getLeftChild(r)
print(l)
setRootVal(r,9)
print(r)
```
### Result
```python
[3, [4, [], []], []]
[3, [6, [4, [], []], []], []]
[3, [6, [4, [], []], []], [7, [], []]]
[3, [6, [4, [], []], []], [8, [], [7, [], []]]]
[6, [4, [], []], []]
[9, [6, [4, [], []], []], [8, [], [7, [], []]]]
```
## Nodes and References Implementation 
* In this case we will define a class that has attributes for the root value, as well as the left and right subTrees. 
* Since this representation more closely follows that object-oriented programming paradigm, we will continue to use this representation. 
![](http://i67.tinypic.com/wqopxz.jpg)

```python
class BinaryTree(object):
    # One thing to remember that Left and Right of the Node will become the
    # reference to other instances in the binary tree.
    def __init__(self, rootObj):
        self.key = rootObj
        self.leftChild = None
        self.rightChild = None

    def insertLeft(self, newNode):
        if self.leftChild == None:
            self.leftChild = BinaryTree(newNode)
        else:
            t = BinaryTree(newNode)
            t.leftChild = self.leftChild
            self.leftChild = t

    def insertRight(self, newNode):
        if self.rightChild == None:
            self.rightChild = BinaryTree(newNode)
        else:
            t = BinaryTree(newNode)
            t.rightChild = self.rightChild
            self.rightChild = t

    def getRightChild(self):
        return self.rightChild
    def getLeftChild(self):
        return self.leftChild
    def setRootVal(self, obj):
        self.key = obj
    def getRootVal(self):
        return self.key


r = BinaryTree('a')
print(r.getRootVal())
print(r.getLeftChild())
r.insertLeft('b')
print(r.getLeftChild().getRootVal())
print(r.getRootVal())
```
## Tree Traversal
* There are three commonly used patterns to visit all the nodes in a tree.
* The difference between these patterns is the order in which each node is visited (a "**Traversal**").
* The three traversals we will look at are called:
* 1. **Preorder**
   In a preorder traversal, we visit the root node first, then recursively do a preorder traversal of the left subtree, followed by a recursive preorder traversal of the right sub tree. 
* 2. **Inorder**
In an inorder traversal, we recursively do an inorder traversal on the left subtree, visit the root node, and finally do a recursive inorder traversal of the right subtree. 
* 3. **Postorder**
In a postorder traversal, we recursively do a postorder traversal of the left subtree and the right subtree followed by a visit to the root node. 
### Preorder Traversal Implementation:
![](http://i64.tinypic.com/296cev8.jpg)
* Suppose that you wanted to read this book from front to back. 
* The preorder traversal gives you exactly that ordering. 
* Starting at the root of the tree (the Book node) we will follow the preorder traversal instructions. 
* We recursively call preorder on the left child, in this case **Chapter1**. 
* We again recursively call preorder on the left child to get to **Section 1.1**.
* **Since Section 1.1** has no children, we do not make any additional recursive calls.
* When we are finished with Section 1.1, we move up the tree to Chapter 1. 
* At this point we still need to visit the right subtree of Chapter 1, which is Section 1.2.
* As before we visit the left subtree, which brings us to Section 1.2.1, then we visit the node for Section 1.2.2. 
* With Section 1.2 finished, we return to Chapter 1. 
* Then we return to the Book node and follow the same procedure for Chapter 2.
**Base Check**
* Base case is simply to check if the tree exists. 
* If the tree parameter is None, then the function returns without taking any action.
```python
def preorder(tree):
    if tree:
        print(tree.getRootVal())
        preorder(tree.getLeftChild())
        preorder(tree.getRightChild)
```
**We can also implement preorder as a method of the BinaryTree class**
The internal method must check for the existence of the left and the right children before making the recursive call to preorder.
```python
def preorder(self):
    print(self.key)
    if self.leftChild:
        self.leftChild.preorder()
    if self.rightChild:
        self.rightChild.preorder()
```
### Preorder - Best implementation
* Implementing preorder as an external function is probably better in this case. 
* The reason is that you very rarely want to just traverse the tree.
* In most cases you are going to want to accomplish something else while using one of the basic traversal patterns. 
* We will write the rest of the traversals as external functions.
## Postorder Traversal Implementation:
The algorithm for the postorder traversal is nearly identical to preorder except that we move the call to print to the end of the function.
```python
def preorder(self):
    if tree != None:
        postorder(tree.getLeftChild())
        postorder(tree.getLeftChild())
        print(tree.getRootVal())
```
## Inorder Traversal Implementation:
* In the inorder traversal we visit the left subtree, followed by the root, and finally the right subtree.
* Notice that in all three of the traversal functions we are simply changing the position of the print statement with respect to the two recursive function calls.

```python
def preorder(self):
    if tree != None:
        postorder(tree.getLeftChild())
        print(tree.getRootVal())
        postorder(tree.getLeftChild())
```
