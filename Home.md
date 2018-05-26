# Introduction

PyScheme is a prototype interpreter for a small lambda language with some unusual features.
Wherever possible an attempt has been made to mimic the standard C family syntax, with blocks
of code delimited by curly braces. The standard syntax should make the language immediately
accessible.

# Examples

Here are some example programs, with descriptions.

## Comments
Comments start with `//` and end at the end of the line:
```
// this is a comment
```

## Arithmetic
```
2 + 2;
```
Unsurprisingly, the result is `4`. Because PyScheme is reading, evaluating and printing expressions
individually in a loop, it needs a semicolon in this top level expression to signify the end of an
expression. For example:
```
2 + 2
+ 2;
```
is `6`.

Standard operators are (or will be)
* `+` addition
* `-` subtraction and unary negation
* `*` multiplication
* `/` division
* `%` modulus
* `**` exponentiation

## Boolean Operations
```
true and false;
```
is `false`. You receive similarly sensible results for `or` `not` and `xor`, and comparison operators return boolean values:
```
10 < 12 and 12 < 14;
```
is `true`.

One surprise, booleans can have a third value: `unknown`. Truth tables for the boolean operators involving
`unknown` are as follows:

| `and` |  |  |
|-------|--|--|
| `unknown` | `unknown` | `unknown` |
| `unknown` | `true` | `unknown` |
| `unknown` | `false` | `false` |

| `or`  |  |  |
|-------|--|--|
| `unknown` | `unknown` | `unknown` |
| `unknown` | `true` | `true` |
| `unknown` | `false` | `unknown` |

| `xor` |  |  |
|-------|--|--|
| `unknown` | `unknown` | `unknown` |
| `unknown` | `true` | `unknown` |
| `unknown` | `false` | `unknown` |

| `not` |  |
|-------|--|
| `unknown` | `unknown` |

`unknown` cannot result from any boolean operation on known truth values and (so far) no comparison operators
result in `unknown`, so unless you explicitly introduce the value you do not need to know about it.

Equality of booleans in a three-valued logic system could be tricky, specifically if `unknown` means "either
`true` or `false`" then `any_boolean == unknown` should be `unknown`, but given we need a way to test
for `unknown`, I've chosen the simpler option:

| `eq` |  |  |
|------|--|--|
| `unknown` | `unknown` | `true` |
| `unknown` | `true` | `false` |
| `unknown` | `false` | `false` |

This makes possible things like `result == unknown and back` (see later for `then` and `back`)
which might be useful in decidability algorithms.

## Lists

Lists are immutable. All the list operators make and return copies if necessary.

A list is written between `[` and `]` with commas as separators. For example:
```
[5 + 5, 12];
```
is `[10, 12]`. There are a few list operators, namely:

* `@` (cons) create a new list by prepending its lhs to its rhs (which must be a list):
```
12 @ [13, 14];
```
is `[12, 13, 14]`
* `@@` (append) creates a new list by making a copy of the lhs with the rhs appended:
```
[12, 13] @@ [14, 15];
```
is `[12, 13, 14, 15]`.
* `length` returns the length of a list:
```
length([10, 11]);
```
is `2`.
* `head` returns the first element of the list:
```
head([1, 2, 3]);
```
is `1`.
* `tail` returns all but the first element of the list:
```
tail([1, 2, 3]);
```
is `[2, 3]`.

## Conditionals
The conditional is `if`:
```
if (12 < 14) {
    20
} else {
    25
}
```
is `20`. Note that the last expression in a code block does not take a terminating semicolon, nor does the
`if` construct.

## Definition
Variables can be created with `define`, but it is illegal to redefine a variable in the same scope:
```
define x = 12; // ok
define x = 14; // error
```
but
```
define y = 12; // ok
{
    define y = 14; // ok
}
y; // 12
```
The language does not permit variable assignment.

## Functions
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
is completely equivalent.

### Closure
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

### Currying
Functions can be curried, For example:
```
fn map(f, l) {
    if (l == []) {
        []
    } else {
        f(head(l)) @ map(f, tail(l))
    }
}

fn mul(x, y) {
    x * y
}

map(mul(2), [1, 2, 3, 4]);
```
is `[1, 4, 6, 8]`. Note that `mul` is defined with two arguments but called with only one, resulting
an a closure that accepts the second argument and performs the computation.

### Over-complete function application
A function that takes an argument and returns a function that takes another argument can be called in
one step. This is somewhat the opposite of Currying:
```
fn adder(x) {
    fn (y) { x + y }
}

adder(2, 3);
```
is `5`.


## First Class Environments

Another unusual feature that I'm playing with, the keyword `env` introduces and returns an environment as a
value. For example:
```
define a = env {
    define square(x) {
        x * x
    }
    define b = env {
        define cube(x) {
            x * x * x
        }
    }
}
```
The '`.`' operator takes an environment and an expression to evaluate in that environment. It binds more
tightly than function calling, so given the above:
```
a.square(5); // 25
a.b.cube(2); // 8
```
Like `fn`, `env` can take an optional name as argument, so:
```
env a {
    define x = 4
}
```
defines `a` as the environment.

## Chronological Backtracking

The language supports chronological backtracking with two keywords: `then` and `back`. `then` behaves
syntactically as a binary operator. It evaluates and returns its lhs, but if backtracked to, it evaluates and
returns its rhs. The keyword `back` causes immediate backtracking. Here's an example from the tests:
```
fn require(x) {
    x or back
}
                
fn one_of(list) {
    require(length(list) > 0);
    head(list) then one_of(tail(list));
}
                
{
    define x = one_of([1, 2, 3, 4, 5]);
    require(x == 4);
    x;
}
```
Returns 4. The function `require` is here defined to backtrack if its argument is false. The function
`one_of` is defined to first return the head of its argument list, then if backtracked to it recurses on
the tail of the list.

The unnamed body then defines `x` to be `one_of` the numbers 1, 2, 3, 4 or 5, then `require`s that
x be 4 (which repeatedly backtracks into `one_of` until `one_of` returns 4) then produces `x` which is now 4.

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