Files can be read in with the `load` directive. For example
```
load utils.sort;

utils.sort.qsort([2, 4, 2, 1, 5])
```

Internally that `load` statement is rewritten to
```
define utils = env {
    define sort = env extends globalenv {
        // contents of file ./utils/sort.fn
    }
}
```
Note that the innermost `env` is declared to extend globalenv, rather than whatever the current
environment may be.

The file being loaded is only ever parsed once, and the AST is stored for later re-use, though it
will be type-checked and evaluated separately for each load.

The `load` directive allows an alias to be provided for the package/environment being loaded, so:
```
load utils.sort as sorting;

sorting.qsort([2, 1, 3, 5, 4]);
```

That gets rewritten to:
```
define sorting = env {
    define sort = env extends globalenv {
        // contents of ./utils/sort.fn
    }
}.sort;
```
Note the dereferencing with `.sort` assigns the inner `sort` env to the `sorting` variable.

Up: [Home](Home)

Next: [Then and Back](Then-and-Back)