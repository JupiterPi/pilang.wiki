This is a guide for programmers to learn pilang. If you have no coding experience, visit the [[Beginners Guide]]. 

# Values

## Values and Data Types

There are common base types in pilang: `int`, `float`, `bool`, `char`. Data types consist of a base type, extended by specifiers: `[]` for arrays and `()` for functions (in pilang, functions are just values of type `...()` that are assigned to a variable, see chapter "Functions"). 

Most things are or can be converted to a value, e. g. `5` is a literal of type `int`, `3.14` a literal of type `float`, `['a', 'b', 'c']` an array literal of type `char[]`, `int(int a, int b){return a + b}` a function literal of type `int()`, `foo` a variable reference (resolved to whatever type `foo` is). Further, an expression like `5 + 3` is an operation "+" of two `int` values, and therefore also of type `int`. Larger expressions like `5 + (3 * 2 - 1)` are also parsed as a single value, in this case of type `int`, on runtime. 

Strings in pilang, for example `"hello"`, are converted to `char[]` before execution. In this example, `"hello"` is converted to `['h', 'e', 'l', 'l', 'o']` immediately. 

In most cases, you cannot perform an operation on values of different types, e. g. `3 + 5.7` will throw an error on runtime. On the other hand, a comparison `3 == 3.0` is perfectly valid and will return `false`, because of the mismatching data types. 

## Operations

There are a number of numeric operations, which can be performed either `int` or `float` values (not mixed). Those are: 
- `+` for addition
- `-` for subtraction
- `*` for multiplication
- `/` for division

`*` and `/` have priority over `+` and `-`. 

There are also comparison operations, which can be performed on any data type. Those are: 
- `==` returns true if both values are *the same data type* and equal
- `!=` returns `==` but inverted

The numeric comparison operations can only be performed on either `int` or `float` values: 
- `>` returns true if the left value is greater than the right value
- `<` returns `>` but mirrored
- `>=` returns true if the left value is equal to or greater than the right value
- `<=` returns `>=` but mirrored

And there are logical operations, which can only be performed on values of `bool` data type. Those are: 
- `&&` return true if both values are true (logical AND)
- `||` return true if either *or* both of the values are true (logical OR)

## Variables

To define a variable in the current scope (see chapter "Scopes"), use the syntax `<type> <name> = <value>;` (note: every statement in pilang is ended on a semicolon `;`), for example `int foo = 42;` or `bool[] bar = [true, false, false];`. 

For assigning a new value to an existing variable, the syntax `<name> = <value>;` is used. 

To use a variable's value in code, just write the variable's name (`<name>`). It will be resolved to a variable reference, a value of data type equal to the variable's data type whose value is the value saved in the variable. 

### Increment Operators

In pilang, you can also use the common increment operators (`++` and `--`) on variables of `int` type. Example: 

```pilang
int foo = 4;  // foo == 4
foo++;        // foo == 5
foo--;        // foo == 4
```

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
hello();                     // console: Hello World!
```
The name of the variable that contains the function as its value (here that's `sum` and `hello`) are resolved to the function literal like any other variable. The parentheses with the parameters (or no parameters in the second case with `hello()`) actually call the function and make the function's return value their value. 

# Scopes 

Scopes in pilang, like in most languages, are a space in which variables (and thus functions) can exist. Scopes are also in a hierarchy. On the very top of the scope hierarchy are the scripts, which just coexist and have no particular order. Every script is a scope. Then, there are a number of structures that each form a sub-scope: 
- functions (a sub-scope of the scope they are created in, not the scope they are called from)
- `if`/`else`, `for` and `while` structures (also a sub-scope of the scope they are part of)

Scopes have an effect on the code only through variable resolution. Sub-scopes can reference variables of their parent scopes, but if the sub-scopes themselves define variables of the same name, they have priority over the parent scopes' variables and the parent scopes' variables are ignored for variable resolution. 

Scripts can also import other scripts in two ways: `notice` and `integrate`. Those keywords form instructions of the form `notice <scriptName>;` and `integrate <scriptName>;`. When a script is imported (`notice`-ed or `integrate`-ed), the home script can reference that script's variables in the form `<scriptName>.<variableName>`. In addition to that, `integrate`-ed scripts' variables can also be used using just `<variableName>`. To differentiate variables, you can also use the syntax `self.<variableName>` for variables of the own script. 

# Scripts

## Manifest Files

Every application (multiple scripts joined together) has its origin in a Manifest File (`*.pm`). A Manifest File specifies which scripts to use, and in what order to execute them. An example manifest file (`hello.pm` from the [[Setup]] guide): 
```
debug
hello.pi
```
This specifies that the built-in `debug` (see chapter "Native Scripts") script should be loaded in first, and then the `hello` script that lies in the directory where the manifest file (`hello.pm`) is also located (and where the `pilang` command is executed) as the file `hello.pi`. Otherwise, the `hello` script could not import the `debug` script, because it would not have existed at the point of its creation. 

## Native Scripts

There are some scripts that are built into the pilang runtime itself and that can be used in an application without a file of them (as shown above). Currently, that's only the `debug` script, but others, like a `lists` script will be added. 

### The `debug` Script

The `debug` script provides functions for printing things to the console. With an example each and the corresponding console output, these are the functions: 
```pilang
debug.print("some text");  // some text
debug.println();           //            (prints an empty line)
debug.print_int(42);       // 42
debug.print_float(3.14);   // 3.14
debug.print_bool(true);    // true
debug.print_char('a');     // 'a'
```