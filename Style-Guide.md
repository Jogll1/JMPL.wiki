This page provides an overview of the recommended styling for the JMPL language. It is recommended that users follow the style guide to promote consistency, one of JMPL's key philosophies. This style guide will also aim to blend with the mathematical language as close as possible.


## Contents
- [Naming](#naming)

---

## Naming
This is one of the most importent rules for consistency.

**File Names** should be in `lower_snake_case` with the file extension `.jmpl`.

**Variables** should be in `lower_snake_case` if one word does not describe the variable sufficiently. Greek letters are also available for use as variable identifiers.

**Sets** should be start with an upper case letter and the rest in `lower_snake_case` if one word does not describe the set sufficiently.

```JavaScript
let x = 5;
let π = 3.14;
let room_width = 7.5;
let S = {1, 2, 3}
```

**Functions** should be in `lower_snake_case` if one word does not describe the function sufficiently.

```JavaScript
func f(x) = x^2;
func room_area(x, y) = x * y;
```