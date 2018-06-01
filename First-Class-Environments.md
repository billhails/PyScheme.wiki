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

Up: [Home](Home)

Next: [Chronological Backtracking](Chronological-Backtracking)