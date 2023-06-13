This page will cover the basics of Cosmo, such as: syntax, conventions, and intrinsics.

## Basic syntax
Cosmo has a C-style syntax for the most part. Variables and methods are always defined with their types first.  
For example:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/952f91d1-d8cf-41e0-a7f4-1e48b9fb3d50)

Vectors are defined like any other language.  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/739cd6c0-6703-4323-9b89-a9efe8a1a1cd)

Tables are defined like as below:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/5e3f340b-88a8-4591-9d41-d8d671be17dd)

You can access properties using any of the below syntaxes:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/858c82d5-3f4f-42bb-817a-82df353e44d1)

Classes are defined and created as below:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/c684671c-9d93-4053-9be2-f4ccf2318d5e)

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

## Meta methods
Cosmo supports overloading specific operators (and other things) via methods on a class. Below is a list of each meta method name along with it's corresponding operator (or functionality)

`add$` - `+`  
`sub$` - `-`  
`mul$` - `*`  
`div$` - `/`  
`idiv$` - `//`  
`pow$` - `^`  
`mod$` - `%`  
`gte$` - `>=`  
`lte$` - `<=`  
`unm$` - `-` (unary)  
`unp$` - `+` (unary)  
`size$` - `#`  
`bnot$` - `~` (unary)  
`bxor$` - `~`  
`band$` - `&`  
`bor$` - `|`  
`bshr$` - `>>`  
`bshl$` - `<<`

Also:
`to_string` - calls when casting to string (e.x. `<string>abc`) will call `abc->to_string` if it's a class instance