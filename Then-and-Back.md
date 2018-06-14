> Chronological Backtracking means exactly that: winding back the clock to a previous stage in the computation.
It has numerous applications, particularly in complex problem-solving where the problem space must
be searched.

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
Returns `4`. The function `require` is here defined to backtrack if its argument is false. The function
`one_of` is defined to first return the head of its argument list, then if backtracked to it recurses on
the tail of the list.

The unnamed body then defines `x` to be `one_of` the numbers 1, 2, 3, 4 or 5, then `require`s that
x be 4 (which repeatedly backtracks into `one_of` until `one_of` returns 4) then produces `x` which is now 4.

One other detail, in order to truly implement backtracking, if a `define` is backtracked through, the
definition is undone.

It should be pointed out that chronological backtracking is far more than some kind of `try/throw/catch`.
In some sense it is like `try/throw/catch` but the `try/catch` (the `then`) can be done at any chronologically
previous point in the process, not just within some stack-based scope. A `back` will backtrack to the most
recently executed `then` *anywhere* in the code.

> Under the hood this is an implementation of the construct `amb` from the classic
> [SICP (Ch 4, S 3)](https://mitpress.mit.edu/sites/default/files/sicp/full-text/book/book-Z-H-28.html#%_sec_4.3)

Up: [Home](Home)

Next: [Here](Here)