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

You can add floating point numbers to integers for a floating point number back.
```
set a to 10.5+5
—- 15.5
set b to 1.0+5
—- 6.0
```

## Strings
``set name to “John Johnson”``

``set carModel to “2009 Honda Civic”``

Strings can be concatenated using the ``+`` operant.  
You can pop part of a string using the ``-`` operant.

``set fullName to “John” + “Johnson”``  
``set firstName to “John Johnson” - “Johnson”``

Popping a string only pops the first instance in the string. If no instance is found then the string will remain unchanged.

```
set greeting to “Welcome! Welcome from my mom too!” - “Welcome”
print (greeting)
```  
**Result:** ``”! Welcome from my mom too!”``

```
set sentence to “The quick brown fox jumps over the lazy dog.” - “cat”
print (sentence)
```  
**Result:** ``”The quick brown fox jumps over the lazy dog.”``