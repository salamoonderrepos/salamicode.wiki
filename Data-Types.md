SalamiCode is a dynamically typed language with a limited set of data types.

## Integers
Integers are numerical literals.  
``set x to 3``  
``set foo to 2831``

Integers can be added to other integers with typical order of operations.  
``set b to 31+28*3``

## Floating Point Numbers
Floating point numbers are numerical literals with extra data for decimal storage.  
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
Strings are text literals which hold, well, text.  
``set name to 'John Johnson'``  
Notice how strings are wrapped using `'`.  
``set carModel to '2009 Honda Civic'``  

Strings can be concatenated using the ``+`` operant.  
You can pop a substring out of a string using the ``-`` operant.

``set fullName to 'John' + 'Johnson'``  
``set firstName to 'John Johnson' - 'Johnson'``

Popping a string only pops the first instance of the substring in the string. If no instance is found then the original string will return unchanged.
You can also use the `-*` operator to pop all instances of a substring in a string.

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

## Groupings
Groupings are your typical parenthesis which are used to evaluate expressions.  
`(3+2)`  
`(4*(23/2))`  
`etc...`  

## Booleans  
Booleans are binary values represented with `true` or `false`.

### Comparatives
Comparatives are logical evaluations wrapped in square brackets. They follow a left-to-right order of operation.  

`set isOrange to [apple==orange]`  
All comparatives are first evaluated to a `true` or `false` value. If either isn't immediately determined, an error will be thrown.

`set isBanana to [ [fruitIndex > 5] & fruit == banana]`  
From left to right, first `fruitIndex` gets compared to five, then `fruit` gets compared to `banana`, before both of those are compared using the `&` operator.  

Notes:
- Comparatives **cannot** be used to resolve expressions.
- Comparatives **must** have either a `true` or `false` result.
- Comparatives can be used with normal parenthesis groupings, but parenthesis groupings can't be used with comparatives.

**YES:**  
`set x to [ y >= (x-2) ]`

**NO:**  
`set x to ( y * [x>44] )`

## Arrays
Arrays can be defined using curly brackets (`{}`).

`set fruits to {'banana' 'apple' 'orange' 'kiwi'}`

You can index an array using the `of` keyword.  
`set apple to 2 of fruits`  
Important Note: Indexes start at 1, not 0.  

You can also use special functions to get data about arrays.
`length of fruits` -> `4`  

A simple program for looping over every fruit could look like this:  
```
set fruits to {'banana' 'apple' 'orange' 'kiwi'}
set index to 1
label loopStart
print (index of fruits)
-- in reality you could do whatever you wanted with the fruit. Printing is more fun though :)
index++
comp [(length of fruits)>index] jump loopStart
```
1. First `fruits` is declared to be an array with 4 elements.
2. Declare `index` to be 1, because 1 is the first index of an array.
3. We set a label called `loopStart`, which we can jump back too if we want
4. Output the index of the fruits. (Ex. `2 of fruits` would output `apple`.)
5. Increment `index` by 1.
6. Compare the length of the `fruits` array to the `index` variable. If it is still within the range, then we go back to the loop start and do it again.