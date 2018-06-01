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
will fail with a type error `bool != int`. Note especially that this error is detected and reported by a static
analysis phase *before* the code is executed.

Also lists are constrained to be of a specific type, and
```
[10, true]
```
will fail with the same error.

As mentioned, the type checking is done in a separate phase after parsing but before execution, so
there can be no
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

Up: [Home](Home)

Next: [Odd Corners](Odd-Corners)