# Introduction

PyScheme is a prototype interpreter for a small lambda language with some unusual features.
Wherever possible an attempt has been made to mimic the standard C family syntax, with blocks
of code delimited by curly braces. The standard syntax should make the language immediately
accessible.

# Examples

Here are some example programs, with descriptions.

* [Comments](Comments)
* [Arithmetic](Arithmetic)
* [Boolean Operations](Boolean-Operations)
* [Lists](Lists)
* [Conditionals](Conditionals)
* [Definition](Definition)
* [Functions](Functions)
  * [Closure](Closure)
  * [Currying](Currying)
  * [Over-complete function application](Application)
* [First Class Environments](First-Class-Environments)
* [Chronological Backtracking](Chronological-Backtracking)
* [Strong, Implicit Type Checking](Strong-Implicit-Type-Checking)
* [Odd Corners](Odd-Corners)

# To Do

More of a wish-list than a plan, but I'd like to implement the rest of F-natural, specifically:

## Pattern Matching Formal Function Arguments

Very much in the style of ML, you could write `factorial` as
```
fn factorial {
    (0) { 1 }
    (n) { n * factorial(n - 1) }
}
```
and map as
```
fn map {
    (f, []) { [] }
    (f, h @ t) { f(h) @ map(f, t) }
}
```
Note that the `fn` takes a name but the arguments are in separate clauses within the function body,
like a case statement. in fact given the above it would be trivial to add syntactic sugar that rewrites:
```
switch (lst) {
    case ([]) { [] }
    case (h @ t) { h @ t }
}
```
to
```
fn {
    ([]) { [] }
    (h @ t) { h @ t }
} (lst);
```


## A Type Language

For declaring new composite types. For example if we didn't have lists built in:
```
typedef list(t) { pair(t, list(t)) | null }
```
Creates a new type `list(t)` (list of t) and two constructors `pair` and `null` that construct
values of that type. This plays well with the pattern matching above:
```
fn map {
    (f, null) { null }
    (f, pair(h, t)) { pair(f(h), map(f, t)) }
}
```

The `typedef` part of this is in fact already done, but without the argument pattern
matching of functions it's of limited utility so I'm leaving it in the to-do section
for now.

## Lazy Lists

At least making `@` (cons) lazy would allow streams programming with infinite lists i.e.
```
fn integersFrom(n) {
    n @ integersFrom(n + 1)
}
```