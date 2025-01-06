Variables are ways to store data and access them later in the code.

## Declaration
Declaration of variables always follows this rule:  
`set <ID> to <VALUE>`

Variables are dynamically typed so you don’t have to worry about matching values to data type keywords. Type a number and the parser will know you probably wanted an integer type variable.

## Type Promotion
When declaring variables or performing operations on variables, remember to keep in mind what each variable's data type is. SalamiCode tries as hard as possible to prevent type mismatches within operations; thus, type promotion will often appear in your code.  

For Example:  
```
set appleNumber to 32
set fruitID to 'apple' + appleNumber
```  
`appleNumber` is promoted to a string type to prevent an error with mismatching types. `appleNumber`, the variable itself, remains unchanged and continues to be an integer.