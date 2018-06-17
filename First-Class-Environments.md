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
define five = 5;
a.square(five); // 25
a.b.cube(2); // 8
```
Like `fn`, `env` can take an optional name as argument, so:
```
env a {
    define x = 4
}
```
defines `a` as the environment.

## Extending Other Environments

By default, the environment constructed by `env` extends the current environment. However it may be advantageous
to extend a different environment, so that we can have direct access to the content of that environment without
needing to qualify access with dot notation. The `extends` qualifier does this. For example
```
env utils {
    fn square(x) {
        x * x
    }
}

env user extends utils {
    fn test(x) {
        square(x)
    }
}

user.test(5);
```
is `25`.

The same dot notation can be used in locating the environment to be extended, but for the time being
at least the components of the environment are limited to simple symbols.

Another example:
```
define a = env {
    define b = env {
        define cube(x) {
            x * x * x
        }
    }
}

env user extends a.b {
    fn test(x) {
        cube(x)
    }
}

user.test(4);
```
is `16`.

Because nesting of environments can potentially shadow functions defined in enclosing environments, the
variable `globalenv` is provided as a convenience in the global environment and bound to the global
environment. To be honest that is not much different than just saying `env globalenv {}` at the top-level,
but it is ever so slightly more efficient (one less level of indirection.)

Here's a rather perverse example of it in action:
```
env a {
    fn pair(lst) { // shadows the global pair fn
        globalenv.pair(lst) // calls the global pair fn
    }
}

a.pair(1, []);
```
is `[1]`.

## Explicitly Prototyping an Environment

Rather than using one environment as a template for another, it's possible to explicitly declare a prototype
for a set of environments. As an example:
```
prototype foo {
    map: (#a -> #b) -> list(#a) -> list(#b);
}

env bar {
    fn map {
        (f, []) { [] }
        (f, h @ t) { f(h) @ map(f, t) }
    }
    
    fn other(x) { x }
}

fn x (mapper: foo) {
    mapper.map(1+, [1, 2, 3])
}

x(bar);
```
The `prototype foo` declares a prototype environment `foo` containing a `map` entry. Rather
than writing the body of the function `map` we supply its type in the standard [Type Notation](Type-Notation)
as `(#a -> #b) -> list(#a) -> list(#b)` e.g. a function taking a function that maps an `#a` to a `#b` and
produces a function that takes a list of `#a` and produces a list of `#b`. Note the hashes which identify type
variables.

This syntax is slightly at odds with the typedef syntax and I may change that syntax to be more consistent,
as it's somewhat easier to read.

Another important advantage of prototypes over templates is that only the declared types are checked. The
extra function `other` in `env bar` does not cause a type error when `bar` is type checked.

Up: [Home](Home)

Next: [Load](Load)