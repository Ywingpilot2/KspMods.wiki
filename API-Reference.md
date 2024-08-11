# System
This library contains all of the core parts of Steel, and is automatically imported by the compiler for all scripts. It contains the core value types as well as a variety of functions and keywords.

## Types

### term
The base implementation for all types, all types inherit from this. This type cannot be constructed.

Functions:
* equals(term) -> bool
   > This function returns a boolean indicating whether or not this term is equal to the specified input
* to_string() -> string
   > Returns this term as a string

### bool
This type represents a true or false value.

### string
This type represents a collection of characters, or a block of text.

Functions:
* upper() -> string
   > Returns this string with all characters upper cased
* lower() -> string
   > Returns this string with all characters lower cased
* remove(string) -> string
   > Removes the specified input from this string, then returns that value
* replace(string, string) -> string
   > Replaces the specified input with the specified value, then returns the resulting string

Fields:
* length -> int
   > The length of the string

### int
This type represents an integer, or a number without a decimal which can be positive or negative.

Functions: 
* increment -> int
   > The current value of the integer + 1
* decrement -> int
   > The current value of the integer - 1

Static Fields:
* min -> int
   > The smallest possible integer value, anything below this will throw an exception on creation.
* max -> int
   > The largest possible integer value, anything larger then this will throw an exception on creation.

### uint
This type represents an unsigned integer, or a value with no decimal point and cannot be negative.

Static Fields:
* min -> uint
   > The smallest possible integer value, anything below this will throw an exception on creation.
* max -> uint
   > The largest possible integer value, anything larger then this will throw an exception on creation.

### float
This type represents a single precision floating point number, or a number with a decimal point though not high precision with larger numbers.

Static Fields:
* min -> float
   > The longest possible negative float value, anything below this will throw an exception on creation.
* max -> float
   > The longest possible positive float value, anything larger then this will throw an exception on creation.
* nan -> float
   > Represents a value which does not represent a real number, short for Not A Number
* positive_infinity -> float
   > A value which represents positive infinity
* negative_infinity -> float
   > A value which represents negative infinity

### double
This type represents a double precision floating point number, or a number with a decimal point which has higher precision then floats at larger numbers.

Static Fields:
* min -> double
   > The longest possible negative double value, anything below this will throw an exception on creation.
* max -> double
   > The longest possible positive double value, anything larger then this will throw an exception on creation.
* nan -> double
   > Represents a value which does not represent a real number, short for Not A Number
* positive_infinity -> double
   > A value which represents positive infinity
* negative_infinity -> double
   > A value which represents negative infinity

### enum
The base type for all enums, an enum is a type which represents abstract values. This type cannot be constructed.

### Enumerable\<T\>
Represents a value which stores terms which can be enumerated over using a `foreach` keyword. This type cannot be constructed.

### Array\<T\>
An Array is an Enumerable with a fixed length which can have its stored values set. All values in an array when constructed default to null.

Constructors:
* Array\<T\>(int)
   > T is the name of the type this Array will be storing, and the input int is the length of the constructed array.

Functions:
* get(int) -> T
   > Gets a value at the specified index of the Array.
* set(T, int)
   > Sets the value at the specified index

Fields:
* length -> int
   > The length of the array, or how many items it contains.

### List\<T\>
A List is an Enumerable is similar to an array, except it doesn't have a fixed length. Instead of setting values at indexes like an array, you append new items to the end of a List.

Constructors:
* List\<T\>()
   > Constructs a new empty List
* List\<T\>(Enumerable\<T\>)
   > Constructs a new list with the items from the inputted Enumerable. The Enumerable must have the same type parameter as the List.

Functions:
* contains(T) -> bool
   > Returns a bool indicating whether or not this list contains the specified item
* add(T)
   > Appends the specified item to the end of the list
* remove(T)
   > Removes the specified item from the list
* clear()
   > Removes all items from the list

## Global Functions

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

## Global Terms

### NULL
represents a null, or completely empty, value. Only non value types(and strings) can be nullable.

## Keywords

### break
Stops execution of looped code and returns to the previous executing level, does nothing if not in a looped context.

### continue
Skips the current cycle of a looped part of code, restarting the loop. Does nothing if not in a looped context.

### return
Stops execution of the current code and returns to the highest level part of the script accepting a return. This can also be used to return a value using the syntax `return {input}` input being the value to return, though this can be excluded in most contexts.

### if
This keyword only executes a block of code if the inputted condition, with the header syntax of `if ({input})`, is true. The input must be a bool.

Example:
```
if (true)
{
	log("this will always log, since the input is true")
}

if (false)
{
	log("this will never log, since the input is false")
}
```
You can also declare if statements without a main body, if you only want to execute a single line of instructions.
Example:
```
if (true)
	log("this will always log, since the input is true")
```

### elif
This keyword is meant to work in conjunction with the `if` keyword, it is syntactically the same but requires a previous if or elif statement to be declared to branch off of. These conditional statements will be executed on if the previous statement's condition was false.

Example:
```
if (false)
	log("this will never execute")
elif (true)
	log("this will always execute, since the previous statement's condition was false and ours is true")
```

### else
This keyword is meant to work in conjunction with the `if` and `elif` keywords, when all previous `if` and `elif` keywords in the tree did not meet this conditions then this keyword will execute.

Example:
```
if (false)
	log("this will never execute")
elif (false)
	log("this also will never execute")
else
	log("this will always execute, since the previous 2 conditions are false")
```

### import
This keyword imports a library of the specified name, with the syntax `import {library_name}`, giving you access to its types, functions, keywords and global terms.

### func
This keyword declares a new global function. The header syntax of the keyword is `func {return_type} {func_name}`, `return_type` being the value you wish to return or void if it returns no value.

Example:
```
func void print_concat(string to, params term terms)
{
	log(concat(to, terms))
}
```

These functions can call themselves recursively(so the example above could call itself), but they cannot reference functions declared after or imported later. This means the order at which they are declared matters, and they should be declared in order of usage.

This function also supports returning a value, using the `return` keyword.
Example:
```
func string concat_upper(string to, params term terms)
{
	string conUpper = concat(to.upper(), terms)
	return conUpper
}
```

### while
This keyword indicates a piece of code which should execute until a condition is false. The header syntax of the keyword is `while ({condition})`, condition being a bool input.

Example:
```
while (true)
{
	log("this will loop forever, since the condition is always true")
}
```

This keyword is considered a looped context as well, meaning keywords such as `break` and `continue` work in this context.
Example:
```
int i = 0
while (i < int.max) // if i is equal to or greater then int.max, we stop execution
{
	i = i + 1
	if (i != 5)
		continue // restart the loop back to its beginning, as to keep incrementing i

	break // this will stop execution of the loop, if the previous condition is false that means our value must equal 5
}
```

### foreach
This keyword allows for iteration over an Enumerable type, such as a list or array. The header syntax for it is `foreach (T item in {enumerable})`, T being the type to get from the enumerable, item being the name of the term which will copy from it, and enumerable being the name of the enumerable.

Example:
```
List<string> strings = new List<string>
strings.add("a")
strings.add("b")
strings.add("c")

// output:
// a
// b
// c
foreach (string str in strings)
{
	// This will loop 3 times, once for each item in the list, and execute this action
	log(str)
}
```

# system.numerics
This library is centered around providing functions for math and other utilities involving numbers

## Global Functions

### random() -> int
Returns a random integer greater then or equal to zero

### random_max(int) -> int
Returns a random integer greater then or equal to zero and less then the specified input

### random_interval(int, int) -> int
Returns a random integer between the first and second input

### abs(int) -> int
The absolute of the specified input, or it as a positive number.

# computing
This library provides functions and types relating to the Computer part

## Types

### vec2
Represents a 2 dimensional coordinate, with a float for X and Y

Constructors:
* vec2()
   > Constructs an empty vec2, with 0 for the x and y
* vec2(float,float)
   > Constructs a vec2 with the first value as x and the second value as y

Fields:
* x -> float
   > The X coordinate of this vector
* y -> float
   > The Y coordinate of this vector

### vec3
Represents a 3 dimensional coordinate, with a float for X, Y and Z

Constructors:
* vec3()
   > Constructs an empty vec3, with 0 for its coordinates
* vec3(float, float, float)
   > Constructs a vec3 with the first value as x, second as y, third as z

Fields:
* x -> float
   > The X coordinate of this vector
* y -> float
   > The Y coordinate of this vector
* z -> float
   > The Z coordinate of this vector

### vec3d
Represents a 3 dimensional coordinate, with a double for X, Y and Z

Constructors:
* vec3d()
   > Constructs an empty vec3d, with 0 for its coordinates
* vec3d(double, double, double)
   > Constructs a vec3d with the first value as x, second as y, third as z

Fields:
* x -> double
   > The X coordinate of this vector
* y -> double
   > The Y coordinate of this vector
* z -> double
   > The Z coordinate of this vector

### Orbit
Represents an objects orbital trajectory

Functions:
* speed_when(double)
   > The speed the object will be traveling at the specified point in time
* velocity_when(double)
   > The velocity of the object at the specified point in time

Fields:
* altitude -> double
   > The orbiting objects current altitude
* speed -> double
   > The orbiting objects current speed
* percent -> double
   > The percentage of the orbit this object has completed
* prev_patch -> Orbit
   > The previous patched conic, or Orbit. Null if none.
* next_patch -> Orbit
   > The next patched conic, or Orbit. Null if none.
* orbiting_body -> CelestialBody
   > The body this object orbits around
* closest_body -> CelestialBody
   > The closest encounter of a body. Null if this encounters no bodies.
* apoapsis -> double
   > The apoapsis of the Orbit
* periapsis -> double
   > The periapsis of the Orbit
* velocity -> vec3d
   > The current velocity of the object
* pe_arg -> double
   > The argument of the periapsis
* eccentricity -> double
   > The eccentricity of the Orbit
* time_since_pe -> double
   > The amount of time that has passed since the periapsis
* time_to_pe -> double
   > The amount of time until we pass over the periapsis next
* time_to_ap -> double
   > The amount of time until we pass over the apoapsis
* inclination -> double
   > The inclination of the orbit.


### CelestialBody
This represents a Body in space, it could be a mun, a planet, or even the sun itself. Any large body in space is a Celestial Body.

Fields:
* name -> string
   > The name of the Body
* has_atmo -> bool
   > True if this body has an atmosphere
* has_ocean -> bool
   > True if this body has an ocean, false otherwise
* atm_density_asl -> float
   > The atmospheric density at sea level
* atm_pressure_asl -> float
   > The atmospheric pressure at sea level
* soi -> double
   > The Sphere Of Influence of the body
* orbit -> Orbit
   > The body's Orbit