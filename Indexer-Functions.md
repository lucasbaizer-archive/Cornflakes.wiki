### Indexer Functions

Classes can have functions which allow the class to be indexed like an array. To declare the getter for an indexer, use the following syntax:

```
[modifiers] this func [<key>] -> [return type (value)] {
}
```

For the setter, use the following syntax:
```
[modifiers] this func [<key>, <value>] {
}
```

To use the getter function, you would use the following syntax:

```
var object = IndexedObject()
println!(object[key])
```

To use the setter functions, you would use the following syntax:

```
var object = IndexedObject()
object[key] = value
```

Objects of type `string`, `java.util.List`, and `java.util.Map` have indexer functions as well. The indexer function for `string` gets or sets a character in a string by index, internally using `charAt(i32)` and `StringBuilder`. The indexer function for `java.util.List` gets or sets a value at a particular index, internally using `get(i32)` and `set(i32, object)`. The indexer function for `java.util.Map` gets or sets a value at a particular index, internally using `get(object)` and `put(object, object)`.