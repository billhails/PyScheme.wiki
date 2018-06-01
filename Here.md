The special function `here` takes a function of one argument and passes it the current continuation as a function
so that calling the current continuation is equivalent to returning through `here`.
An example may make this clearer:
```
here(
    fn(ret) {
        if (ret(3)) {
            4
        } else {
            5
        }
    }
);
```
returns 3. The continuation is first class like any other function and can be passed to other functions,
stored in variables, called later etc.

Up: [Home](Home)

Next: [Strong, Implicit Type Checking](Strong-Implicit-Type-Checking)