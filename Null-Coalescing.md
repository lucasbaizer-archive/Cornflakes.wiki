### What is Null Coalescing?
Null coalescing is a concept where, given two objects, the first object which is not null is returned. Otherwise, `null` is returned.

A function which performs null coalescing would look like this:

```
var x: object = object()
var y: object = null

println!(x ?? y)
```

And this would print `x`.