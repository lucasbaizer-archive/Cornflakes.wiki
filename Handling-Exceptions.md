### Handling Exceptions
Exceptions can be handled in two main mains: having the function which may cause an exception add it as a `throws` declaration, or catching the exception in a try-catch-finally block. The latter method must happen eventually, but the exception may be propagated throughout the method stack with a `throws` declaration. For more information on exceptions in Java, see [this documentation](https://docs.oracle.com/javase/tutorial/essential/exceptions/).

### Try-Catch-Finally
Similar to Java, Cornflakes has a try-catch-finally block. This is used to catch exceptions thrown by code. The syntax for such a block may look like this:

```
try {
    var x: i32 = i32.parseInt("1Z37")
    println!("This code will run if x is a valid integer: " + x)
} catch e: NumberFormatException {
    e.printStackTrace()
} finally {
    println!("Regardless of whether an exception was thrown or not, this message will be printed.")
}
```

Similar to Java, the `finally` block is not required. Multiple `catch` blocks are allowed as well.

Cornflakes adds a feature to this system which Java does not have-- if the exception is not being used (to print its stack trace, message, etc.), a variable name does not have to be specified, which allows for much cleaner code. For example,

```
try {
    var x: object = objectInputStream.readObject()
    println!(x)
} catch IOException { // no variable name here
    println!("An IO exception occurred.")
} catch e: ClassNotFoundException {
    e.printStackTrace()
}
```

### The `throws` Declaration
If you want an exception to be propagated throughout the stack, and have functions which call yours handle the exception instead of your function handle it, the `throws` keyword can be used in a function declaration. For example,

```
func doSomething(): object throws IOException, ClassNotFoundException {
    return objectInputStream.readObject()
}
```