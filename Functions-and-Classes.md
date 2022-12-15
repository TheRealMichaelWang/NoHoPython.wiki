### Key Differences from Python and C
***
* `array<char>` is used instead of `string`
* A `main()` function needs to be defined
* To make a new class instance, you need to use the `new` keyword. An example is: `michael = new person("Michael", 17)`
* You do not have to type `;` at the end of each line
* To call functions contained in modules, you do `module_name::func()`

##### REMINDER: Indentation and letter casing matters in NHP

### Classes
***
To create classes in NHP, you would do the following:
`class example_class:`
Annotating type properties is still needed 

Classes are for the most part like Python classes. As a result, you still need `def __init__` when initiating attributes for an class instance.

### Functions
***
To create functions in NHP, you would do the following:
`def func_name() type:`

The `type` keyword defines return type. If you want a value to be return, define `type`. Else, the function will return **nothing**.

#### Parameters
Parameters require you specify the type that will be used by the parameter. 

Example: `def test_func(int numberToTakeIn) int'