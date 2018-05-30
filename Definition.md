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

Next: [First Class Environments](First-Class-Environments)