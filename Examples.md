This page provides a few beginner examples for JMPL.

## Hello World
Output in JMPL is performed using `println` or `print`.
```Go
println("Hello, World!")
```
Output:
```
Hello, World!
```

## Functions
Functions in JMPL can return a value explicitly or implcitly.
```Go
func exp(x) =
    if x > 5 then
        return "x > 5"
    else 
        return "x <= 5"

// or

func imp(x) = if x > 5 then "x > 5" else "x <= 5"
```

## Set-builder Notation
A very useful feature in JMPL is set-builder notation. Its syntax is almost identical to the idea of set-builders in mathematics, making it very nice to use. 
This example also makes use of the omission operation, known as range in other languages. Omissions make it very easy to built numerical sets.
```Go
let S = {x | x in {0 ... 10} and x mod 2 == 0}
println(S)
```
Output:
```
{0, 2, 4, 6, 8, 10}
```

## First Class Objects
A key part of JMPL is its first class objects. In JMPL, all objects from sets to functions, can be treated as values and passed as parameters or set as variables.

```Go
func image(S, f) = {f(x) | x in S}
```
This function creates the set of all values in S when applied to f, also known as the 'image of S under f'.
```Go
let S = {1, 2, 3, 4}
func sq(x) = x^2

println(image(S, sq))
```
Output:
```
{1, 4, 9, 16}
```

## Maps
JMPL has no built-in idea of a map but they can be constructed very easily using sets and tuples.
```Go
let Map = {(0, 'a'), (1, 'b'), (2, 'c')}
```
Map operations can be created using functions. For example, to get the first value given a key from a map, a for loop can be used.
```Go
func get(M, k) =
    for t ∈ M | t[0] == k do
        return t[1]
    null

println(get(Map, 0))
```
Output:
```
a
```

## Power Set
A good example that covers a lot of JMPL features is getting the power set (set of all subsets) of a set. This code closely follows the mathematical <a href="https://en.wikipedia.org/wiki/Power_set#Recursive_definition">recursive definition of a power set</a>.
```Go
func power_set(S) = 
    if S == {} then
        {{}}
    else
        let e = arb S
        let T = S \ {e}
        let P_T = power_set(T)
        
        P_T ∪ {t ∪ {e} | t ∈ P_T}

println(power_set({0, 1}))
```
Output:
```
{{}, {0}, {1}, {0, 1}}
```

## Set of N Primes
Another good example is finding the set of the first N primes.
```Go
func simple_n_primes(N) = {n ∈ {2 ... N} | ∀d ∈ {2, 3 ... floor(n / 2)} | n mod d ≠ 0}

println(simple_n_primes(20))
```
Output:
```
{2, 3, 5, 7, 11, 13, 17, 19}
```