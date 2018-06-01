More of a wish-list than a plan, but I'd like to implement the rest of F-natural, specifically:


# Curried Composite Functions

Currently composite functions cannot be curried or over-applied. This is a bug not a feature,
as the type-checker allows it.


# Lazy Lists

At least making `@` (cons) lazy would allow streams programming with infinite lists i.e.
```
fn integersFrom(n) {
    n @ integersFrom(n + 1)
}
```
Up: [Home](Home)