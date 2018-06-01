More of a wish-list than a plan, but I'd like to implement the rest of F-natural, specifically:





# Lazy Lists

At least making `@` (cons) lazy would allow streams programming with infinite lists i.e.
```
fn integersFrom(n) {
    n @ integersFrom(n + 1)
}
```
Up: [Home](Home)