# Introduction

PyScheme is a prototype interpreter for a small lambda language with some unusual features.
Wherever possible an attempt has been made to mimic the standard C family syntax, with blocks
of code delimited by curly braces. The standard syntax should make the language immediately
accessible.

# Examples

Here are some example programs, with descriptions.

* [Comments](Comments)
* [Arithmetic](Arithmetic)
* [Boolean Operations](Boolean-Operations)
* [Lists](Lists)
* [Conditionals](Conditionals)
* [Definition](Definition)
* [Functions](Functions)
  * [Closure](Closure)
  * [Currying](Currying)
  * [Over-complete function application](Application)
* [First Class Environments](First-Class-Environments)
* [Chronological Backtracking](Chronological-Backtracking)

## Strong, Implicit Type Checking

First off, a big shout out to Rob Smallshire who wrote an implementation of
[The Hindley-Milner Type System in Python](https://github.com/rob-smallshire/hindley-milner-python) which
I've wired in to this little language.

Programs are checked automatically in almost all cases, using a slightly extended version of [Algorithm W](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system). That means that
```
fn add(x, y) {
   x + y
}
add(10, true)
```
will fail with a type error `bool != int`. Also lists are constrained to be of a specific type, and
```
[10, true]
```
will fail with the same error.

The type checking is done in a separate phase after parsing but before execution, so there can be no
run-time type errors. There is no need for or even ability to type-hint the code, except in the case
of environments. In this case the environment must be declared by name, and the name of the environment
must be used to type-hint any function that takes an environment as argument. For example
```
env env_a {
    define x = 2;
    define y = 5;
}
env env_b {
    define x = 11;
    define y = 12
}
fn (e:env_a) {
   e.x + e.y
}(env_b);
```
produces `23`. Note that the variable `e` was hinted as an `env_a`, but the function was passed `env_b`. It
still works because `env_a` declares the same values, with the same types, as `env_b` So `env_a` is acting as a
"prototype".

# Odd Corners

HM type checking assumes that all functions take a single argument. This may seem like a limitation, but it
is overcome by treating multiple arguments as curried, so in
```
fn add(x, y) {
    x + y
}
```
the type of `add` is `int -> int -> int`, i.e. a function taking an int that produces a function taking an int
that produces an int (the `->` function operator is right-associative, so the type of `add` is in fact
`int -> (int -> int)` if you make the operator binding explicit.) This is cool because the type checker can
then correctly type curried function application.

However there is a bit of a problem. What is the type of `fn x () { 12 }`? It looks like a function, but there
is no lhs for the `->` operator, so it's type is just `int`. And what about function application? calling
`x()` looks like a function application, but there is no argument and its type is also `int`.

So the type checker allows both of these expressions, and all seems well. The problem is that the type checker
also allows
```
fn x() {
    12
}

1 + x;
```
Which looks like it should fall over at run-time, and similarly `12();` passes type checking but looks like
a run-time error.

I've taken the decision to make the language behaviour conform with the type-checker's expectations rather
than trying to modify the type checker itself. so if a function is defined with no arguments, its body
is immediately evaluated and the result is assigned; and if an arbitrary expression is applied to a list
of zero arguments, the result is just the expression. All of the above problems go away, at the expense
of the language allowing a couple of apparently odd constructs.

# To Do

More of a wish-list than a plan, but I'd like to implement the rest of F-natural, specifically:

## Pattern Matching Formal Function Arguments

Very much in the style of ML, you could write `factorial` as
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
Note that the `fn` takes a name but the arguments are in separate clauses within the function body,
like a case statement. in fact given the above it would be trivial to add syntactic sugar that rewrites:
```
switch (lst) {
    case ([]) { [] }
    case (h @ t) { h @ t }
}
```
to
```
fn {
    ([]) { [] }
    (h @ t) { h @ t }
} (lst);
```


## A Type Language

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

## Lazy Lists

At least making `@` (cons) lazy would allow streams programming with infinite lists i.e.
```
fn integersFrom(n) {
    n @ integersFrom(n + 1)
}
```