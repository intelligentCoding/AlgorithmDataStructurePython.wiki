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
### String Permutation
Problem Statement
**Given a string, write a function that uses recursion to output a list of all the possible permutations of that string.**

**For example, given s='abc' the function should return ['abc', 'acb', 'bac', 'bca', 'cab', 'cba']**

**Note: If a character is repeated, treat each occurence as distinct, for example an input of 'xxx' would return a list with 6 "versions" of 'xxx'**
```python
def permute(s):
    out = []

    # Base Case
    if len(s) == 1:
        out = [s]

    else:
        # For every letter in string
        for i, let in enumerate(s):

            # For every permutation resulting from Step 2 and 3 described above

            for perm in permute(s[:i] + s[i+1:]):
               
                # Add it to output
                out += [let + perm]

    return out

print(permute('abc'))
```