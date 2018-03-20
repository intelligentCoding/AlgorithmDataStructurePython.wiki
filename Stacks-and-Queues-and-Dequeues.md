## Stack
* A stack is an ordered collection of items where the addition of new items and the removal of existing items always takes place at the same end. 
* This end is commonly referred to as the **"top"**. 
* The end opposite of the top is knows as the **"Base"**
* The base of the stack is significant since items stored in the stack that are closer to the base represent those that have been in the stack the longest.
* The most recently added item is the one that is in position to be removed first. 
* This ordering principle is sometimes called **LIFO**, **Last-in First-out**
* It provides an ordering based on length of time in the collection. 
* Newer items are near the top, while older items are near the base. 
![](http://i63.tinypic.com/2vt2onr.png)

* Note how the first items "pushed" to the stack begin at the base, and as items are "popped" out. 
* Stacks are fundamentally important, as they can be used to reverse the order of items. 
* The order of insertion is the reverse of the order of removal. 
![](http://i65.tinypic.com/9px2qs.png)

* Considering this reversal property, you can perhaps think of example of stack that occur as you use your computer. 
* * For example, every web browser has a Back button. 
* * As you navigate from web page to web page, those pages are placed on a stack (actually it is the URLs that are going on the stack)
* * The current page that you are viewing is on the top and the first page you looked at is at the base. 
* * If you click on the back button, you begin to move in reverse order through the pages. 
## Implementation of Stacks
```python
class Stack(object):
    def __init__(self):
        self.items = []
    # isEmpty() tests to see whether the stack is empty.
    # It needs no parameters and returns a boolean value.
    def isEmpty(self):
        return self.items == []
    # push(item) adds a new item to the top of the stack.
    #  It needs the item and returns nothing.
    def push(self, item):
        self.items.append(item)
    # pop() removes the top item from the stack.
    # It needs no parameters and returns the item. The stack is modified.
    def pop(self):
        return self.items.pop()
    # peek() returns the top item from the stack but does not remove it.
    # It needs no parameters. The stack is not modified.
    def peek(self):
        return self.items[len(self.items) -1]
    # size() returns the number of items on the stack.
    # It needs no parameters and returns an integer.
    def size(self):
        return len(self.items)




s = Stack()
print (s.isEmpty())

s.push(1)

print(s.peek())

s.push('two')

print(s.peek())

s.push(True)

print(s.size())

print (s.isEmpty())

print(s.pop())
print(s.pop())
print(s.pop())
print (s.isEmpty())

```

## Queue
* A **Queue** is an ordered collection of items where the addition of new items happens at one end, called the **"rear"**, and the removal of existing items occurs at the other end, commonly called the **"front"**. 
* As an element enters the queue it starts at the rear and makes it's way toward the front, waiting until that time when it is the next element to be removed. 
* The most recently added item in the queue must wait at the end of the collection . 
* The item that has been in the collection the longest is at the front.
* This ordering principle is sometimes called **"FIFO", first-in First-out **.
* It is also known as **"first-come first-served"**. 
* The simplest example of a queue is the typical line that we all participate in from time to time. 
* We wait in a line for a movie, we wait in the check-out line at a grocery store, and we wait in the cafeteria line. 
* The first person in that line is also the first person to get serviced/helped.
![](http://i66.tinypic.com/zwfeqs.png)

##Implementations of Queue
```python
class Queue (object):
    def __init__(self):
        self.items = []


# Queue() creates a new queue that is empty.
# It needs no parameters and returns an empty queue.
# enqueue(item) adds a new item to the rear of the queue.
# It needs the item and returns nothing.
    def enqueue(self, item):
        self.items.insert(0, item)
# dequeue() removes the front item from the queue.
# It needs no parameters and returns the item. The queue is modified.
    def dequeue (self):
        return self.items.pop()
# isEmpty() tests to see whether the queue is empty.
#  It needs no parameters and returns a boolean value.
    def isEmpty(self):
        return self.items == []

# size() returns the number of items in the queue.
# It needs no parameters and returns an integer.
    def size(self):
        return len(self.items)


q = Queue()

q.size()

q.isEmpty()

q.enqueue(1)

q.enqueue(2)
# what item will come out...
print(q.dequeue())
# it will be one. 
```


## Deque
* A Deque, also knows as a double-ended queue, is an ordered collection of items similar to the queue.
* It has two ends, a front and a rear, and the items remain positioned in the collection.
* What makes a deque different is the unrestrictive nature of adding and removing items. 
* New items can be added at either the front or the rear. 
* Likewise, existing items can be removed from either end.
* In a sense, this hybrid linear structure provides all the capabilities of stacks and queues in a single data structure. 
* It is important to note that even tough the deque can assume many of the characteristics of stacks and queues. 
* * **Important**: It is important to note that even though the deque can assume many of the characteristics of stacks and queues, it does not require the LIFO and FIFO ordering that are enforced by those data structures. It is up to you to make consistent use of the addition and removal operations. 
![](http://i65.tinypic.com/8xsbb5.png)

## Implementations of Dequeue
```python
class Deque(object):

    def __init__(self):
        self.items = []


# Deque() creates a new deque that is empty.
# It needs no parameters and returns an empty deque.

# addFront(item) adds a new item to the front of the deque.
# It needs the item and returns nothing.
    def addFront(self, item):
        self.items.append(item)
# addRear(item) adds a new item to the rear of the deque.
#  It needs the item and returns nothing.
    def addRear(self, item):
        self.items.insert(0, item)

# removeFront() removes the front item from the deque.
# It needs no parameters and returns the item. The deque is modified.
    def removeFront(self):
        return self.items.pop()
# removeRear() removes the rear item from the deque.
#  It needs no parameters and returns the item. The deque is modified.
    def removeRear(self):
        # It will remove at zero index
        return self.items.pop(0)

# isEmpty() tests to see whether the deque is empty.
# It needs no parameters and returns a boolean value.
    def isEmpty(self):
        return self.items == []
# size() returns the number of items in the deque.
# It needs no parameters and returns an integer.

    def size(self):
        return len(self.items)



d=Deque()
d.addFront('hello')
d.addRear('Hello world')
print(d.size())

# now lets remove items.

print(d.removeFront() + ' ' + d.removeRear())
print(d.size())

```

## Algorithms problems concerning Stacks, Queues and Deques. 
### Implement a Queue - Using Two Stacks 
Implement a Queue - Using Two Stacks
Given the Stack class below, implement a Queue class using two stacks! Note, this is a "classic" interview problem. Use a Python list data structure as your Stack.

```python
# Implement a Queue - Using Two Stacks - SOLUTION
# Given the Stack class below, implement a Queue class using two stacks!
# Note, this is a "classic" interview problem. Use a Python list data structure as
# your Stack.

class Queue2Stacks(object):
    def __init__(self):
        self.instack = []
        self.outstack = []

    def enqueue(self, element):
        self.instack.append(element)

    # Because for queue we have FIFO, first-in-first-out we need to reverse
    # the instack for pop() function.

    def dequeue(self):
        if not self.outstack:
            while self.instack:
                self.outstack.append(self.instack.pop())
        return self.outstack.pop()


q = Queue2Stacks()

for i in range(5):
    q.enqueue(i)

for i in range(5):
    print(q.dequeue())
```


## Balanced Parentheses Check
**Problem Statement**
Given a string of opening and closing parentheses, check whether it’s balanced. We have 3 types of parentheses: round brackets: (), square brackets: [], and curly brackets: {}. Assume that the string doesn’t contain any other character than these, no spaces words or numbers. As a reminder, balanced parentheses require every opening parenthesis to be closed in the reverse order opened. For example ‘([])’ is balanced but ‘([)]’ is not.

You can assume the input string has no spaces.

```python
# Problem Statement
# Given a string of opening and closing parentheses, check whether it’s balanced.
#  We have 3 types of parentheses: round brackets: (), square brackets: [], and
# curly brackets: {}. Assume that the string doesn’t contain any other character
#  than these, no spaces words or numbers. As a reminder, balanced parentheses
# require every opening parenthesis to be closed in the reverse order opened.
# For example ‘([])’ is balanced but ‘([)]’ is not.
#
# You can assume the input string has no spaces.

def BalanceParenCheck(s):
    # Let's do the edge case check if the numbers of chars are even numbers
    # If it is not we know that it is not balance Parentheses.

    if len(s)%2 != 0:
        return False

    # We will make a set of opening parenthesis
    opening = set('([{')
    # We will make a set of tulips of what our parenthesis should look like.
    matches = set( [ ('(',')'), ('[',']'), ('{','}') ] )

    # We will use Stack data structures to solve our problem.
    # list in python work as stacks we are not implementing stack here and just using lists
    stack = []

    for parenth in s:
        # We find out if the characters is one of opening parenthesis.
        if parenth in opening:
            stack.append(parenth)
        # If it is the opening parenthesis it will be added to the stack.
        # Other wise we will see if stack is empty, cause if it is empty then
        # it means that there is no opening parenthesis.
        else:
            if len(stack) == 0:
                return False

            # Now we will see the last appended Opening parenthesis and compare it with
            # the current parenthesis and see if it matches.
            last_open = stack.pop()
            # Now let's compare it will the current parenthesis and see if it makes a set
            # in matches.
            if (last_open, parenth) not in matches:
                return False
    return len(stack) == 0
```