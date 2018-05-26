
A function that takes an argument and returns a function that takes another argument can be called in
one step. This is somewhat the opposite of Currying:
```
fn adder(x) {
    fn (y) { x + y }
}

adder(2, 3);
```
is `5`.
