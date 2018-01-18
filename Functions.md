## Function Declaration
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

### Indexer Functions

Classes can have functions which allow the class to be indexed like an array. To declare one of these functions, use the following syntax:

```
[modifiers] this func [<parameter>] -> [return type] {
}
```

To use the function, you would use the following syntax:

```
var object = IndexedObject()
println!(object[index])
```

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