### What are Tuples?
Tuples are similar to arrays, but there are a few key differences.
* Each index of the tuple has a specific type, and the value at that index must be that of that type or a subclass of the type.
* The length and types of a tuple are assigned at declaration and cannot be changed.
* Tuple values are referenced using [index notation](https://github.com/LucasBaizer/Cornflakes/wiki/Indexer-Functions).
* They are not Java-interoperable. They must be [converted to an array](https://lucasbaizer.github.io/Cornflakes/cornflakes/lang/Tuple.html#toArray--) to be passed to Java functions, due to their strict typing nature.

### Declaring Tuple Types
To declare a tuple type, the syntax is for all of the types in the tuple, separated by commas, to be surrounded by parentheses. For example, to create a tuple type which contains two `i32`s:

```
var x: (i32, i32)
```

To create a tuple type which contains an `i32`, a `string`, and an `object`, in that order, it would look like this:

```
var x: (i32, string, object)
```

Tuple types can be used anywhere where a normal type can be used. So, variables, return types, parameters, etc can be tuple types.

### Instantiating Tuples
To instantiate a tuple, the syntax is for all of the values in the tuple, separated by commas, to be surrounded by parentheses. For example,

```
var x: (i32, i32) = (1, 2)
```

instantiates the tuple, sets the first item in the tuple to be 1, and the second item to be 2. An example with our 3-length tuple would look like this:

```
var x: (i32, string, object) = (3, "Hello", null)
```

Tuple types can also be assumed for local variables. For example,

```
var x = (4, 5)
```

`x` would have a type of `(i32, i32)`.

### Referencing Values of Tuples
Values in tuples are referenced just like arrays. For example,

```
var x: (i32, i32) = (1, 2)
println!(x[1])
```

prints `2`. And,

```
var x: (i32, string, object) = (3, "Hello", null)
println!(x[0])
```

prints `3`. To set a value in a tuple, the logic is just the same. For example,

```
var x: (i32, i32) = (1, 2)
x[0] = 5
println!(x[0])
```

prints `5`. When setting a value in a tuple, the type of the value being assigned must be the type declared at that index by the tuple. Thus,

```
var x: (i32, i32) = (1, 2)
x[0] = "hello"
```

does not compile because `string` is not an `i32`.
