The conditional is `if`:
```
if (12 < 14) {
    20
} else {
    25
}
```
is `20`.

Because of [strict type checking](Strong-Implicit-Type-Checking) the types of the two branches of the `if`
must agree, and there must be an `else` branch.

we also have `else if`:
```
if (a < 14) {
    20
} else if (a < 16) {
    22
} else {
    25
}
```
but the above is just syntactic sugar and is rewritten internally to:
```
if (a < 14) {
    20
} else {
    if (a < 16) {
        22
    } else {
        25
    }
}
```

Up: [Home](Home)

Next: [Definition](Definition)