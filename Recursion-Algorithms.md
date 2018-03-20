**Reverse a String**
This interview question requires you to reverse a string using recursion. Make sure to think of the base case here.

**Again, make sure you use recursion to accomplish this. Do not slice (e.g. string[::-1]) or use iteration, there must be a recursive call for the function.**

```python
def reverse(s):
    #base case
    if len(s) <= 1:
        return s


    return reverse(s[1:]) + s[0]



print(reverse('abcdef'))
```
