More of a wish-list than a plan, but I'd like to implement the rest of F-natural, specifically:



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