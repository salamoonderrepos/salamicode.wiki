SalamiCode is a dynamically typed language with a limited set of data types.

## Integers
``set x to 3``  
``set foo to 2831``

Integers can be added to other integers with typical order of operations.  
``set b to 31+28*3``

## Floating Point Numbers
``set x to 19.5``

``set foo to 293.139238194``

Floating point numbers can be added to other floating point numbers.
``set b to 32.3+183.34``

Type promotion is available for adding floating point numbers to regular integers.
```
set a to 10.5+5
—- 15.5
set b to 1.2+5
—- 6.2
```

## Strings
``set name to 'John Johnson'``  
Notice how strings are wrapped using `'`.  
``set carModel to '2009 Honda Civic'``  

Strings can be concatenated using the ``+`` operant.  
You can pop part of a string using the ``-`` operant.

``set fullName to 'John' + 'Johnson'``  
``set firstName to 'John Johnson' - 'Johnson'``

Popping a string only pops the first instance in the string. If no instance is found then the string will remain unchanged.
You can also use the `-*` operator to pop all instances in a string.

```
set greeting to 'Welcome! Welcome from my mom too!' - 'Welcome'
print (greeting)
```  
**Result:** ``'! Welcome from my mom too!'``

```
set sentence to 'the quick brown fox jumps over the lazy dog.' -* 'the'
print (sentence)
```  
**Result:** ``' quick brown fox jumps over  lazy dog.'``

## Booleans  

Booleans are simply represented by `true` and `false`. 