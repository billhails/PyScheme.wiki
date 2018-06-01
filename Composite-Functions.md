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

> Under the hood, the pattern matching of formal and actual arguments uses `then` between the
alternative function definitions, and `back` if a pattern match fails (see [Then and Back](Then-and-Back))
opening the possibility of a limited type of logic programming.

Up: [Functions](Functions)

Next: [Typedef](Typedef)