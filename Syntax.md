This page provides an overview of the core syntax of the JMPL language.


## Contents
- [Basic Syntax](#basic-syntax)
- [Variables](#variables)
- [Data Types](#data-types)
- [Sets and Tuples](#sets-and-tuples)
- [Operators](#operators)
- [Control Flow](#control-flow)
- [Functions](#functions)
- [Modules](#modules)
- [Other](#other)

---

## Basic Syntax
### Comments
```JavaScript
// This is a comment

/* This is a
   multiline comment */
```

### Statements
Statements should be separated by a `;` or `\n` (newline). Statements can end with a `;` to fit multiple on the same line but this is not recommended.

Block statements can be initialised with indentations. This creates a new scope. Statements in the same block must have the indent level counted in spaces. Tab characters are not allowed. Blocks can only be created in functions or control statements.

### I/O
The `print` function prints an expression to the console. The `println` function can also be used to append a new line to the output. 

```JavaScript
println("Hello, world!")
```

The `input` function can be used to get user input.

```JavaScript
let name = input()
println("Your name is " + name)
```

### Reserved words
The following is a list of reserved words JMPL has. A key design goal of JMPL is to make code look like mathematical syntax, so many reserved words and operators have a Unicode symbol replacement. This symbol can be automatically be inserted by typing the `\` followed by the keyword if using the 
<a href="https://marketplace.visualstudio.com/items?itemName=jogll1.vscode-jmpl">JMPL VS Code extension</a>. The Unicode values of these symbols can be found under [Operators](#operators).

Here are JMPL's reserved words (and symbols):
`and (∧)`, `arb`, `do`, `else`, `exists (∃)`, `false`, `for`, `forall (∀)`, `func`, `if`, `in (∈)`, `intersect (∩)`, `let`, `mod (%)`, `not (¬)`, `null`, `or (∨)`, `return`, `subseteq (⊆)`, `subset (⊂)`, `some`, `then`, `true`, `union (∪)`, `while`, and `with`.

## Variables
Variables are dynamically typed and are initialised with the `let` keyword.
Variable names can include letters from the Latin script (A to Z, a to z) or the Greek script (Α to Ω, α to ω). A digit can be in a variable name given it is not at the start.

```JavaScript
let x = 5
let π = 3.14
let p = true
let s = "Hi"
```

Variables can be reassigned with `:=`.

```JavaScript
let x = 5
println(x) // 5

x := 7
println(x) // 7
```

## Data Types
Data types are determined dynamically in JMPL. Data types are split between Values and Objects.

Currently, the value types are: null, boolean, number, and char.
The object types are: string, function, native (function), set, and tuple.

Strings are defined with double quotes and characters with single quotes. Strings and characters can store any Unicode value up to U+10FFFF. Escape sequences are also supported in both strings and characters.

```JavaScript
let str_1 = "Hello"
let str_2 = "World!"
let str_3 = "∀x ≤ 5"

let c_1 = 'b'
let c_2 = '∂'
let c_3 = '\u2202' 
```

Strings can also be indexed or sliced with subscript notation, which returns a character or a string respectively. Indices can be positive or negative regarding they in the range -size <= index < size.

```JavaScript
let str = "I♥JMPL"
println(str[1]) // ♥
println(str[-1]) // L

println(str[1 ... 3]) // ♥JM
println(str[2 ...]) // JMPL
println(str[... 2]) // I♥J
```

## Sets and Tuples
Sets and tuples are the ways JMPL uses to store collections of objects. Sets and tuples are both first-class meaning they can be stored as variables and used just as any other value would. Both structures can hold any value, which includes numbers, booleans, strings, functions, nested sets, and tuples. Nulls can be stored in tuples but not sets.

### Sets
Sets are unordered collections of unique elements.
Set literals are defined with braces (`{}`) and elements are spaced with commas.

```JavaScript
let S = {1, 2, 3, 4, 5}
let T = {1, 2, {3, 4}}
```

#### Set-builder notation
Sets can also be constructed using set-builder notation, with syntax very similar to the concept in set theory.

The syntax for set-builder notation is:
```JavaScript
{<expression> | <qualifiers>}
```

Qualifiers are delimited by commas and can either be a generator or a predicate. A generator is created with 'x ∈ I' or 'x in I' where I is an iterable object (set, tuple, or string). There can be unlimited generators, given there is at least one. A single generator can replace the expression. Once a generator has been created with 'x ∈ S' where S is a set, any further uses of 'x ∈ S' defines a set membership prediate.

Examples:
```JavaScript
println({x ∈ {1, 2, 3, 4, 5} | x mod 2 == 0}) // {2, 4}
println({(x, y) | x ∈ {1, 2, 3}, y ∈ {1, 2}}) // {(1, 1), (1, 2), (2, 1), (2, 2), (3, 1), (3, 2)}
println({x^2 | x ∈ (1, 4, 6)}) // {1, 16, 36}
println({x | x ∈ "Hello"}) // {'H', 'e', 'l', 'o'}
```

### Tuples
Tuples are ordered, immutable collections of elements.
Tuple literals are defined with parentheses (`()`) and elements are spaced with commas. A 1-tuple can be defined with `(x,)`.

```JavaScript
let a = (1, 2)
let b = (0, "a")
let c = (0,)
```

Unlike sets, tuples can be indexed and sliced with subscript notation the same way as strings:
```JavaScript
let a = (1, 2, 3, 4)
println(a[0]) // 1
println(a[-1]) // 4

println(a[1 ... 2]) // (2, 3)
println(a[... 1]) // (1, 2)
println(a[1 ...]) // (2, 3, 4)
```
Tuple values can not be reassigned.

### Omission operation
Tuplse and sets can also be constructed using the omission operator (`...`). 
This takes the form {first ... last} or {first, next ... last} where first, next, and last are all integers or all characters.
```JavaScript
println({1 ... 5}) // {1, 2, 3, 4, 5}
println((0 ... 4)) // (0, 1, 2, 3, 4)
println({1, 3 ... 9}) // {1, 3, 5, 7, 9}

println({'a' ... 'e'}) // {'a', 'b', 'c', 'd', 'e'}
println(('a', 'c' ... 'i')) // {'a', 'c', 'e', 'g', 'i'}
``` 

## Operators
To closely follow mathematical syntax, JMPL uses UTF-8 encoding to recognise Unicode characters. This means operators without a designated key on standard keyboards can be used in place of their ASCII representations.

### Logical operators
Logical operators are used to combine or modify boolean expressions. The mathematical symbol that represents each operator can also be used in place of the keyword.
The logical operators are (in order of precedence from highest to lowest):

| Operator | Mathematical symbol  | Description       | Example  |
|----------|----------------------|-------------------|----------|
| `not`    | `¬` (Unicode U+00AC) | Negates the boolean value of an expression. | `¬p` |
| `and`    | `∧` (Unicode U+2227) | Returns `true` if both operands are `true`. | `a > 0 ∧ b > 0` |
| `or`     | `∨` (Unicode U+2228) | Returns `true` if at least one operand is `true`. | `a > 0 ∨ b > 0` |

### Relational operators
Relational operators are used to compare two values and return a boolean result. The mathematical symbol that represents each operator can also be used in place of the keyword if applicable.

| Operator | Mathematical symbol  | Description       | Example  |
|----------|----------------------|-------------------|----------|
| `==`     | n/a                   | Checks if two values are equal. | `a == b` |
| `/=`     | `≠` (Unicode U+2260) | Checks if two values are not equal. | `a ≠ b` |
| `<`      | n/a                  | Checks if the left value is less than the right. | `a < b` |
| `>`      | n/a                  | Checks if the left value is greater than the right. | `a > b` |
| `<=`     | `≤` (Unicode U+2264) | Checks if the left value is less than or equal to the right. | `a ≤ b` |
| `>=`     | `≥` (Unicode U+2265) | Checks if the left value is greater than or equal to the right. | `a ≥ b` |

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

### Set operators
Set operators are used to perform operations or queries on sets.
| Operator    | Mathematical symbol  | Description       | Example  |
|-------------|----------------------|-------------------|----------|
| `intersect` | `∩` (Unicode U+2229) | Returns the intersection of two sets. | `A ∩ B` |
| `union`     | `∪` (Unicode U+222A) | Returns the union of two sets. | `A ∪ B` |
| `\`         | n/a                  | Returns the relative complement of two sets. | `A \ B` |
| `subset`    | `⊂` (Unicode U+2282) | Checks if the left set is a proper subset (a non-equal subset) of the right. | `A ⊂ B` |
| `subseteq`  | `⊆` (Unicode U+2286) | Checks if the left set is a subset of the right. | `A ⊆ B` |
| `in`        | `∈` (Unicode U+2208) | Checks if the left value is a member of the righthand set. | `a ∈ S` |
| `#`         | n/a                  | Returns the size of a set. | `#S` |
| `arb`       | n/a                  | Returns a random value from a set. | `arb S` |

The cardinality operator `#` can also be used to get the size of any measurable value.
```JavaScript
println(#"Hello") // 5
println(#(1, 2, 3)) // 3
println(#(-3.5)) // 3.5
```

## Control Flow
### If statements
If statements are declared with the `if` keyword. The `then` keyword must follow the condition of an if statement. If needed, there is also an optional `else` keyword that can follow the if-then statement. Conditions can be put inside parentheses to help with readability and the order expressions are evaluated.
The syntax for an if statements is:

```
// Simple if-then statement
if <condition> then <statement>

// Block if-then statement
if <condition> then
    <statement 1>
    <statement 2>
    ...

// If-then-else statement
if <condition> then <statement 1> else <statement 2>

if <condition> then
    <statement 1>
    <statement 2>
    ...
else
    <statement 3>
    ...
```

The condition can be any expression as all expressions have a boolean value. All expressions return true unless they are equal to 0, null, or an empty string.

### While loops
While loops are declared with the `while` keyword. The `do` keyword must follow the condition of an while loop.
The syntax for a while loop is:

```
// Simple while loop
while <condition> do <statement>

// Block while loop
while <condition> do
    <statement 1>
    <statement 2>
    ...
```

### For loops
For loops are declared with the `for` keyword. For loops are used to iterate through the members of an iterable object.

The syntax for a for loop is:
```
// For loop without a predicate
for <variable> in <iterable> do <statement>

// For loop with a predicate
for <variable> in <iterable> | <predicate> do <statement>

// Block for loop
for <variable> in <iterable> | <predicate> do 
    <statement 1>
    <statement 2>
    ...
```

Where an iterable can be any iterable object (set, tuple, or string).

## Functions
Functions are declared using the `func` keyword. Functions require parentheses to follow the function identifier. Parameters can be defined inbetween the parentheses and seperarated by commas. There is no need for the `let` keyword when defining parameters. A `=` must follow the parentheses before the body of the function is defined. The syntax for defining functions looks like this:

```JavaScript
// One-line function
func f(x) = println(x)

// Block function
func g(x, y) =
    let r = x + y
    println(r)

// Calling the function
f(5)
g(1, 2)
```

### Returning a value
Functions can return values either explicitly or implicitly. To return a value explicitly, the `return` keyword is used, otherwise, the last expression statement is returned implicitly. If no value is given to return, the function will always return `null`.

```JavaScript
// Explicit return
func f(x) =
    let r = x * x
    return r

// Implicit return
func g(x) = x * x
func h(x) = 2 * x

// Calling the function
println(f(3)) // 9
println(g(4)) // 64
println(h(5)) // 10
```

Functions that return a value can be composed or stored as a variable.

```JavaScript
func f(x) = x * x
func g(x) = 2 * x

let a = f(5)
println(a) // 25

let b = f(g(5))
let c = g(f(5))
println(b) // 100
println(c) // 50
```

### Anonymous functions

Anonymous functions can be created wherever an expression is valid. To distinguish anonymous functions from regular functions they have the syntax:

```
func (<parameters>) -> <expression>
```

The symbol '→' (U+2192) can be used in place of the '->'.

Examples:
```JavaScript
let x = func (y) -> y + 1

println(x(5)) // 6
```

## Modules
Functions and global variables can be imported from other files (called modules) using the `with` syntax. 

```
with "path/to/file.jmpl"
```

The path can be absolute or relative, given it is relative to the location the interpreter is being ran at.
There are also built-in modules that can be imported by substituting the path with a module name. So far the current modules are:

```
with "math"
with "random"
```

And an implicitly imported, inaccessible `core` module.
The description of the built-in modules can be found <a href="https://github.com/Jogll1/JMPL/wiki/Features">here<a>.

## Other
### Quantifiers
Quantifiers are an efficient way to query an iterable object based on a predicate without having to use a for loop. There are three types: the universal quantifier (`∀` or `forall`), the existential quantifier (`∃` or `exists`), and the choice quantifier (`some`). Both the symbol and keyword can be used. Quantifiers have a precendence just above `and` and `or` so they can be composed together. For quantifiers to work, the predicate must be valid for all members of the iterable object, or an error will be thrown.

Working how they do in first-order logic, the `forall` returns true if all elements in a set satisfy the predicate while `exists` returns true if any values satisfy the predicate. Similarly to the existential quantifier, `some` returns the first element that satisfies the preciate or `null` if none do.

The syntax for a quantifier is:
```JavaScript
quantifier <variable> in <iterable> | <predicate>
```

Examples:
```JavaScript
let S = {1, 2, 3, 4}
let T = (-1, 4, 8, 6)

println(∀x ∈ S | x < 5) // true
println(∀x ∈ T | x > 3) // false

println(∃x ∈ S | x > 3) // true
println(∃x ∈ S | x < 1) // false

println(some x ∈ T | x > 3) // 4
println(some x ∈ S | x < 1) // null
```