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

### random_double() -> double
Returns a random double with a value between 0 and 1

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

## Global Functions

### lerp(float, float, float) -> float
   > Linearly interpolates the first value between the last 2 values
### log(string)
   > Appends a string to the end of the computer's log
### display(string)
   > Displays text at the upper left side of the screen
### stop()
   > Stops execution of the next CPU Cycle. Note: This will not outright exit out of execution, it will instead turn the computer off when the script is finished.

# vessel
This library gives you access to various vessel functions and information.

## Types

### action
This Enum represents the different Action Groups the Vessel has

Values:
* gear
* light
* rcs
* sas
* brakes
* abort
* 1
* 2
* 3
* 4
* 5
* 6
* 7
* 8
* 9
* 10
   > 1-10 are Custom Action Groups

### vessel
This type represents the vessel the computer belongs to

Functions:
* toggle_action(action)
   > Toggles an Action Group
* set_action(action, bool)
   > Sets an Action Group, true means active, false means inactive
* action_state(action) -> bool
   > Gets whether an action group is active. True means it is active, false means its inactive
* get_tgt_velocity() -> vec3d
   > Gets the orbital velocity relative to the target
* get_parts() -> Enumerable<Part>
   > Gets an Enumerable which will iterate over all of the vessels parts
* get_part(string) -> Part
   > Gets a part of the specified name
* get_orbit() -> Orbit
   > Gets the vessels orbit, requires a connection to the Kerbnet.
* get_body() -> CelestialBody
   > Gets the Body the vessel is currently orbiting

Fields:
* orbit_velocity -> vec3d
   > The orbital velocity of the vessel
* surf_velocity -> vec3d
   > The surface velocity of the vessel
* acceleration -> vec3d
   > The acceleration of the vessel in each direction
* vertical_speed -> double
   > The vertical speed of the vessel
* horizontal_speed -> double
   > The horizontal speed of the vessel
* total_mass -> double
   > The mass of the whole vessel
* stage_manager -> staging
   > This field provides access to the vessels staging
* sas -> autopilot
   > This provides access to the vessels SAS
* throttle -> float
   > The vessels throttle. This field can be set
* yaw -> float
   > The vessels yaw, this goes from -1.0 to 1.0. This field can be set
* pitch -> float
   > The vessels pitch, this goes from -1.0 to 1.0. This field can be set
* roll -> float
   > The vessels roll, this goes from -1.0 to 1.0. This field can be set
* rcs_x -> float
   > The x axis of movement for RCS, this goes from -1.0 to 1.0. This field can be set
* rcs_y -> float
   > The y axis of movement for RCS, this goes from -1.0 to 1.0. This field can be set
* rcs_z -> float
   > The z axis of movement for RCS, this goes from -1.0 to 1.0. This field can be set
* wheels_steer -> float
   > The direction the wheels are currently steering, -1.0 is left 1.0 is right.
* wheels_gas -> float
   > The direction the wheel engines should be moving. 0.0 means the wheels won't move, 1.0 means forward, -1.0 means backwards.
* position -> vec3
   > The vessels position in the world.
* target -> target
   > The vessels current Target
* altitude -> double
   > The vessels altitude
* ground_dist -> float
   > The distance to the ground
* atmo_density -> double
   > the density of the atmosphere around the vessel

### Part
This represents an individual part on the vessel

Functions:
* get_value(string) -> term
   > Gets a value from the parts right click menu
* set_value(string, term)
   > Sets a value on the parts right click menu
* has_value(string) -> bool
   > checks whether or not the part has a value on the right click menu
* highlight(bool)
   > Whether or not to highlight the part. True means the part will be highlighted, false means it wont.
* activate_action(string, bool)
   > Triggers an action on the part. True means it will activate, false means it will deactivate
* toggle_action(string)
   > Toggles an action on the part.
* has_action(string) -> bool
   > Whether or not the part has an action
* has_module(string) ->
   > Whether or not this part has the specified module

Fields:
* name -> string
   > The assigned name of the part
* part_name -> string
   > The name of the part in the vab
* mass -> float
   > Gets the mass of the part
* description -> string
   > Gets the description of the part in the VAB, if you would ever need it for whatever reason.
* manufacturer -> string
   > Gets the manufacturer of the part, in case you'd want to programmatically make sure you aren't using off-brand parts

### staging
This type manages the staging on a vessel

Functions: 
* get_burntime() -> double
   > Gets the burn time for the current stage
* get_deltav -> float
   > Gets the amount of delta v for the current stage
* get_current_mass -> double
   > Gets the mass of the current stage
* get_dry_mass() -> double
   > Gets the mass of the stage when its out of fuel
* get_stage(int) -> stage
   > Gets the specified stage
* next_stage() -> stage
   > Activates the next stage

### stage
This represents a singular stage on the vessel

Functions: 
* enumerate_parts() -> Enumerable<Part>
   > Enumerates over all of the parts in the stage

Fields:
* start_mass -> double
   > The mass of the stage when it first starts
* end_mass -> double
   > The mass of the stage when all of the fuel has been burnt
* deltav -> float
   > The delta v of the stage
* burn_time -> double
   > The amount of burn time the stage has
* isp -> double
   > The stages ISP
* thrust -> float
   > The amount of thrust the stage has

### autopilot
This type represents the vessels SAS

Functions:
* enable_sas()
   > Enables sas
* disable_sas()
   > Disables sas
* can_sas(sas_mode) -> bool
   > Whether or not the vessel is capable of doing the specified sas mode
* set_sas(sas_mode)
   > Sets the vessels SAS to the specified SAS mode

### sas_mode
This enum represents the different types of SAS

Values:
* stability
* prograde
* retrograde
* normal
* antinormal
* radialin
* radialout
* target
* antitarget
* maneuver

### target
This type represents an object the vessel is currently targeting

Fields:
* name -> string
   > The name of the object
* orbit_velocity -> vec3
   > The orbital velocity of the object
* surface_velocity -> vec3
   > The surface velocity of the object
* forward -> vec3
   > The forward direction of the object
* position -> vec3
   > The position of the object
* orbit -> Orbit
   > The objects orbit

## Global Terms

### VESSEL
This term represents the vessel the computer belongs to

# kerbnet
This library provides access to functions relating to the Kerbnet, such as enumerating the celestial bodies in the solar system or storing global values.

## Types

### commnet
This type represents the Kerbnet, and provides access to Kerbin's Super Computer and information about the solar system.

Functions:
* enumerate_bodies() -> Enumerable<CelestialBody>
   > Returns an Enumerable which iterates over all of the celestial bodies in the solar system
* get_body(string) -> CelestialBody
   > Gets a Celestial Body of the specified name

Fields:
* time -> float
   > Gets the current universal time
* super_computer -> SuperComputer
   > Gets the Super Computer

### SuperComputer
This type allows you to store global values, which are accessible from anywhere with a connection.

Functions:
* has_value(string) -> bool
   > Whether or not a value of this name has been stashed onto the kerbnet
* get_value(string) -> term
   > Gets a value of the specified name from the kerbnet
* can_stash(term) -> bool
   > Returns a bool indicating whether or not the specified term is capable of being stored on the kerbnet
* stash_value(string, term)
   > Stashes the specified term under the specified name. If an entry of that name already exists it will have its value replaced by this.

## Global Terms

### KERBNET
This term gives you access to the kerbnet.

## Global Functions

### has_access() -> bool
Returns a bool indicating whether or not the vessel currently has access to the kerbnet