# Welcome to the Cosmo Wiki!
This page will host everything you need to know about Cosmo.

## About
Cosmo is a simple statically-typed programming language written in pure Crystal. Cosmo is not officially released and should most likely not be used in production as of now. Contributions are appreciated and encouraged!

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