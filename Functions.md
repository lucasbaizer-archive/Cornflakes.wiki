### Function Declaration
Functions follow the declaration seen below:

```
[modifiers] func [name]([parameters]) -> [return type] {
    // ...
}
```

The modifiers are the usual Java modifiers such as `public`, `private`, `static`, etc.

The `func` keyword identifies the block as a function.

The name is the name of the function.

The parameters are comma-separated parameters to the function. See the **Variables** section for more.

The return type is the type that the function will return. This can be not set for `void` returning methods, or `void` can be the explicit return type.



### Iterator Functions

Functions can return iterators using a special syntax. To declare an iterator function, use the `iter` keyword in a function declaration. For example,

```
public iter func getIterator() {
   // ...
}
```

To add an item to an iterator, use the `yield` keyword, following by a value. For example,

```
public iter func getIterator() {
    var x = "Hello, "
    yield x
    yield "World"
}
```

Iterator functions return a `java.util.Iterator` implementation that can be iterated over in a `foreach` loop.

## Calling Functions
To call a function, use the syntax `[name]([parameters])`.

For example, `Integer.parseInt(1)`.

## Getters and Setters
Getters and setters can be called normally, but they also can be reference like variables.

For example, you can call the `getVariable()` method in two ways:

```
var x = obj.getVariable()
var x = obj.variable
```

The first is the traditional way to get the variable. The second is syntactical sugar for the first.

To call a setter `setVariable(i32)`, you can use two ways as well:

```
obj.setVariable(1)
obj.variable = 1
```

The second is syntactical sugar for the first.