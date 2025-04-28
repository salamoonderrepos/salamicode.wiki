Variables are ways to store data and access them later in the code.

## Declaring
Declaration syntax is as follows:  
`set <variableName> to <variableValue>`

Variables are dynamically typed so you don’t have to worry about matching values to data type keywords. Type a number and the parser will know you probably wanted an integer type variable.

## Type Promotion
When declaring variables or performing operations on variables, remember to keep in mind what each variable's data type is. SalamiCode tries as hard as possible to prevent type mismatches within operations; thus, type promotion will often appear in your code.  

For Example:  
```
set appleNumber to 32
set fruitID to 'apple' + appleNumber
```  
`appleNumber` is promoted to a string type to prevent an error with mismatching types. `appleNumber`, the variable itself, remains unchanged and continues to be an integer.

## Constantiation
Sometimes you need to declare a variable that doesn't change. Like a constant. You can define constants like this:  
`set NAME to 'John Doe' finally`  
Use the `finally` keyword to tell SalamiCode that you want `NAME` to be a final, or a constant variable.  

The identifier doesn't have to be all capitals, but it helps readability.

## Declaring specifically for the global scope
Sometimes you need to declare variables that need to be defined in the global scope. Use the keyword `globally` for this. For example:
```
sub initializeVariables
set speed to 30 globally
set size to {1920 1080} finally globally
return void
```  
This subroutine declares two variables, `speed` and `size`.  

`speed` is a number that, because it's being defined in the global scope, can be referenced from outside the subroutine.  
`size` is an array that cannot be edited or reassigned, which also can be referenced from outside the subroutines local scope.

Sometimes you might also need a subroutine to reference a value defined outside of its scope. You would use `globally` for this to.

```
set speed to 30

sub changeSpeed(n)

set speed to n globally

return void
subend

changeSpeed(50)
print speed
```
In this case the program will output `50` because the speed variable was referenced globally in the `changeSpeed` subroutine.