### For-Each Loops
For-each loops are similar to the ones in Java. The differences are:
* The `foreach` keyword is used instead of the `for` keyword
* The parameter type is assumed. It does not need to be assigned.
* The parameter and iterating object and separated with the `in` keyword instead of the `:` token
* The iterating object can be either a `java.util.Iterator` or a `java.util.Iterable` instead of just an `Iterable`

For example,

```
var list: Iterable = ArrayList()
var iterator: Iterator = list.iterator()

foreach obj in list {
    // ...
}

foreach obj in iterator {
    // ....
}
```

### Ranges

The `range!` macro can be used in a for-each loop as an iterator. Given a start (inclusive), end (exclusive), and optional increment size, the loop will iterate similarly to a normal for loop. For example,

```
foreach i in range!(0, 10) {
    println!(i)
}
```

is equivalent to

```
for var i = 0; i < 10; i++ {
    println!(i)
}
```
Ranges can also be given `f32` values for the range. In the future, all primitive types will be supported.