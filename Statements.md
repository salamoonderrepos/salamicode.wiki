Statements are hard-coded keywords that serve a specific purpose. Statements cannot be user-coded with packages.

# Statements

## Jump (`jump`)
The jump statement is the most important part of SalamiCode. It moves the program counter to a label defined somewhere else in the program. So it essentially *jumps* (hence the name "jump") to that location in the code. This is essential to make loops.

### Label (`label`)
The label statement is made specifically for the jump statement. It marks that part of the code with a keyword which can be jumped too.   

```
jump test
print "this line of code will be skipped"
label test
```
The code skips that print statement because it jumped to the `test` label essentially skipping everything in-between.

## Compare (`comp`)
A compare statements executes a statement upon a comparative evaluating to true. This is extremely useful with the `jump` statement.
```
set x to void
set doCalc to false

-- jump to the end if we are told not to do the calculation
comp [!doCalc] jump end
set x to pow(3 2 3)
label end
```  
See comparatives in the Data Types page.

## Print (`print`)
## Port

# Keywords
## Of (`of`)
## From (`from`)