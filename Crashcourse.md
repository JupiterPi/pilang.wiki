This is a short guide for programmers to learn pilang. If you have no coding experience, visit the [[Beginners Crashcourse|Beginners Crashcourse]]. 

# THIS PAGE IS CURRENTLY UNDER CONSTRUCTION

# Variables

## Values

There are common base types in pilang: `int`, `float`, `bool`, `char`. Data types consist of a base type, extended by specifiers: `[]` for arrays and `()` for functions (in pilang, functions are just values of type `...()` that are assigned to a variable, see chapter "Functions"). 

Most things are or can be converted to a value, e. g. `5` is a literal of type `int`, `3.14` a literal of type `float`, `['a', 'b', 'c']` an array literal of type `char[]`, `int(int a, int b){return a + b}` a function literal of type `int()`, `foo` a variable reference (resolved to whatever type `foo` is). Further, an expression like `5 + 3` is an operation "+" of two `int` values, and therefore also of type `int`. Larger expressions like `5 + (3 * 2 -1)` are also parsed as a single value, in this case of type `int`, on runtime. 

Strings in pilang, for example `"hello"`, are converted to `char[]` before execution. In this example, `"hello"` is converted to `['h', 'e', 'l', 'l', 'o']` immediately. 

In most cases, you cannot operator on values of different types, e. g. `3 + 5.7` will throw an error on runtime. On the other hand, a comparison `3 == 3.0` is perfectly valid and will return `false`, because of the mismatching data types. 

## Working with Variables

To define a variable in the current scope (see chapter "Scopes"), use the syntax `<type> <name> = <value>;` (note: every statement in pilang is ended on a semicolon `;`), for example `int foo = 42;` or `bool[] bar = [true, false, false];`. 

For assigning a new value to an existing variable, the syntax `<name> = <value>;` is used. 

To use a variable's value in code, just write the variable's name (`<name>`). It will be resolved to a variable reference, a value of data type equal to the variable's data type whose value is the value saved in the variable. 

## Functions

As mentioned already, functions in pilang are expressed as values of the syntax `<returnType>(<parameters...>){<code>}`. Their types are their return type with the `()` specification, e. g. `int()`. Here is an example for a function that adds two numbers: 
```pilang
int() sum = int(int a, int b) {
    return a + b;
};
```
As you can see, a classical `return` statement is used. Here is another example of a function that prints out "Hello World!": 
```pilang
void() hello = void() {
    debug.print("Hello World!");
};
```
This function doesn't return anything, so `void` is the data type for the job. Also, the function does not take any parameters, so the parentheses after the second "`void`" are empty. 

These two functions can be called in the following way: 
```pilang
debug.print_int(sum(3, 5));  // console: 8
hello();  // console: Hello World!
```
The name of the variable that contains the function as its value (here that's `sum` and `hello`) are resolved to the function literal like any other variable. The parentheses with the parameters (or no parameters in the second case with `hello()`) actually call the function and make the function's return value their value. 