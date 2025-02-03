Statements are hard-coded keywords that serve a specific purpose. Statements cannot be user-coded with packages.

# Full list of keywords
| Keyword |      Use       |
| ------- | -------------- |
| `set`   | Variable declaration indicator |
| `label`   | Label declaration indicator |
| `class` | Class declaration indicator |
| `sub` | Subroutine declaration indicator |
| `subend` | Subroutine end indicator |
| `classend` | Class end indicator |
| `return` | Return statement |
| `port`   | Package import |
| `inst`   | Class instantiator |
| `to`   | Variable readability indicator |
| `from`   | Package indexer |
| `of`   | Array indexer |
| `with`   | Class inheritance |
| `comp`   | Conditional statement |
| `jump` | Program counter jump |
| `print` | Console output |
| `statically` | Variable declaration modifier |
| `finally` | Variable declaration modifier |
| `globally` | Declaration modifier

| Operators |  Use |
| ----- | -----|
| Conditional Operations | ------ |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `==` | Equal to |
| `&&` | And |
| `\|\|` | Or |
| Numerical Operations | ------ |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `-*` | Complete string subtraction |
| Lexical Operations | ------ |
| `()` | Expression Groupings |
| `[]` | Conditional Groupings |
| `{}` | Array Groupings |
| `;` | Statement end indicator |

| Data Type | Description |
| ---- | ---- |
| StringValue | Text or a collection of characters |
| NumberValue | Numerical literals |
| FloatValue | Floating point literals |
| BooleanValue | True or false value |
| VoidValue | Empty value |
| MethodValue | Value containing data about a method |
| SubroutineValue | Value containing data about a subroutine |
| ProgramCounter | Background value used for counting the program steps |
| Environment | Stores scope information |
| Value | Placeholder parent class |
 




# Statements

## Set (`set`)
Sets or declares a variable to a value. Variables can be defined globally or statically using their respective Keywords `globally` and `statically` put after the variable's value.
```
set MESSAGE to 'Hello, world!' finally
set accuracy to 10

print accuracy
-- Out: 10
```
### To (`to`)
Separates the variable name and the variable value.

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
Prints data to the console.
```
print "Hello, world!"
```
## Import (`port`)
Imports packages into the runtime.
```
port Math
```

## Instance (`inst`)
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

# Keywords
## Of (`of`)
Used to index arrays.
```
set arr to {'apple' 'banana' 'orange}
print 1 of arr
-- Out: apple
```
## From (`from`)
Used to index packages.
```
port Math
print Cube(10 13 14) from Math
```