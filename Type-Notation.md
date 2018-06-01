The type notation used occasionally in this wiki is quite simple to understand.

Assume we have a function:
```
fn add(x, y) {
    x + y
}
```
It's type is:
```
int -> int -> int
```
The `->` is the function operator, and it is right-associative, so that parses as:
```
int -> (int -> int)
```
The lhs is the argument type to the function, and the rhs is the output type of the function.

Now you might be wondering "shouldn't it be `(int, int) -> int` then?" Well, in the Lambda calculus that this
notation comes from, all functions take a single argument. A function that is notated with multiple arguments
like `add` above can be converted to a function that takes one argument and produces a function that takes
the second argument and produces the result, as if you had written:
```
fn add(x) {
    fn (y) { x + y }
}
```
This language actually supports this, see [Currying](Currying).