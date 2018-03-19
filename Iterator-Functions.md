### Iterator Functions

Functions can return iterators using a special syntax. To declare an iterator function, use the `iter` keyword in a function declaration instead of the `func` keyword. For example,

```
public iter getIterator() {
   // ...
}
```

To add an item to an iterator, use the `yield` keyword, following by a value. For example,

```
public iter getIterator() {
    var x = "Hello, "
    yield x
    yield "World"
}
```

Iterator functions return a `java.util.Iterator` implementation that can be iterated over in a `foreach` loop.