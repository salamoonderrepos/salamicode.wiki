Subroutines are much like methods or functions in other languages. Subroutines allow the user to define a specific part of the code that needs to be repeated at whim.  

## Declaring
General syntax goes as follows:  
```
sub <subroutineName> [parameters...]
{code to be ran}
return <valueToBeReturned>
```  

Notes:  
- Subroutines require a value to be returned at all times. If you don't need to return a value, then simply return `void`.
- Subroutines cannot contain other subroutines.
- Subroutines run independentally in their own environments. This means each subroutine has their own scope, and unless explicitly stated, all variables declared within the subroutine are forgotten upon leaving the subroutine. This also applies to labels, because jumping inside of a subroutine makes no sense.

## Calling
General syntax goes as follows:  
```
<subroutineName> ( [parameters...] )
```  

Notes:
- Subroutine parameters are seperated by whitespace.
- Subroutines are treated as expressions.

## Special Parameters  
Sometimes you need to pass in a parameter that in some cases might not even be passed in at all. These are called optional parameters can be defined by simply putting a `?` before a parameter name, like `?parameterTwo`. Consider the following example:
```lua
-- Example
sub multiplyNumbers num1 num2 ?num3
-- A question mark before a paremeter means, if it isn't passed in, it will automatically be void.
comp [ (type of num3) == void ] jump end
return num1 * num2 * num3
label noNum3
return num1 * num2

print multiplyNumbers (10 5)
-- 50
print multiplyNumbers (5 8 10)
-- 400

print multiplyNumbers (3)
-- Error: Expected 2 parameters but got 1 instead.
```
