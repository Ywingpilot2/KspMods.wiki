# Introduction
There are 3 primary vessel libraries available to computers, those being: `computing`, `vessel`, and `kerbnet`. These 3 libraries give access to various functions and terms relating to the vessel and world around it.

# Libraries

## Computing
The Computing library, used via `import computing`, is primarily focused around providing access to fundamental types and functions. For example, the Computing library provides access to the `log(string)` function, which adds a new entry to the computers log. Importing it also provides the Orbit type, which represents the orbital trajectory of an object.

## Vessel
The Vessel library, used via `import vessel`, provides access to various functions and parts of the vessel. From managing SAS to directly setting values on parts, almost all forms of vessel management can be conducted with this library. The vessel can be accessed via a global term by the name of `VESSEL`, which represents the vessel the computer is part of.

## Kerbnet
The Kerbnet library, used via `import kerbnet`, gives you access to the Kerbnet and Kerbin's Super Computers as well as information about the solar system the vessel inhabits such as time or celestial bodies.