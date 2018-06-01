You can declare new composite types. For example if we didn't have lists built in:
```
typedef lst(t) { pair(t, lst(t)) | null }
```
Creates a new type `lst(t)` (list of t) and two constructors `pair` and `null` that construct
values of that type. This plays well with the pattern matching discussed previously:
```
fn map {
    (f, null) { null }
    (f, pair(h, t)) { pair(f(h), map(f, t)) }
}
```
Note the type of map is polymorphic: `(a -> b) -> lst(a) -> lst(b)` i.e. "a function that takes (a function
that takes a type a and returns a type b) and returns (a function that takes a list of type a and returns a list of type b)" (see [Type Notation](Type-Notation) for a discussion of `->`).

Here's another example, using typedef to create an enumeration:
```
typedef colours { red | green | blue }

fn colour_to_string {
    (red) { "red" }
    (green) { "green" }
    (blue) { "blue" }
}
```

And another, creating a binary tree with an insert function
```
typedef tree(t) { branch(tree(t), t, tree(t)) | leaf }

fn insert {
    (v, leaf) { branch(leaf, v, leaf) }
    (v, branch(left, u, right)) {
        if (v < u) {
            branch(insert(v, left), u, right)
        } else {
            branch(left, u, insert(v, right))
        }
    }
}
```
Again the type of insert is polymorphic: `t -> tree(t) -> tree(t)`

Coping with the value already being in the tree is left as an exercise for the reader :-)