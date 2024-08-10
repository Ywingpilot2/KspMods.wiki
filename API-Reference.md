# System
This library contains all of the core parts of Steel, and is automatically imported by the compiler for all scripts. It contains the core value types as well as a variety of functions and keywords.

## Types

### term
The base implementation for all types, all types inherit from this. This type cannot be constructed.

### string
This type represents a collection of characters, or a block of text.

### int
This type represents an integer, or a number without a decimal which can be positive or negative.

### float
This type represents a single precision floating point number, or a number with a decimal point though not high precision with larger numbers.

## Functions

### equal(term, term) -> bool
This global function returns a boolean indicating if 2 terms are equal. True if they are equal, false if they are not equal.

### to_string(term) -> string
Takes a term and converts it into its string representation. If the term does not implement its own `to_string()` function, it will return the name of the term's Type.

### concat(string, params term[])
Takes a string and fills in curly brackets with the value at the specified index of the array.
Example:
```cs
// output: The 0 in curly brackets will be replaced with this text!
log(concat("{0}!", "The 0 in curly brackets will be replaced with this text"))
```