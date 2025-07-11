# Subroutines
Subroutines are much like methods or functions in other languages. Subroutines allow the user to define a specific part of the code that needs to be repeated at whim.  

## Declaring
General syntax goes as follows:  
```
sub <subroutineName> ( [parameters...] )
{code to be ran}
return <valueToBeReturned>
subend
```  

Notes:  
- Subroutines require a value to be returned at all times. If you don't need to return a value, then simply return `void`.
- Subroutines cannot contain other subroutines.
- Subroutines run internally in their own environments. This means each subroutine has their own scope, and unless explicitly stated, all variables declared within the subroutine are forgotten upon leaving the subroutine. This also applies to labels, because jumping inside of a subroutine makes no sense.

## Calling
General syntax goes as follows:  
```
<subroutineName> ( [parameters...] )
```  

Notes:
- Subroutine parameters are separated by whitespace.
- Subroutines are treated as expressions.


# Methods  
Methods are callable objects that are typically predefined in the SalamiCode language. Methods cannot be overwritten by a subroutine.
For example, `get()`, which gets user input from the CLI.

## Declaring
Methods cannot be defined in SalamiCode files or packages.

## Calling
Methods can be called using the same syntax as subroutines:    
`<methodName> ( [parameters...] )` 

Subroutines cannot override methods, therefore defining a subroutine with the same name as a method will make it uncallable.  
```
print pow(10 3)
print pow(3 5)

sub pow(x y)
print "POW!"
return void
subend

print pow(4 3)
-- Out: 64
```  
Calling the `pow` method will reference the method and NOT the subroutine.