Statements are hard-coded keywords that serve a specific purpose. Statements cannot be user-coded with packages.

# Statements

## (`set`)
Sets or declares a variable to a value. Variables can be defined globally or statically using their respective Keywords `globally` and `statically` put after the variable's value.
```
set MESSAGE to 'Hello, world!' finally
set accuracy to 10

print accuracy
-- Out: 10
```
### (`to`)
Separates the variable name and the variable value.

## (`jump`)
The jump statement is the most important part of SalamiCode. It moves the program counter to a label defined somewhere else in the program. So it essentially *jumps* (hence the name "jump") to that location in the code. This is essential to make loops.

### (`label`)
The label statement is made specifically for the jump statement. It marks that part of the code with a keyword which can be jumped too.   

```
jump test
print "this line of code will be skipped"
label test
```
The code skips that print statement because it jumped to the `test` label essentially skipping everything in-between.

## (`comp`)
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

## (`print`)
Prints data to the console.
```
print "Hello, world!"
```
## (`port`)
Imports packages into the runtime.
```
port Math
```

## (`inst`)
Creates a new instance of a given value or class.
```
class fruit(name color)
    sub debug()
        print 'Name: ' + name +', Color: '+color
        return void
    subend
classend

set apple to inst fruit('apple' 'red')
```

## (`sub`)
Defines a subroutine.
```
sub add(x y)
return x + y
subend
```
Subroutines must return a value and end with the `subend` keyword.

### (`subend`)
The ending indicator for a subroutine.

## (`class`)
Defines a class
```
class Fruit(name color)
    sub debug()
        print "Name: " + name
        print "Color: " + color
    subend
classend
```
Classes do not have to return a value because they aren't callable functions. All code not defined in a specific subroutine but still inside of a class is constructor code and will be called upon instantiation.

### (`classend`)
Class end indicator.

# Modifiers
## (`of`)
Used to index arrays.
```
set arr to {'apple' 'banana' 'orange}
print 1 of arr
-- Out: apple
```
## (`from`)
Used to index packages and classes.
```
port Math
print Cube(10 13 14) from Math
debug() from myclass
```

## (`with`)
Used to implement inheritance with classes. Read the [[Classes]] page for more information.