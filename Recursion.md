* There are two main instances of recursion.
* The first is when recursion is used as a technique in which a function makes one or more calls to itself. 
* The second is when a data structure uses smaller instances of the exact same type of data structure when it represents itself. 
### Why use Recursion?
* Recursion provides a powerful alternative for performing repetitions of tasks in which a loop is not ideal.
* Most modern programming languages support recursion.
* Recursion serves as a great tool for building particular data structures. 
### Example
Let's try to understand recursion through an example exercise of creating the factorial function. The factorial function is denoted with an exclamation point and is defined as the product of the integers from 1 to n. 
* **n!=n*(n-1)*(n-2)...3*2*1
* if n = 0, then n! = 1
* 4! = 4 * 3 * 2 * 1 = 24
How can we state this in a recursive manner? This is where the concept of **Base Case** comes in. 
4! = 4*( 3 * 2 * 1) = 24
We can also say that 
4! = 4* 3! = 24 or n! = n*(n-1)!
* **NOTE** if n = 0, then n! = 1.
* * This means the **Base Case** occurs once n = 0.
* **Important**
* * Whenever we are trying to develop a recursive solution it is very important to think of the **Base Case**, as your solution will need to return the **Base Case** once all the recursive cases have been worked through. 
```python
def fact(n):
    # Base Case
    if n == 0:
        return 1

    else:
        return n * fact(n-1)

print(fact(5))
```
* **Let's see what is happening here**


![](http://i66.tinypic.com/4szfyu.jpg)

### Recursion Problems.

**Write a recursive function which takes an integer and computes the cumulative sum of 0 to that integer**

**For example, if n=4 , return 4+3+2+1+0, which is 10.**

This problem is very similar to the factorial problem presented during the introduction to recursion. Remember, always think of what the base case will look like. In this case, we have a base case of n =0 (Note, you could have also designed the cut off to be 1).

In this case, we have: n + (n-1) + (n-2) + .... + 0

**Solution**

```python
def rec_sum(n):
    
    # Base Case
    if n == 0:
        return 0
    
    # Recursion
    else:
        return n + rec_sum(n-1)
```
**Given an integer, create a function which returns the sum of all the individual digits in that integer. For example: if n = 4321, return 4+3+2+1**
```python
def sum_func(n):
    # Base case
    if len(str(n)) == 1:
        return n
    
    # Recursion
    else:
        return n%10 + sum_func(n/10)
```

**Create a function called word_split() which takes in a string phrase and a set list_of_words. The function will then determine if it is possible to split the string in a way in which words can be made from the list of words. You can assume the phrase will only contain words found in the dictionary if it is completely splittable.**

For example:

input   = word_split('themanran',['the','ran','man'])
output  = ['the', 'man', 'ran']
input   =  word_split('ilovedogsJohn',['i','am','a','dogs','lover','love','John'])
output  = ['i', 'love', 'dogs', 'John']
```python
def word_split(phrase,list_of_words, output = None):
    if output is None:
        output = []
    
    for word in list_of_words:
        if phrase.startswith(word):
            output.append(word)
            word_split(phrase[len(word):], list_of_words, output)
    return output
```