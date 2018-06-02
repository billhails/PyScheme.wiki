More of a wish-list than a plan, but I'd like to implement the rest of F-natural, specifically:

# One-way Unification of Environments

The type checker requires that an environment used to prototype (type-hint) another environment
unifies with that environment, meaning they must contain the same type definitions. For environments
to be actually useful, the type checker should be constrained to only require that types in the
prototype are present in the argument environment. It should not care about private support functions in
the "real" environment.

# Lazy Lists

At least making `@` (cons) lazy would allow streams programming with infinite lists i.e.
```
fn integersFrom(n) {
    n @ integersFrom(n + 1)
}
```

# Bytecode Compiler

This is a bit of a stretch, but it is at least possible to write a bytecode generator in Python that could
output something runnable by a separate bytecode interpreter. see my [blog](http://www.billhails.net/an-abstract-machine/) for more ideas.

Up: [Home](Home)