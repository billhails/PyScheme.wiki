Functions are closures that capture their lexical environment and are first class. They can be
passed around like any other variable. For example:
```
fn adder(x) {
   fn (y) { x + y }
}

define add2 = adder(2);

add2(3);
```
is `5`.

The inner anonymous function returned by `adder` captures the argument value of `x = 2` and
when later invoked adds that to its argument `y`.

Up: [Functions](Functions)

Next: [Currying](Currying)