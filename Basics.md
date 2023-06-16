This page will cover the basics of Cosmo, such as: syntax, conventions, and intrinsics.

## Basic
Cosmo has a C-style syntax for the most part. Variables and methods are always defined with their types first.  
For example:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/60ddc2ac-0ef0-45c1-a5dc-7de56b0b4515)  

Vectors are defined like any other language.  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/739cd6c0-6703-4323-9b89-a9efe8a1a1cd)

Tables are defined like as below:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/8f0d0643-769f-46d0-a87e-93cf50833fe1)  

You can access properties using any of the below syntaxes:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/858c82d5-3f4f-42bb-817a-82df353e44d1)

Classes are defined and created as below:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/1e6282df-ad6d-412a-b4c0-5c34185afc9a)  

Parentheses are optional if a method can accept 0 arguments.  
This also goes for function definitions.  
In this code, `first` and `last` are methods.  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/95ce21e2-0aa8-4499-b54c-5338a7dde9a0)

## Module system
Cosmo's module system is similar to TypeScript. Here is the syntax to import a file in the same directory:
```es
use member from "./mod_name"
```
You can import any intrinsics or Stars packages by just omitting the `./` and writing the name of the package/intrinsic.

## Main function

Cosmo does support a main function, and it must return an `int`. The `int` returned is the exit code for the program. Anything other than 0 will result in an error. Here we are implicitly returning 0 by just writing it verbatim. This function is also where you would accept any arguments passed through the Cosmo CLI with the `--` flag (see `cosmo -h`).  
For example:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/60ddc2ac-0ef0-45c1-a5dc-7de56b0b4515)  

## Meta methods
Cosmo supports overloading specific operators (and other things) via methods on a class. Below is a list of each meta method name along with it's corresponding operator (or functionality). Each operator listed is binary unless otherwise stated.

`add$` - `+`  
`sub$` - `-`  
`mul$` - `*`  
`div$` - `/`  
`idiv$` - `//` - same as `(a / b).floor`  
`pow$` - `^` - exponentation, not XOR  
`mod$` - `%`  
`gte$` - `>=`  
`lte$` - `<=`  
`unm$` - `-` (unary)  
`unp$` - `+` (unary)  
`size$` - `#`  
`bnot$` - `~` (unary)  
`band$` - `&`  
`bor$` - `|`  
`bxor$` - `~`  
`bshr$` - `>>`  
`bshl$` - `<<`  

Also:
`to_string` - calls when casting to string (e.x. `<string>abc` will call `abc->to_string` if it's a class instance)  
`is_in$` - calls when using an `is in` expression (e.x. `foo is in bar` will call `bar->is_in$(foo)`)