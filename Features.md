This page provides an overview of the features of JMPL, its standard library functions (natives), and its built-in modules.

## Contents
- [Core](#core)
- [Math](#math)
- [Random](#random)

For any function that takes at least one argument, you can assume it will return null when given any wrong type arguments.

## Core
Core is a module that is imported implicitly at the start of any program being ran.

### General Purpose
| Function | Description |
|----------|-------------|
| clock() | Returns the time the program has been running in seconds. |
| sleep(s) | Pauses the program for s seconds. |
| type(x) | Returns the type of a value as a string. <br> This can be: BOOL, NULL, NUMBER, FUNCTION, NATIVE, SET, TUPLE, CHAR, or STRING. |

### I/O
| Function | Description |
|----------|-------------|
| print(x) | Outputs text to the console. |
| println(x) | Outputs text to the console and appends a newline. |
| input() | Gets a line of input from the console. |

### Types
| Function | Description |
|----------|-------------|
| type(x) | Returns the type of a value as a string. <br> This can be: BOOL, NULL, NUMBER, FUNCTION, NATIVE, SET, TUPLE, CHAR, or STRING. |
| toNum(x) | Casts a valid value to a number. Can cast bools, numbers, chars, and strings. All other values return null. Invalid strings will return 0, but 
strings starting with a valid number will be converted to that number. |
| toStr(x) | Casts a value to a string. |
| toChar(x) | Casts an integer to a character. |

## Math
Math is a built-in module that can be accessed with the code `with "math"`. It provides various mathematical functions.

### Constants
| Function | Description |
|----------|-------------|
| pi() | Returns an approximation of pi (3.14159265358979323846). |
| e() | Returns an approximation of e (2.71828182845904523536). |
| epsilon() | Returns  very small positive number (1e-10). |


### Trigonometry
| Function | Description |
|----------|-------------|
| arcsin(x) | Returns the inverse sine of x given x is in radians. |
| arccos(x) | Returns the inverse cosine of x given x is in radians. |
| arctan(x) | Returns the inverse tangent of x given x is in radians. |
| sin(x) | Returns the sine of x given x is in radians. |
| cos(x) | Returns the cosine of x given x is in radians. |
| tan(x) | Returns the tangent of x given x is in radians. |

### Misc.
| Function | Description |
|----------|-------------|
| max(x, y) | Returns the maximum of x and y. |
| min(x, y) | Returns the minimum of x and y. |
| floor(x, y) | Returns the floor of x. |
| ceil(x, y) | Returns the ceiling of x. |
| round(x, y) | Returns the rounded value of x. |

## Random
| Function | Description |
|----------|-------------|
| seed(x) | Sets the seed of the PRNG. |
| random() | Returns a random double in the range [0, 1). |
| randrange(x, y) | Returns a random double in the range [x, y). |
| randint(x, y) | Returns a random integer in the range [x, y]. |