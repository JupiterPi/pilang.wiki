This is a short guide for programmers to learn pilang. If you have no coding experience, visit the [[Beginners Crashcourse|Beginners Crashcourse]]. 

# THIS PAGE IS CURRENTLY UNDER CONSTRUCTION

# Variables

## Values

There are common base types in pilang: `int`, `float`, `bool`, `char`. Data types consist of a base type, extended by specifiers: `[]` for arrays and `()` for functions (in pilang, functions are just values of type `...()` that are assigned to a variable, see later chapter). 

Most things are or can be converted to a value, e. g. `5` is a literal of type `int`, `3.14` a literal of type `float`, `['a', 'b', 'c']` an array literal of type `char[]`, `int(int a, int b){return a + b}` a function literal of type `int()`, `foo` a variable reference (resolved to whatever type `foo` is). Further, an expression like `5 + 3` is an operation "+" of two `int` values, and therefore also of type `int`. Larger expressions like `5 + (3 * 2 -1)` are also parsed as a single value, in this case of type `int`, on runtime. 

Strings in pilang, for example `"hello"`, are converted to `char[]` before execution. In this example, `"hello"` is converted to `['h', 'e', 'l', 'l', 'o']` immediately. 

In most cases, you cannot operator on values of different types, e. g. `3 + 5.7` will throw an error on runtime. On the other hand, a comparison `3 == 3.0` is perfectly valid and will return `false`, because of the mismatching data types. 

## Working with Variables

To define a variable in the current scope, use the syntax `<type> <name> = <value>;` (note: every statement in pilang is ended by a semicolon `;`), for example `int foo = 42;` or `bool[] bar = [true, false, false];`. 