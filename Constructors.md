### Declaring Constructors
Constructors are syntactically very similar to [functions](https://github.com/LucasBaizer/Cornflakes/wiki/Functions), except for a few key things:

* Constructors do not have the `func` keyword.
* Constructors cannot have a return type.
* Constructors must have the name `constructor`.

For example,

```
public constructor(x: i32) {
    // ...
}
```

### Calling Constructors
Constructors are called just like functions, but the name of the function is the name of its declaring class. For example, to call the constructor of `java.util.Random`, it would look like this:

```
use java.util.Random
// ...
var x: Random = Random()
```

### Calling Superconstructors and Other Constructors
Similar to Java, to call a supercontructor, you use the `super` syntax. For example,

```
constructor() {
    super(0) //call the superclass constructor which takes an i32
}
```

To call another contructor with the same class, you use the `this` syntax. For example,

```
constructor() {
    this(0) //call the other constructor
}

constructor(x: i32) {
    super(x) //call the superconstructor, passing x as the parameter
}
```

In Java, the `super` or `this` call must come first in the constructor call. In Cornflakes, this is not the case. The requirements for constructors are as follows:

* Either `super` or `this` must be called exactly once during instantiation within the constructor
* The `this` variable (_not_ the function to call other constructors) cannot be referenced until either `this` `super` has been called