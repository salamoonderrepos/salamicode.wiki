Classes are user-defined instantiable objects.

# Declaring
Use the `class` keyword with this syntax to define a class:
```
class ClassName(constructorParam1 constructorParam2 ...)
classend
```  
The constructor parameters are parameters you can pass into the class once it's constructed. 

## Constructing
Code that is written outside of a subroutine and inside of a class is constructor code, and is ran one time after constructing a new instance of the class.  
Observe this example:  
```
class Triangle(base height)
-- any code plainly inside a class is constructor code
    set area to (base * height) / 2
    
    sub format()
        print 'Base: ' + base
        print 'Height: ' + height
        print 'Area: ' + area
        return void
    subend
classend

set mytriangle to inst Triangle(3 8)
format() from mytriangle
```
1. We create a triangle class with two constructor parameters, `base`, and `height.`  
2. The variable `area` is plainly defined inside the class, so it will be ran once upon constructing.  
3. The subroutine `format` is defined, which just debug prints some data from the instance. *Note: See how you can still reference passed in parameters even after construction!*  
4. Then we create a new instance of `Triangle` defined as `mytriangle` using the `inst` keyword. We also pass in 3 and 8 for the constructor params.  
5. Lastly we call `format()` from the `mytriangle` instance using the `from` keyword.

## Instancing
As shown previously, you can instance classes using the `inst` keyword. This keyword also works on plain values, however SalamiCode already instances values automatically when defining variables.  
```
set mynewtriangle to inst Triangle(9 10)

-- this is the same as
set someothervalue to inst mynewtriangle

-- this
set someothervalue to mynewtriangle

-- which is different than
set someothervalue to $mynewtriangle
```

## Inheritance
Inheritance is the process of taking values or subroutines in a parent class and passing it down into a lower class.  
Take this example

## Creating objects to help with code
Imagine you want to create a calculator. You might use classes to help you manage geometric shapes, like that triangle class we defined above.