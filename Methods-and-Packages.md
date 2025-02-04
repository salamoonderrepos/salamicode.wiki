Methods are callable objects which can't be user defined within the code itself. Typically methods are found in packages which you can import using the `port` keyword followed by the package name.   

# Packages   
Packages are environments which can be imported using the `port` keyword. Package creation is not currently supported but is planned in the future.  

## Creating
This is what package creation might look like:  
```xml
<package identifier="myPackage">

<var identifier="MyVariable">'this is a variable'</var>

<method identifier="MyMethod">
    <java>
        (NumberValue) numberValue = (NumberValue) params.get(0)
        return new NumberValue(numberValue.value + 10)
    </java>
    <params>
        NumberValue
    </params>
</method>
</package>
```  
The package is created using XML and allows for method creation using snippets of java.  
The `<params>` tag defines what values need to be passed into the method. You can access these values using `params` which is a `java.util.List`

A couple notes:
- Java snippets inside of the method tag must return an instance of a Value.
- You can access the type and value of a Value instance using `.type` and `.value`.
- I highly suggest skimming through my interpreter and having a basic understanding of how the language works internally
before making a package.

***DO NOT USE PACKAGES FROM PEOPLE YOU DON'T TRUST! THERE'S RAW JAVA CODE WHICH CAN BE USED FOR MALICIOUS INTENT!***

## Importing & Using
As stated previously, importing a package into a SalamiCode file can be done using the `port` keyword.  

Take this sample package.
```xml
<package identifier="Math">

<var identifier="phi">1.618</var>

<method identifier="Cube">
    <java>
        (NumberValue) x = (NumberValue) params.get(0)
        (NumberValue) y = (NumberValue) params.get(1)
        (NumberValue) z = (NumberValue) params.get(2)
        return new NumberValue(x.value*y.value*z.value)
    </java>
    <params>
        NumberValue
        NumberValue
        NumberValue
    </params>
</method>
</package>
```  

We can import this package like so:  
```
port Math
print Cube(3 10 2) from Math
-- Out: 90
print phi from Math
-- Out: 1.618
```   
We use the from keyword to call methods from a package, unless imported directly from a package.
```
port Cube from Math
print Cube(3 10 2)
-- Out: 90
```


# Methods   
Methods can be called using this syntax:   
`methodName(parameter1 parameter2...)` 

Subroutines cannot override methods therefore defining a subroutine with the same name as a method will make it uncallable.  
```
print pow(10 3)
print pow(3 5)

sub pow(x y)
print "POW!"
return void
subend
```  
Calling the `pow` method will reference the method and NOT the subroutine.


## Available Methods

Global Methods. (These methods can be used anywhere in your code).
| Method Name | Use |
| ------ | ----- |
|`pow(Float: x, Float: y)` | `x` to the power of `y`. |
| `toString(Value: x)` | Converts into StringValue data type. |
| `toFloat(Float, Number: x)` | Converts into FloatValue data type. |
| `toNum(Float, Number: x)` | Converts into NumberValue data type. |
| `get(String: label)` | Gets text input from the user. |
| `rand(Number: min, Number: max)` | Random number in-between `min` and `max`.