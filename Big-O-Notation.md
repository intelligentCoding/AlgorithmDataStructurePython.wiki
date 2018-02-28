Big-O-Notation describes how quickly runtime of a program will grow relative to the input as the input gets arbitrarily large.

Let's examine two functions that do the same thing. It takes an input of 'n' numbers and add all numbers from zero to the 'n'. 
```python
def sum1(n):

#    Take an input of n and return the sum of the numbers from 0 to n

    final_sum = 0
    for x in xrange(n+1): 
        final_sum += x
    
    return final_sum
```
```python
def sum2(n):

#    Take an input of n and return the sum of the numbers from 0 to n

    return (n*(n+1))/2
```

# Big O Examples
### O(1) Constant:
```python
def func_constant(value):
    print(value[0])
list1 = [1,2,3,4,5,6]
func_constant(list1)
#out put will always be 1
```
Here you will observe that no matter how big **list1** is the function **funct_constant **is always going to print the first element of the list. That is why this function is O(1) Constant. 

# O(n) Linear:
```python
def func_lin(list1):
    for val in list1:
        print(val)

func_lin(list1)
```
In this function every single value of **list1 **will be printed. So the number of operations (print statment) depends on the value of **list1**. If **list1** has 100 values it will print 100 times, other means if the list has '**n**' value it will be printed for '**n**' times. that is why it is a ** O(n)** linear function. 
> Let's assume that the addition of these numbers is the most expensive operation in this algorithm. It stands to reason that to add these two numbers together we have to add together 6 digits (and possibly carry a 7th). If we add two 100 digit numbers together we have to do 100 additions. If we add two 10,000 digit numbers we have to do 10,000 additions.

> See the pattern? The complexity (being the number of operations) is directly proportional to the number of digits n in the larger number. We call this O(n) or linear complexity.

> Subtraction is similar (except you may need to borrow instead of carry).

[source](https://stackoverflow.com/questions/487258/what-is-a-plain-english-explanation-of-big-o-notation/487278#487278)
# O(n^2) Quadratic:
```python
def func_quad(lst):
    for item_1 in lst:
        for item_2 in lst:
            print(item_1, item_2)
list2 = [1,2,3]
func_quad(list2)
```
As we see in the function that a loop is called 2 times. For for each list item the loop is called twice. So this function will have n^2 times the operations, hence it is O(n^2) function. 

> Multiplication is different. You line the numbers up, take the first digit in the bottom number and multiply it in turn against each digit in the top number and so on through each digit. So to multiply our two 6 digit numbers we must do 36 multiplications. We may need to do as many as 10 or 11 column adds to get the end result too.

> If we have two 100-digit numbers we need to do 10,000 multiplications and 200 adds. For two one million digit numbers we need to do one trillion (1012) multiplications and two million adds.

> As the algorithm scales with n-squared, this is O(n2) or quadratic complexity. 

[source](https://stackoverflow.com/questions/487258/what-is-a-plain-english-explanation-of-big-o-notation/487278#487278)
