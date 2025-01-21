This page provides an overview of the core syntax of the JMPL language.


## Contents
- [Basic Syntax](#basic-syntax)
- [Variables](#variables)
- [Operators](#operators)
- [Control Flow](#control-flow)
- [Functions](#functions)
- [Mathematical Constructs](#mathematical-constructs)

---

## Basic Syntax
### Comments
```JavaScript
// This is a comment

/* This is a
   multiline comment */
```

### Statements
All statements end with a `;`.

Block statements can be initialised with parentheses. This creates a new scope.

```JavaScript
{
    // This is a block statement
    let x = 5;
    out x; // 5
}

out x; // Error!
```

### Output
The `out` keyword prints an expression to the console.

```TypeScript
out "Hello, world!";
```

## Variables
Variables are dynamically typed (for now!) and are initialised with the `let` keyword.
As data types are dynamic, there are currently only double, boolean, string, and null types. Strings are surrounded in double quotation marks and booleans can be either `true` or `false`. Variable names can include letters from the Latin script (A to Z, a to z) or the Greek script (Α to Ω, α to ω). A digit can be in a variable name given it is not at the start.

```JavaScript
let x = 5;
let π = 3.14;
let p = true;
let s = "Hi";
```

Variables can be reassigned with `:=`.

```JavaScript
let x = 5;
out x; // 5

x := 7;
out x; // 7
```

## Operators
### Logical operators
Logical operators are used to combine or modify boolean expressions. The mathematical symbol that represents each operator can also be used in place of the keyword.
The logical operators are (in order of precedence from highest to lowest):

| Operator | Mathematical symbol  | Description       | Example  |
|----------|----------------------|-------------------|----------|
| `not`    | `¬` (Unicode U+00AC) | Negates the boolean value of an expression. | `not p` |
| `and`    | `∧` (Unicode U+2227) | Returns `true` if both operands are `true`. | `a > 0 and b > 0` |
| `or`     | `∨` (Unicode U+2228) | Returns `true` if at least one operand is `true`. | `a > 0 or b > 0` |

### Relational operators
Relational operators are used to compare two values and return a boolean result. The mathematical symbol that represents each operator can also be used in place of the keyword if applicable.

| Operator | Mathematical symbol  | Description       | Example  |
|----------|----------------------|-------------------|----------|
| `==`     | n/a                  | Checks if two values are equal. | `a == b` |
| `¬=`     | `≠` (Unicode U+2260) | Checks if two values are not equal. | `a ¬= b` |
| `<`      | n/a                  | Checks if the left value is less than the right. | `a < b` |
| `>`      | n/a                  | Checks if the left value is greater than the right. | `a > b` |
| `<=`     | `≤` (Unicode U+2264) | Checks if the left value is less than or equal to the right. | `a <= b` |
| `>=`     | `≥` (Unicode U+2265) | Checks if the left value is greater than or equal to the right. | `a >= b` |

### Arithmetic operators
Arithmetic operators are used to perform basic mathematical operations. 

| Operator | Description       | Example  |
|----------|-------------------|----------|
| `+`      | Adds the two operands. Can be used to concatenate strings | `a + b` |
| `-`      | Subtracts the right operand from the left. | `a - b` |
| `*`      | Multiplies two operands. | `a * b` |
| `/`      | Divides the left operand by the right. | `a / b` |
| `^`      | Raises the left operand to the power of the right. | `a^b` |
| `%` or `mod`| Returns the remainder of a divided by b. | `a % b` |

## Control Flow
### If statements
If statements are declared with the `if` keyword. The `then` keyword must follow the condition of an if statement. If needed, there is also an optional `else` keyword that can follow the if-then statement. Conditions can be put inside parentheses to help with readability and the order epxressions are evaluated.
The syntax for an if statements is:

```
// Simple if-then statement
if <condition> then <statement>;

// Block if-then statement
if <condition> then {
    <statement 1>;
    <statement 2>;
}

// If-then-else statement
if <condition> then <statement 1>; else <statement 2>;

if <condition> then {
    <statement 1>;
    <statement 2>;
} else {
    <statement 3>;
}
```

The condition can be any expression as all expressions have a boolean value. All expressions return true unless they are equal to 0, null, or an empty string.

### While loops
While loops are declared with the `while` keyword. The `do` keyword must follow the condition of an while loop.
The syntax for a while loop is:

```
// Simple while loop
while <condition> do <statement>;

// Block while loop
while <condition> do {
    <statement 1>;
    <statement 2>;
}
```

## Functions
Functions are declared using the `func` keyword. Functions require parentheses to follow the function identifier. Parameters can be defined inbetween the parentheses and seperarated by commas. There is no need for the `let` keyword when defining parameters. A `=` must follow the parentheses before the body of the function is defined. The syntax for defining functions looks like this:

```JavaScript
// One-line function
func f(x) = out x;

// Block function
func g(x, y) = {
    out x + y;
}

// Calling the function
f(5);
g(1, 2); 
```

### Returning a value
Functions can return values either explicitly or implicitly. To return a value explicitly, the `return` keyword is used, otherwise, the last expression statement is returned implicitly. If no value is given to return, the function will always return `null`.

```JavaScript
// Explicit return
func f(x) = {
    return x * x;
}

// Implicit return
func g(x) = {
    let y = x * x * x;
    y;
}

func h(x) = 2 * x;

// Calling the function
out f(3); // 9
out g(4); // 64
out h(5); // 10
```

Functions that return a value can be composed or stored as a variable.

```JavaScript
func f(x) = x * x;
func g(x) = 2 * x;

let a = f(5);
out a; // 25

let b = f(g(5));
let c = g(f(5));
out b; // 100
out c; // 50
```

## Mathematical Constructs
JMPL includes several built-in functions for mathematical constructs.

### Summation
The summation expression allows for the calculation of the sum of a series without the need for loops. It is an adaptation of sigma notation. To declare a summation expression you use the keyword `Sum` or `∑` (U+2211). The summation expression has the syntax:

```
Sum(<upper bound expression>, <lower bound expression>) <summand expression>;
```

Unlike other statements, summation requires parentheses around its parameters. The upper bound expression must evaluate to an integer value whilst the lower bound must be a declaration or assignment which references a variable with an integer value. Unlike normal declarations, the `let` keyword is not used if declaring a variable in the lower bound expression. The upper bound expression must be greater than or equal to the lower bound.

The summand expression can be any numerical or string expression that can be added or concatenated.

```JavaScript
// Examples
out Sum(5, i = 1) i; // 15
out ∑(5, i = 1) i; // 15

let j;
out ∑(5, j := 1) j; // 15
```

