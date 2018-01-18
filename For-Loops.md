### For Loops
For loops are just like Java for loops, but the parameters do not have parentheses around them. The variable declaration also follows the Cornflakes standard. For example,

```
for var i = 0; i < 10; i++ {
   // ...
}
```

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