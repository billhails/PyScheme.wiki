Anonymous functions can be created with the `fn` keyword:
```
fn (x) { x * x };
```

Anonymous functions can be passed as variables, or immediately invoked as here:
```
fn (x) { x * x } (5);
```
is `25`. In this example the anonymous function was immediately invoked with argument `5`.

You can of course name your functions with `define`:
```
define factorial = fn (n) {
    if (n == 0) {
        1
    } else {
        n * factorial(n - 1)
    }
}
```
The `fn` keyword can take a function name, so:
```
fn factorial(n) {
    if (n == 0) {
        1
    } else {
        n * factorial(n - 1)
    }
}
```
is completely equivalent and in fact is re-written to the above `define` form before evaluation.

Sub-Topics:
* [Closure](Closure)
* [Currying](Currying)
* [Over-complete function application](Application)
* [Composite Functions](Composite-Functions)

Up: [Home](Home)

Next: [Closure](Closure)