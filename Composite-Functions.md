Very much in the style of ML, you can write `factorial` as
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

#### Points to Note
* The function is defined with a name, name but the arguments are in separate clauses within the function body like a case statement.
* Formal arguments can be constants, and they can be structures such as lists.
  * When the formal argument is a constant like 0 or null, the actual argument must equal the formal argument.
  * When the formal argument is a structure containing variables, the actual argument must match in type
    and the equivalent components of the actual argument are bound to the variables in the body of
    the function.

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