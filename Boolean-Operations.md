```
true and false;
```
is `false`. You receive similarly sensible results for `or` `not` and `xor`, and comparison operators return boolean values:
```
10 < 12 and 12 < 14;
```
is `true`.

Evaluation of boolean operators are short circuited appropriately so `true or something` will not
evaluate `something`.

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
for `unknown`, I've chosen the simpler option where `true == true`, `false == false` and `unknown == unknown`.

This makes possible things like `result == unknown and back` (see later for `then` and `back`)
which might be useful in decidability algorithms. If you actually want that more "correct" behaviour
when comparing booleans with `unknown`, you can replace `a == b` with `not (a xor b)`.

Up: [Home](Home)

Next: [Lists](Lists)