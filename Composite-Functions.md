Very much in the style of [ML](https://en.wikipedia.org/wiki/ML_(programming_language)), you can write `factorial` as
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

Under the hood, the pattern matching of formal and actual arguments uses `then` between the
alternative function applications, and `back` if a pattern match fails (see [Then and Back](Then-and-Back))
opening the possibility of a limited type of logic programming. This means that while composite functions
can be curried, they can not be curried at the top level of the read eval print loop, because that would
require backtracking beyond the current expression. TL;DR: wrap your currying and use of curried composite
functions in a nest (between `{` and `}`.)

Additionally, only these composite functions currently support structures and constants as formal arguments.
They are significantly slower and I didn't want to burden normal lambda functions with a feature they have
little use for. Of course in a later iteration this may change.

Up: [Functions](Functions)

Next: [Typedef](Typedef)