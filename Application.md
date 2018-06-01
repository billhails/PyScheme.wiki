
A function that takes an argument and returns a function that takes another argument can be called in
one step. This is somewhat the opposite of Currying:
```
fn adder(x) {
    fn (y) { x + y }
}

adder(2, 3);
```
is `5`.

This would be totally crazy without a separate type checker which deduces the type of `adder` to be
`int -> int -> int` before allowing this (see [Type Notation](Type-Notation) for a discussion of `->`).

Up: [Functions](Functions)

Next: [Composite Functions](Composite-Functions)