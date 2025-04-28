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
- Subroutines run interdependently in their own environments. This means each subroutine has their own scope, and unless explicitly stated, all variables declared within the subroutine are forgotten upon leaving the subroutine. This also applies to labels, because jumping inside of a subroutine makes no sense.

## Calling
General syntax goes as follows:  
```
<subroutineName> ( [parameters...] )
```  

Notes:
- Subroutine parameters are separated by whitespace.
- Subroutines are treated as expressions.

(Special Parameters: Scrapped)
