## Low Level Arrays
* Memory of computer stored in bits.
* Typical unit is byte, which is 8 bits.
* Computer typically use memory address.
* Each byte associated with unique address
* * Byte #2144 verses Byte #2145
* Computer hardware is designed, in theory, so that any byte of the main memory can be efficiently accessed. 
* Computer's main memory performs as **Random Access Memory (RAM)**
* Just as easy to retrieve byte #865231685 as it is to retrieve byte #203
* Individual byte of memory can be stored or retrieved in O(1) time. 
* Programming language keeps track of the association between an identifier and the memory address. 
* May want a video game to keep track of the top ten scores for that game.
* Prefer to use a single name for the group.
* Use index numbers to refer to high scores in that group. 
* A group of related variables can be stored one after another in a contiguous portion of the computer's memory. 
* We will denote such a representation as an **array.**
* A text string is stored as an ordered sequence of individual characters. 
* Python internally represents each Unicode character with 16 bits (i.e., 2 bytes).
* * So for example a six-character string, such as 'sample' would be stored in 12 consecutive bytes of memory. 

![](http://i68.tinypic.com/2reh46q.png)
### Example
Here is an array of six **characters**. Each location within an array as a cell and an integer **Index** describes it's location.

![](http://i63.tinypic.com/35avjuc.png)
### Something to be remembered
Each cell of an array uses the same number of bytes and it can be accessed in constant time. To compute the appropriate address you use the following formula:
**start + (cellsize)(index)**
## Referential Arrays
* A single list instance may include multiple references to the same object as elements of the list.
* Single object can be an element of two or more lists.
* When computing the slice of a list, the result is a new list instance. 
* New list has references to the same elements that are in a original list. 
### Example:
Imagine 100 students names with ID Numbers and each cell of the array needs to have the same number of bytes. **How can we avoid having to have a series of names?** 

**Solution:** We can use an array of object References. 
![](http://i67.tinypic.com/33dihrb.png)

## Dynamic Arrays
For dynamic arrays we do not need to specify the size of it beforehand. You can keep constantly adding to it. Run this python code and keep increasing the size of **'n'** in for loop. 
```python
import sys

# set the value of N
n = 10

data = []

for i in range(50):
    # Here we are gonna find out the number of elements in the list
    a = len(data)
    #This ill tell us the size in bytes
    b = sys.getsizeof(data)

    print ('Length :' + str(a) +  'Size in bytes :' + str(b))

    #Now we will increase length by one
    data.append(n)
```
**Here are the results**
![](http://i65.tinypic.com/2irvf9d.png)


What python does it allocates more memory to items in array then needed to accommodate coming elements. 

## Implementation of Dynamic Array
* The key is to provide means to grow the array **A** that stores the elements of a list.
* We can't actually grow the array, it's capacity is fixed. 
* If an element is appended o a list at a time when the underlying array is full, we will need to perform the following **Steps:**
* 1. Allocate a new array **B** with larger capacity.
* 2. Set B[i] = A[i], for i=0, ..., n-1, where n denotes current numbers of items. 
* 3. Set A = B, that is, we henceforth use B as the array supporting the list. 
* 4. Insert the new element in the new array.
* So basically we are creating a new array **B**, storing elements of **A** in **B** and then reassigning reference **A** to the new array. 
![](http://i63.tinypic.com/ibxj04.png)

What is not shown in this picture is the garbage collection of the old array and insertion of new elements. 

## Code example
```python
import ctypes

class DynamicArray(object):
    '''
    DYNAMIC ARRAY CLASS (Similar to Python List)
    '''
    
    def __init__(self):
        self.n = 0 # Count actual elements (Default is 0)
        self.capacity = 1 # Default Capacity
        self.A = self.make_array(self.capacity)
        
    def __len__(self):
        """
        Return number of elements sorted in array
        """
        return self.n
    
    def __getitem__(self,k):
        """
        Return element at index k
        """
        if not 0 <= k <self.n:
            return IndexError('K is out of bounds!') # Check it k index is in bounds of array
        
        return self.A[k] #Retrieve from array at index k
        
    def append(self, ele):
        """
        Add element to end of the array
        """
        if self.n == self.capacity:
            self._resize(2*self.capacity) #Double capacity if not enough room
        
        self.A[self.n] = ele #Set self.n index to element
        self.n += 1
        
    def _resize(self,new_cap):
        """
        Resize internal array to capacity new_cap
        """
        
        B = self.make_array(new_cap) # New bigger array
        
        for k in range(self.n): # Reference all existing values
            B[k] = self.A[k]
            
        self.A = B # Call A the new bigger array
        self.capacity = new_cap # Reset the capacity
        
    def make_array(self,new_cap):
        """
        Returns a new array with new_cap capacity
        """
        return (new_cap * ctypes.py_object)()
```
## Amortized Analysis
The strategy of replacing an array with a new, larger array might at first seem slow. The single append operation may require O(n) time to perform. Our new array allow us to add **n** new elements before the array must be replaced. Using an algorithmic design patter called **Amortization**, we can show that performing a sequence of such append operations on a dynamic array is actually quite efficient. 
![](http://i65.tinypic.com/mohp2.png)
* 1. Allocate memory for a larger array size, typical twice the old array.
* 2. Copy the contents of old array to new array.
* 3. Free the old array. 
![](http://i65.tinypic.com/2rcny8g.png)