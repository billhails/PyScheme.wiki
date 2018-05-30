More of a wish-list than a plan, but I'd like to implement the rest of F-natural, specifically:

# Pattern Matching Formal Function Arguments

This is currently a WIP on the
[pattern-language](https://github.com/billhails/PyScheme/tree/pattern-language) branch.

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
(see [Lists](Lists) for details of `[]` and `@`)

Note that the function is defined with a name, name but the arguments are in separate clauses within the function body like a case statement.

# A Type Language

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

## Mixed Types
It was noted earlier that lists for example can only be of a single type, but the `typedef`
construct allows us to get around that restriction in a type safe way. For example:
```
typedef either(t, u) { type_a(t) | type_b(u) }
```
Allows us to create lists like:
```
define mix = [ type_a(1), type_a(2), type_b("hello"), type_b("goodbye") ];
```
After this, the type of `mix` is `list(either(int, string))`. you could for example `map`
over this list with a function like:
```
fn len_or_val {
    (type_a(v)) { v + 0 }
    (type_b(v)) { strlen(v) }
}
```
Which is of type `either(int, string) -> int` (assuming we had `strlen`.)

# Lazy Lists

At least making `@` (cons) lazy would allow streams programming with infinite lists i.e.
```
fn integersFrom(n) {
    n @ integersFrom(n + 1)
}
```