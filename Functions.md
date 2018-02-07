### Function Declaration
Functions follow the declaration seen below:

```
[modifiers] func [name]([parameters]) -> [return type] {
    // ...
}
```

The [modifiers](https://github.com/LucasBaizer/Cornflakes/wiki/Modifiers) are the usual Cornflakes modifiers.

The `func` keyword identifies the block as a function.

The name is the name of the function.

The parameters are comma-separated parameters to the function. See the **Variables** section for more.

The return type is the type that the function will return. This can be not set for `void` returning methods, or `void` can be the explicit return type.

### Calling Functions
To call a function, use the syntax `[name]([parameters])`.

For example, `Integer.parseInt(1)`.