Anonymous functions can be created with the `fn` keyword:
```
define factorial = fn(n) {
    if (n == 0) {
        1
    } else {
        n * factorial(n - 1)
    }
}
```
The `fn` keyword can take a function name, so:
```
fn factorial (n) {
    if (n == 0) {
        1
    } else {
        n * factorial(n - 1)
    }
}
```
is completely equivalent and in fact is re-written to the above `define` form before evaluation.

Up: [Home](Home)

Next: [Closure](Closure)