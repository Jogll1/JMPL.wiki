This page provides an overview of the features of JMPL and its standard library (natives).

## Contents
- [General Purpose](#general-purpose)
- [I/O](#i-o)
- [Mathematical Functions](#mathematical-functions)

For any function that takes at least one argument, you can assume it will return null when given any wrong type arguments.

## General Purpose
| Function | Description |
|----------|-------------|
| clock() | Returns the time the program has been running in seconds. |
| sleep(s) | Pauses the program for s seconds. |
| type(x) | Returns the type of a value as a string. <br> This can be: BOOL, NULL, NUMBER, FUNCTION, NATIVE, SET, TUPLE, CHAR, or STRING. |

## I/O
| Function | Description |
|----------|-------------|
| print(x) | Outputs text to the console. |
| println(x) | Outputs text to the console and appends a newline. |
| input() | Gets a line of input from the console. |

## Mathematical Functions
| Function | Description |
|----------|-------------|
| pi() | Returns an approximation of pi (3.14159265358979323846). |
| arcsin(x) | Returns the inverse sine of x given x is in radians. |
| arccos(x) | Returns the inverse cosine of x given x is in radians. |
| arctan(x) | Returns the inverse tangent of x given x is in radians. |
| sin(x) | Returns the sine of x given x is in radians. |
| cos(x) | Returns the cosine of x given x is in radians. |
| tan(x) | Returns the tangent of x given x is in radians. |
| max(x, y) | Returns the maximum of x and y. |
| min(x, y) | Returns the minimum of x and y. |
| floor(x, y) | Returns the floor of x. |
| ceil(x, y) | Returns the ceiling of x. |
| round(x, y) | Returns the rounded value of x. |