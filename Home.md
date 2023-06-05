# Welcome to the Cosmo Wiki!
This page will host everything you need to know about Cosmo.

## About
Cosmo is a simple statically-typed programming language written in pure Crystal. Cosmo is not officially released and should most likely not be used in production as of now. Contributions are appreciated and encouraged!

## Basic syntax of Cosmo
Cosmo has a C-style syntax for the most part. Variables and methods are always defined with their types first. For example:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/952f91d1-d8cf-41e0-a7f4-1e48b9fb3d50)

Vectors are defined like any other language.  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/739cd6c0-6703-4323-9b89-a9efe8a1a1cd)

Tables are defined like as below:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/5e3f340b-88a8-4591-9d41-d8d671be17dd)

You can access properties using any of the below syntaxes:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/858c82d5-3f4f-42bb-817a-82df353e44d1)

Classes are defined and created as below:  
![image](https://github.com/cosmo-lang/cosmo/assets/49625808/c684671c-9d93-4053-9be2-f4ccf2318d5e)

## Operator overloading metamethods
Cosmo supports overloading specific operators via methods on a class. Below is a list of each metamethod name along with it's corresponding operator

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

Honorable mentions:
`to_string` - `<string>`