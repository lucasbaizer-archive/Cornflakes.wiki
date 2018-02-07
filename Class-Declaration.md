### Package Declaration

The first line of a Cornflakes file typically involves a package declaration, although it is optional. This is done like so:

`package my.package.name`

Semicolons at the end of lines is _always optional_.

### Class Declaration

After a package declaration, a class declaration is required. This is done like so:

`<modifiers> class <name> [extends] [superclass] [implements] [interfaces...]`

The following class declarations compile:

```
public class MyClass
class MyClass
public class MyClass extends MySuperclass
public class MyClass implements MySuperinterface
public class MyClass extends MySuperclass implements MySuperinterface, MyOtherSuperinterface
```

To declare a class as serializable, use the `serial` keyword. For more modifiers, see the [relevant wiki page](https://github.com/LucasBaizer/Cornflakes/wiki/Modifiers).

### Use Statements

To 'import' a class, use the `use` keyword. An example of this would be:

`use java.io.IOException`

You can use a class and give it an alias using the `as` keyword. An example of this would be:

`use java.io.IOException as TheException`

and then to reference the class later in your code, you would reference it as its alias.

To import multiple classes from one package, you can use the following syntax:

`use java.io.{IOException, InputStream, OutputStream}`

### Macro Statements

Macro statements can be found in the [Macros](Macros) section of the documentation.