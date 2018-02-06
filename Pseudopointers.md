### What are Pseudopointers?
Pseudopointers are heap-stored objects which contain a reference to either a primitive type or an object reference. "Pseudopointer" literally means "fake pointer"-- its acts just like a hardware pointer, but does not actually point to a location in hardware memory.

### Declaring Pseudopointer Types
To declare a pseudopointer type, the syntax is the type of the value being referenced, following by an asterisk (*). For example, to declare a pseudopointer which references an `i32` (primitive) type, the declaration would look like this:

```
var x: i32*
```

To declare a pseudopointer which references a `java.util.Random` (object) type, the declaration would look like this:

```
use java.util.Random
// ...
var x: Random*
```

Both of these declarations look and act identical, but are internally stored differently.

### Creating References
To demonstrate how to create a _reference_, we will create an `i32` pseudopointer which references the value `1`.
The following code does _not_ compile:

```
var x: i32* = 1
```

This is because `1` is not a pseudopointer type. We need to create a _reference_ to the value 1, and then assign said reference to `x`.

To do so, we use the `&` operator (pronounced _reference operator_). This will instantiate a new pseudopointer type which points to the value 1. For example,

```
var x: i32* = &1
```

will compile and create a new pseudopointer. The reference operator can be used on any expression, such as literals (as shown above), variables, functions, etc.

### Dereferencing Pseudopointers
Suppose that later on in our code, we want to retrieve the value being referenced by `x`. The following code does _not_ compile:

```
var x: i32* = &1
var y: i32 = x //the error happens here
println!(y)
```

This is because `x` is a pseudopointer type, and `y` is an `i32`. A pseudopointer cannot be assigned to the type which it references. To retrieve the value referenced by a pseudopointer, we use the `*` operator (pronounced _dereference operator_). This will retrieve the value referenced by the pseudopointer. For example,

```
var x: i32* = &1
var y: i32 = *x
println!(y)
```

prints `1`. Keep in mind that pseudopointers are `null` if a value is not assigned. As such,

```
var x: i32*
var y: i32 = *x
println!(y)
```

throws a `NullPointerException` when we attempt to dereference the pseudopointer. It is good practice to _always_ assign a default value to pseudopointers on initialization.

### What can this be used for?
In Java, parameters are _always_ pass by value. When a heap-stored object is passed to a function (or, in Java terms, a method), the _reference_ to the object is passed _by value_. For more on this, check out [this StackOverflow question](https://stackoverflow.com/questions/40480/). So, in Java, if you set a value to a parameter within a function (method), it is only changed within that method. The original variable passed to it by the caller is unchanged. In Cornflakes, this is the same way, but using pseudopointers we can have an option to not do this. For example,

```
var x: i32* = &0
myFunction(x)
println!(*x)

// ...
func myFunction(ptr: i32*) {
    ptr = &4
}
```

prints `4`.