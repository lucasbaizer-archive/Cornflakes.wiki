### Declaring Constructors
Constructors are syntactically identical to [functions](https://github.com/LucasBaizer/Cornflakes/wiki/Functions), except they do not have the `func` keyword and they must have the name `constructor`. For example,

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