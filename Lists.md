Lists are immutable. All the list operators make and return copies if necessary.

A list is written between `[` and `]` with commas as separators. For example:
```
[5 + 5, 12];
```
is `[10, 12]`.

The empty list is written `[]` and pronounced "null".

There are a few list operators, namely:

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

Next: [Conditionals](Conditionals)