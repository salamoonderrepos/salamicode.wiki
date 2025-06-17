# Packages   
Packages are environments which can be imported using the `port` keyword. Package creation is not currently supported, but is planned in the future.  

## Package Structure
Packages have a strict structure you must follow for the SalamiCode Packager to recognize and import properly:

As a prerequisite, your package MUST have an `id` which is what other packages and files use to identify your package. Technically, you can have the same ID as another package, but the packager WILL treat those two DIFFERENT packages as the SAME.

For this example, take a math package.
```
math -
- package.json
- main.salami
- lib *
  factorial.sal
  * other .sal files you wish to include
```

`package.json`
```json
{
    "id": "math",
    "name": "Math Utilities",
    "author": "Someone",
    "version": "1.0.0",
    "requirements": []
}
```
`factorial.sal`
```salami
sub factorial(n)
set fact to 1
label nGreaterThanZero
    set fact to fact * n
    set n to n - 1
comp [n>0] jump nGreaterThanZero
return fact
subend
```
`main.salami`
```salami
-- port any other packages needed here, or files from /lib you want to include
port "factorial.sal"

set phi to 1.618

print "Math Utilities! Thanks for running!"
print "This code will only be ran once!"
```

Just like how a normal port statement will run `.salami` code once, importing a package will run `main.salami` once.

> Files inside of `/lib` do not get ran unless ported by `main.salami`!



## Importing & Using
As stated previously, importing a package into a SalamiCode file can be done using the `port` keyword.  

We can import that math package like so:  
```
port "math"
print factorial(5) from Math
-- Out: 120
print phi from Math
-- Out: 1.618
```   
`from` indicates a place of origin, hence why it's used to call methods or evaluate variables from packages. Sometimes you just want a specific file
from a package, in this case, you would use `from` inside the port statement to declare *where* you want to port *from*.
```
from "math" port "factorial.sal"
print factorial(5)
-- Out: 120
```

## Technical
Packages are stored in memory once ported meaning any and all `.salami` files you put inside `/lib`, regardless of being imported into main or not, will be stored in memory in case someone wants to import a specific file.  

Using `from "math" port "factorial.sal"` will automatically put `math` into memory. Of course, importing comes with checks, like if a package has been imported already, etc., so chaining these statements to import multiple files from the same package is completely fine.
